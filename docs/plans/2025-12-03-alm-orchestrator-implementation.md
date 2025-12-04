# ALM Orchestrator Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a Python daemon that polls Jira for AI labels, invokes Claude Code CLI, and posts results back to Jira/GitHub.

**Architecture:** Modular design with separate clients for Jira and GitHub, a Claude Code executor, and action handlers for each label type. Fresh git clone per task. Label removed after processing. Prompts stored in external template files.

**Tech Stack:** Python 3.14+, jira, PyGithub, python-dotenv, pytest 9.x

---

## Architecture Decisions

### Execution Model

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Processing | **Sequential** | One issue at a time. Simpler, predictable, sufficient for demo. |
| Error handling | **Fail fast** | Post error to Jira, remove label, move on. Human investigates. |
| Deduplication | **`ai-processing` label** | Added at start, removed at end. JQL excludes issues with this label. |
| Crash recovery | **Manual cleanup** | Human removes stale `ai-processing` labels. Acceptable for demo. |
| Claude permissions | **Always writable** | All actions can read/write. Temp directory provides isolation. |
| Output handling | **Structured summary** | Prompt templates define Jira-friendly output format. |

### Logging

- **Console**: Progress updates for live training demos
- **Log files**: JSON structured logs with DEBUG detail
- **Log rotation**: New file per run: `logs/run-YYYYMMDD-HHMMSS.json`

### Modularity

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Action registration | **Auto-discovery** | Scan `actions/` folder, auto-register `BaseAction` subclasses. |
| Template binding | **Convention: label name** | `ai-investigate` → `prompts/investigate.md` |
| Disable mechanism | **None needed** | Delete or rename file to disable. Simple. |

**To add a new action:**
1. Create `actions/{name}.py` with class extending `BaseAction`
2. Define `label` property as `"ai-{name}"`
3. Create `prompts/{name}.md` template
4. Restart daemon — auto-discovered

### Claude Code Headless Mode

Claude Code CLI supports headless (non-interactive) execution for automation. Key flags:

| Flag | Purpose |
|------|---------|
| `-p` / `--print` | Non-interactive mode, output to stdout |
| `--permission-mode acceptEdits` | Auto-approve file edits and bash commands |
| `--allowedTools "..."` | Whitelist specific tools for the session |
| `--output-format json` | Structured JSON output for parsing |

**Tool profiles by action type:**

| Action Type | Allowed Tools |
|-------------|---------------|
| Analysis (investigate, impact, recommend) | `Bash,Read,Glob,Grep` |
| Code changes (fix, implement) | `Bash,Read,Write,Edit,Glob,Grep` |
| Reviews (code_review, security_review) | `Bash,Read,Glob,Grep` |

**Why JSON output?** Structured output enables:
- Extracting cost/duration metrics for logging
- Parsing session IDs for conversation continuity
- Reliable separation of content from metadata

---

## Task 1: Project Setup

**Files:**
- Create: `alm-orchestrator/pyproject.toml`
- Create: `alm-orchestrator/requirements.txt`
- Create: `alm-orchestrator/requirements-dev.txt`
- Create: `alm-orchestrator/.env.example`
- Create: `alm-orchestrator/src/alm_orchestrator/__init__.py`
- Create: `alm-orchestrator/tests/__init__.py`

**Step 1: Create project directory structure**

```bash
mkdir -p alm-orchestrator/src/alm_orchestrator/actions
mkdir -p alm-orchestrator/tests
mkdir -p alm-orchestrator/prompts
mkdir -p alm-orchestrator/logs
```

**Step 2: Create pyproject.toml**

```toml
[build-system]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"

[project]
name = "alm-orchestrator"
version = "0.1.0"
description = "Jira + Claude Code + GitHub integration daemon"
requires-python = ">=3.14"
dependencies = [
    "jira>=3.10.0",
    "PyGithub>=2.8.0",
    "python-dotenv>=1.2.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=9.0.0",
    "pytest-mock>=3.15.0",
]

[tool.setuptools.packages.find]
where = ["src"]
```

**Step 3: Create requirements.txt**

```
jira>=3.10.0
PyGithub>=2.8.0
python-dotenv>=1.2.0
```

**Step 4: Create requirements-dev.txt**

```
-r requirements.txt
pytest>=9.0.0
pytest-mock>=3.15.0
```

**Step 5: Create .env.example**

```bash
# Jira Configuration
JIRA_URL=https://your-domain.atlassian.net
JIRA_USER=your-email@example.com
JIRA_API_TOKEN=your-jira-api-token
JIRA_PROJECT_KEY=DEMO

# GitHub Configuration
GITHUB_TOKEN=ghp_your_github_token
GITHUB_REPO=ronstarling9/recipe-api

# Anthropic Configuration (for Claude Code)
ANTHROPIC_API_KEY=sk-ant-your-key

# Orchestrator Settings
POLL_INTERVAL_SECONDS=30
```

**Step 6: Create package init files**

`alm-orchestrator/src/alm_orchestrator/__init__.py`:
```python
"""ALM Orchestrator - Jira + Claude Code + GitHub integration."""

__version__ = "0.1.0"
```

`alm-orchestrator/tests/__init__.py`:
```python
"""Test suite for ALM Orchestrator."""
```

**Step 7: Verify project structure**

```bash
cd alm-orchestrator && pip install -e ".[dev]"
```
Expected: Successfully installed alm-orchestrator

**Step 8: Commit**

```bash
git add alm-orchestrator/
git commit -m "feat: initialize alm-orchestrator project structure"
```

---

## Task 2: Configuration Module

**Files:**
- Create: `alm-orchestrator/src/alm_orchestrator/config.py`
- Create: `alm-orchestrator/tests/test_config.py`

**Step 1: Write failing test for config loading**

```python
# alm-orchestrator/tests/test_config.py
import os
import pytest
from alm_orchestrator.config import Config, ConfigError


class TestConfig:
    def test_loads_from_environment(self, monkeypatch):
        monkeypatch.setenv("JIRA_URL", "https://test.atlassian.net")
        monkeypatch.setenv("JIRA_USER", "test@example.com")
        monkeypatch.setenv("JIRA_API_TOKEN", "test-token")
        monkeypatch.setenv("JIRA_PROJECT_KEY", "TEST")
        monkeypatch.setenv("GITHUB_TOKEN", "ghp_test")
        monkeypatch.setenv("GITHUB_REPO", "owner/repo")
        monkeypatch.setenv("ANTHROPIC_API_KEY", "sk-ant-test")

        config = Config.from_env()

        assert config.jira_url == "https://test.atlassian.net"
        assert config.jira_user == "test@example.com"
        assert config.jira_api_token == "test-token"
        assert config.jira_project_key == "TEST"
        assert config.github_token == "ghp_test"
        assert config.github_repo == "owner/repo"
        assert config.anthropic_api_key == "sk-ant-test"
        assert config.poll_interval_seconds == 30  # default

    def test_custom_poll_interval(self, monkeypatch):
        monkeypatch.setenv("JIRA_URL", "https://test.atlassian.net")
        monkeypatch.setenv("JIRA_USER", "test@example.com")
        monkeypatch.setenv("JIRA_API_TOKEN", "test-token")
        monkeypatch.setenv("JIRA_PROJECT_KEY", "TEST")
        monkeypatch.setenv("GITHUB_TOKEN", "ghp_test")
        monkeypatch.setenv("GITHUB_REPO", "owner/repo")
        monkeypatch.setenv("ANTHROPIC_API_KEY", "sk-ant-test")
        monkeypatch.setenv("POLL_INTERVAL_SECONDS", "10")

        config = Config.from_env()

        assert config.poll_interval_seconds == 10

    def test_raises_on_missing_required(self, monkeypatch):
        # Clear all env vars
        for key in ["JIRA_URL", "JIRA_USER", "JIRA_API_TOKEN", "JIRA_PROJECT_KEY",
                    "GITHUB_TOKEN", "GITHUB_REPO", "ANTHROPIC_API_KEY"]:
            monkeypatch.delenv(key, raising=False)

        with pytest.raises(ConfigError) as exc_info:
            Config.from_env()

        assert "JIRA_URL" in str(exc_info.value)

    def test_repo_owner_and_name_parsing(self, monkeypatch):
        monkeypatch.setenv("JIRA_URL", "https://test.atlassian.net")
        monkeypatch.setenv("JIRA_USER", "test@example.com")
        monkeypatch.setenv("JIRA_API_TOKEN", "test-token")
        monkeypatch.setenv("JIRA_PROJECT_KEY", "TEST")
        monkeypatch.setenv("GITHUB_TOKEN", "ghp_test")
        monkeypatch.setenv("GITHUB_REPO", "acme-corp/recipe-api")
        monkeypatch.setenv("ANTHROPIC_API_KEY", "sk-ant-test")

        config = Config.from_env()

        assert config.github_owner == "acme-corp"
        assert config.github_repo_name == "recipe-api"
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_config.py -v
```
Expected: FAIL - config module not found

**Step 3: Implement Config class**

```python
# alm-orchestrator/src/alm_orchestrator/config.py
"""Configuration management for ALM Orchestrator."""

import os
from dataclasses import dataclass
from typing import Optional


class ConfigError(Exception):
    """Raised when configuration is invalid or missing."""
    pass


@dataclass(frozen=True)
class Config:
    """Immutable configuration for the orchestrator."""

    jira_url: str
    jira_user: str
    jira_api_token: str
    jira_project_key: str
    github_token: str
    github_repo: str
    anthropic_api_key: str
    poll_interval_seconds: int = 30

    @property
    def github_owner(self) -> str:
        """Extract owner from 'owner/repo' format."""
        return self.github_repo.split("/")[0]

    @property
    def github_repo_name(self) -> str:
        """Extract repo name from 'owner/repo' format."""
        return self.github_repo.split("/")[1]

    @classmethod
    def from_env(cls) -> "Config":
        """Load configuration from environment variables.

        Raises:
            ConfigError: If required environment variables are missing.
        """
        required = [
            "JIRA_URL",
            "JIRA_USER",
            "JIRA_API_TOKEN",
            "JIRA_PROJECT_KEY",
            "GITHUB_TOKEN",
            "GITHUB_REPO",
            "ANTHROPIC_API_KEY",
        ]

        missing = [key for key in required if not os.getenv(key)]
        if missing:
            raise ConfigError(f"Missing required environment variables: {', '.join(missing)}")

        poll_interval = os.getenv("POLL_INTERVAL_SECONDS", "30")
        try:
            poll_interval_int = int(poll_interval)
        except ValueError:
            raise ConfigError(f"POLL_INTERVAL_SECONDS must be an integer, got: {poll_interval}")

        return cls(
            jira_url=os.environ["JIRA_URL"],
            jira_user=os.environ["JIRA_USER"],
            jira_api_token=os.environ["JIRA_API_TOKEN"],
            jira_project_key=os.environ["JIRA_PROJECT_KEY"],
            github_token=os.environ["GITHUB_TOKEN"],
            github_repo=os.environ["GITHUB_REPO"],
            anthropic_api_key=os.environ["ANTHROPIC_API_KEY"],
            poll_interval_seconds=poll_interval_int,
        )
```

**Step 4: Run test to verify it passes**

```bash
cd alm-orchestrator && pytest tests/test_config.py -v
```
Expected: PASS

**Step 5: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/config.py alm-orchestrator/tests/test_config.py
git commit -m "feat: add configuration module with environment loading"
```

---

## Task 3: Jira Client - Polling

**Files:**
- Create: `alm-orchestrator/src/alm_orchestrator/jira_client.py`
- Create: `alm-orchestrator/tests/test_jira_client.py`

**Step 1: Write failing test for Jira client initialization and polling**

```python
# alm-orchestrator/tests/test_jira_client.py
import pytest
from unittest.mock import Mock, MagicMock
from alm_orchestrator.jira_client import JiraClient
from alm_orchestrator.config import Config


@pytest.fixture
def mock_config():
    return Config(
        jira_url="https://test.atlassian.net",
        jira_user="test@example.com",
        jira_api_token="test-token",
        jira_project_key="TEST",
        github_token="ghp_test",
        github_repo="owner/repo",
        anthropic_api_key="sk-ant-test",
    )


class TestJiraClient:
    def test_initialization(self, mock_config, mocker):
        mock_jira_class = mocker.patch("alm_orchestrator.jira_client.JIRA")

        client = JiraClient(mock_config)

        mock_jira_class.assert_called_once_with(
            server="https://test.atlassian.net",
            basic_auth=("test@example.com", "test-token"),
        )

    def test_fetch_issues_with_ai_labels(self, mock_config, mocker):
        mock_jira = MagicMock()
        mocker.patch("alm_orchestrator.jira_client.JIRA", return_value=mock_jira)

        mock_issue = MagicMock()
        mock_issue.key = "TEST-123"
        mock_issue.fields.summary = "Fix the bug"
        mock_issue.fields.labels = ["ai-investigate", "bug"]
        mock_jira.search_issues.return_value = [mock_issue]

        client = JiraClient(mock_config)
        issues = client.fetch_issues_with_ai_labels()

        assert len(issues) == 1
        assert issues[0].key == "TEST-123"

        # Verify JQL query includes AI labels
        call_args = mock_jira.search_issues.call_args
        jql = call_args[0][0]
        assert "ai-investigate" in jql or "labels in" in jql

    def test_get_ai_labels_for_issue(self, mock_config, mocker):
        mock_jira = MagicMock()
        mocker.patch("alm_orchestrator.jira_client.JIRA", return_value=mock_jira)

        mock_issue = MagicMock()
        mock_issue.fields.labels = ["ai-investigate", "ai-impact", "bug", "priority-high"]

        client = JiraClient(mock_config)
        ai_labels = client.get_ai_labels(mock_issue)

        assert ai_labels == ["ai-investigate", "ai-impact"]
        assert "bug" not in ai_labels

    def test_ai_label_constants(self, mock_config, mocker):
        mocker.patch("alm_orchestrator.jira_client.JIRA")
        client = JiraClient(mock_config)

        assert "ai-investigate" in client.AI_LABELS
        assert "ai-impact" in client.AI_LABELS
        assert "ai-recommend" in client.AI_LABELS
        assert "ai-fix" in client.AI_LABELS
        assert "ai-implement" in client.AI_LABELS
        assert "ai-code-review" in client.AI_LABELS
        assert "ai-security-review" in client.AI_LABELS
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_jira_client.py -v
```
Expected: FAIL - jira_client module not found

**Step 3: Implement JiraClient with polling**

```python
# alm-orchestrator/src/alm_orchestrator/jira_client.py
"""Jira API client for the ALM Orchestrator."""

from typing import List
from jira import JIRA, Issue
from alm_orchestrator.config import Config


class JiraClient:
    """Client for interacting with Jira Cloud API."""

    AI_LABELS = frozenset([
        "ai-investigate",
        "ai-impact",
        "ai-recommend",
        "ai-fix",
        "ai-implement",
        "ai-code-review",
        "ai-security-review",
    ])

    PROCESSING_LABEL = "ai-processing"

    def __init__(self, config: Config):
        """Initialize Jira client with configuration.

        Args:
            config: Application configuration containing Jira credentials.
        """
        self._config = config
        self._jira = JIRA(
            server=config.jira_url,
            basic_auth=(config.jira_user, config.jira_api_token),
        )

    def fetch_issues_with_ai_labels(self) -> List[Issue]:
        """Fetch all issues in the project that have at least one AI label.

        Excludes issues currently being processed (ai-processing label).

        Returns:
            List of Jira issues with AI labels.
        """
        labels_clause = ", ".join(f'"{label}"' for label in self.AI_LABELS)
        jql = (
            f'project = {self._config.jira_project_key} '
            f'AND labels in ({labels_clause}) '
            f'AND labels != "{self.PROCESSING_LABEL}"'
        )

        return self._jira.search_issues(jql, maxResults=50)

    def get_ai_labels(self, issue: Issue) -> List[str]:
        """Extract AI labels from an issue.

        Args:
            issue: Jira issue object.

        Returns:
            List of AI label strings found on the issue.
        """
        issue_labels = set(issue.fields.labels)
        return sorted(list(issue_labels & self.AI_LABELS))

    def get_issue_description(self, issue: Issue) -> str:
        """Get the description text from an issue.

        Args:
            issue: Jira issue object.

        Returns:
            Description text, or empty string if none.
        """
        return issue.fields.description or ""

    def get_issue_summary(self, issue: Issue) -> str:
        """Get the summary (title) from an issue.

        Args:
            issue: Jira issue object.

        Returns:
            Summary text.
        """
        return issue.fields.summary
```

**Step 4: Run test to verify it passes**

```bash
cd alm-orchestrator && pytest tests/test_jira_client.py -v
```
Expected: PASS

**Step 5: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/jira_client.py alm-orchestrator/tests/test_jira_client.py
git commit -m "feat: add Jira client with AI label polling"
```

---

## Task 4: Jira Client - Updates

**Files:**
- Modify: `alm-orchestrator/src/alm_orchestrator/jira_client.py`
- Modify: `alm-orchestrator/tests/test_jira_client.py`

**Step 1: Write failing tests for comment posting, label addition, and label removal**

Add to `alm-orchestrator/tests/test_jira_client.py`:

```python
class TestJiraClientUpdates:
    def test_add_label(self, mock_config, mocker):
        mock_jira = MagicMock()
        mocker.patch("alm_orchestrator.jira_client.JIRA", return_value=mock_jira)

        mock_issue = MagicMock()
        mock_issue.key = "TEST-123"
        mock_issue.fields.labels = ["bug"]
        mock_jira.issue.return_value = mock_issue

        client = JiraClient(mock_config)
        client.add_label("TEST-123", "ai-processing")

        mock_issue.update.assert_called_once()
        update_call = mock_issue.update.call_args
        new_labels = update_call[1]["fields"]["labels"]
        assert "ai-processing" in new_labels
        assert "bug" in new_labels

    def test_add_comment(self, mock_config, mocker):
        mock_jira = MagicMock()
        mocker.patch("alm_orchestrator.jira_client.JIRA", return_value=mock_jira)

        client = JiraClient(mock_config)
        client.add_comment("TEST-123", "AI analysis complete:\n\nRoot cause identified.")

        mock_jira.add_comment.assert_called_once_with(
            "TEST-123",
            "AI analysis complete:\n\nRoot cause identified."
        )

    def test_remove_label(self, mock_config, mocker):
        mock_jira = MagicMock()
        mocker.patch("alm_orchestrator.jira_client.JIRA", return_value=mock_jira)

        mock_issue = MagicMock()
        mock_issue.key = "TEST-123"
        mock_issue.fields.labels = ["ai-investigate", "bug", "priority-high"]
        mock_jira.issue.return_value = mock_issue

        client = JiraClient(mock_config)
        client.remove_label("TEST-123", "ai-investigate")

        # Should update issue with label removed
        mock_issue.update.assert_called_once()
        update_call = mock_issue.update.call_args
        new_labels = update_call[1]["fields"]["labels"]
        assert "ai-investigate" not in new_labels
        assert "bug" in new_labels
        assert "priority-high" in new_labels

    def test_remove_label_not_present(self, mock_config, mocker):
        mock_jira = MagicMock()
        mocker.patch("alm_orchestrator.jira_client.JIRA", return_value=mock_jira)

        mock_issue = MagicMock()
        mock_issue.key = "TEST-123"
        mock_issue.fields.labels = ["bug"]
        mock_jira.issue.return_value = mock_issue

        client = JiraClient(mock_config)
        # Should not raise, just no-op
        client.remove_label("TEST-123", "ai-investigate")

        mock_issue.update.assert_not_called()
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_jira_client.py::TestJiraClientUpdates -v
```
Expected: FAIL - add_comment and remove_label methods not found

**Step 3: Add comment, label addition, and label removal methods**

Add to `alm-orchestrator/src/alm_orchestrator/jira_client.py`:

```python
    def add_comment(self, issue_key: str, body: str) -> None:
        """Add a comment to a Jira issue.

        Args:
            issue_key: The issue key (e.g., "TEST-123").
            body: The comment text (supports Jira markup).
        """
        self._jira.add_comment(issue_key, body)

    def add_label(self, issue_key: str, label: str) -> None:
        """Add a label to a Jira issue.

        Args:
            issue_key: The issue key (e.g., "TEST-123").
            label: The label to add.
        """
        issue = self._jira.issue(issue_key)
        current_labels = list(issue.fields.labels)

        if label not in current_labels:
            current_labels.append(label)
            issue.update(fields={"labels": current_labels})

    def remove_label(self, issue_key: str, label: str) -> None:
        """Remove a label from a Jira issue.

        Args:
            issue_key: The issue key (e.g., "TEST-123").
            label: The label to remove.
        """
        issue = self._jira.issue(issue_key)
        current_labels = list(issue.fields.labels)

        if label in current_labels:
            current_labels.remove(label)
            issue.update(fields={"labels": current_labels})
```

**Step 4: Run test to verify it passes**

```bash
cd alm-orchestrator && pytest tests/test_jira_client.py -v
```
Expected: PASS

**Step 5: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/jira_client.py alm-orchestrator/tests/test_jira_client.py
git commit -m "feat: add Jira comment posting and label removal"
```

---

## Task 5: GitHub Client - Repository Operations

**Files:**
- Create: `alm-orchestrator/src/alm_orchestrator/github_client.py`
- Create: `alm-orchestrator/tests/test_github_client.py`

**Step 1: Write failing tests for repo cloning and branch operations**

```python
# alm-orchestrator/tests/test_github_client.py
import os
import tempfile
import pytest
from unittest.mock import MagicMock
from alm_orchestrator.github_client import GitHubClient
from alm_orchestrator.config import Config


@pytest.fixture
def mock_config():
    return Config(
        jira_url="https://test.atlassian.net",
        jira_user="test@example.com",
        jira_api_token="test-token",
        jira_project_key="TEST",
        github_token="ghp_test",
        github_repo="acme-corp/recipe-api",
        anthropic_api_key="sk-ant-test",
    )


class TestGitHubClient:
    def test_initialization(self, mock_config, mocker):
        mock_github_class = mocker.patch("alm_orchestrator.github_client.Github")

        client = GitHubClient(mock_config)

        mock_github_class.assert_called_once_with("ghp_test")

    def test_clone_url_construction(self, mock_config, mocker):
        mocker.patch("alm_orchestrator.github_client.Github")

        client = GitHubClient(mock_config)
        clone_url = client.get_authenticated_clone_url()

        assert clone_url == "https://ghp_test@github.com/acme-corp/recipe-api.git"

    def test_clone_repo_creates_temp_directory(self, mock_config, mocker):
        mocker.patch("alm_orchestrator.github_client.Github")
        mock_run = mocker.patch("subprocess.run")
        mock_run.return_value = MagicMock(returncode=0)

        client = GitHubClient(mock_config)
        work_dir = client.clone_repo()

        assert work_dir is not None
        assert os.path.isabs(work_dir)

        # Verify git clone was called
        mock_run.assert_called()
        clone_call = mock_run.call_args_list[0]
        assert "git" in clone_call[0][0]
        assert "clone" in clone_call[0][0]

    def test_create_branch(self, mock_config, mocker):
        mocker.patch("alm_orchestrator.github_client.Github")
        mock_run = mocker.patch("subprocess.run")
        mock_run.return_value = MagicMock(returncode=0)

        client = GitHubClient(mock_config)
        client.create_branch("/tmp/test-repo", "ai/fix-TEST-123")

        # Should run git checkout -b
        calls = [str(c) for c in mock_run.call_args_list]
        assert any("checkout" in c and "-b" in c for c in calls)

    def test_commit_and_push(self, mock_config, mocker):
        mocker.patch("alm_orchestrator.github_client.Github")
        mock_run = mocker.patch("subprocess.run")
        mock_run.return_value = MagicMock(returncode=0)

        client = GitHubClient(mock_config)
        client.commit_and_push(
            work_dir="/tmp/test-repo",
            branch="ai/fix-TEST-123",
            message="fix: resolve orphaned recipes issue"
        )

        calls = [str(c) for c in mock_run.call_args_list]
        assert any("add" in c for c in calls)
        assert any("commit" in c for c in calls)
        assert any("push" in c for c in calls)

    def test_cleanup_work_dir(self, mock_config, mocker):
        mocker.patch("alm_orchestrator.github_client.Github")
        mock_rmtree = mocker.patch("shutil.rmtree")

        client = GitHubClient(mock_config)
        client.cleanup("/tmp/some-temp-dir")

        mock_rmtree.assert_called_once_with("/tmp/some-temp-dir", ignore_errors=True)
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_github_client.py -v
```
Expected: FAIL - github_client module not found

**Step 3: Implement GitHubClient with repo operations**

```python
# alm-orchestrator/src/alm_orchestrator/github_client.py
"""GitHub API client for the ALM Orchestrator."""

import os
import shutil
import subprocess
import tempfile
from typing import Optional
from github import Github
from alm_orchestrator.config import Config


class GitHubClient:
    """Client for interacting with GitHub API and git operations."""

    def __init__(self, config: Config):
        """Initialize GitHub client with configuration.

        Args:
            config: Application configuration containing GitHub credentials.
        """
        self._config = config
        self._github = Github(config.github_token)
        self._repo = self._github.get_repo(config.github_repo)

    def get_authenticated_clone_url(self) -> str:
        """Get clone URL with embedded auth token.

        Returns:
            HTTPS clone URL with token for authentication.
        """
        return f"https://{self._config.github_token}@github.com/{self._config.github_repo}.git"

    def clone_repo(self, branch: str = "main") -> str:
        """Clone the repository to a temporary directory.

        Args:
            branch: Branch to clone. Defaults to "main".

        Returns:
            Path to the cloned repository working directory.

        Raises:
            subprocess.CalledProcessError: If git clone fails.
        """
        work_dir = tempfile.mkdtemp(prefix="alm-orchestrator-")
        clone_url = self.get_authenticated_clone_url()

        subprocess.run(
            ["git", "clone", "--depth", "1", "--branch", branch, clone_url, work_dir],
            check=True,
            capture_output=True,
        )

        return work_dir

    def create_branch(self, work_dir: str, branch_name: str) -> None:
        """Create and checkout a new branch.

        Args:
            work_dir: Path to the git repository.
            branch_name: Name of the branch to create.

        Raises:
            subprocess.CalledProcessError: If git checkout fails.
        """
        subprocess.run(
            ["git", "checkout", "-b", branch_name],
            cwd=work_dir,
            check=True,
            capture_output=True,
        )

    def commit_and_push(self, work_dir: str, branch: str, message: str) -> None:
        """Stage all changes, commit, and push to remote.

        Args:
            work_dir: Path to the git repository.
            branch: Branch name to push.
            message: Commit message.

        Raises:
            subprocess.CalledProcessError: If any git command fails.
        """
        subprocess.run(
            ["git", "add", "-A"],
            cwd=work_dir,
            check=True,
            capture_output=True,
        )

        subprocess.run(
            ["git", "commit", "-m", message],
            cwd=work_dir,
            check=True,
            capture_output=True,
        )

        subprocess.run(
            ["git", "push", "-u", "origin", branch],
            cwd=work_dir,
            check=True,
            capture_output=True,
        )

    def cleanup(self, work_dir: str) -> None:
        """Remove the temporary working directory.

        Args:
            work_dir: Path to remove.
        """
        shutil.rmtree(work_dir, ignore_errors=True)
```

**Step 4: Run test to verify it passes**

```bash
cd alm-orchestrator && pytest tests/test_github_client.py -v
```
Expected: PASS

**Step 5: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/github_client.py alm-orchestrator/tests/test_github_client.py
git commit -m "feat: add GitHub client with clone/branch/push operations"
```

---

## Task 6: GitHub Client - PR Operations

**Files:**
- Modify: `alm-orchestrator/src/alm_orchestrator/github_client.py`
- Modify: `alm-orchestrator/tests/test_github_client.py`

**Step 1: Write failing tests for PR creation and comments**

Add to `alm-orchestrator/tests/test_github_client.py`:

```python
class TestGitHubClientPR:
    def test_create_pull_request(self, mock_config, mocker):
        mock_github = MagicMock()
        mock_repo = MagicMock()
        mock_pr = MagicMock()
        mock_pr.number = 42
        mock_pr.html_url = "https://github.com/acme-corp/recipe-api/pull/42"
        mock_repo.create_pull.return_value = mock_pr
        mock_github.get_repo.return_value = mock_repo
        mocker.patch("alm_orchestrator.github_client.Github", return_value=mock_github)

        client = GitHubClient(mock_config)
        pr = client.create_pull_request(
            branch="ai/fix-TEST-123",
            title="fix: resolve orphaned recipes issue",
            body="This PR fixes the orphaned recipes bug.\n\nJira: TEST-123"
        )

        assert pr.number == 42
        mock_repo.create_pull.assert_called_once_with(
            title="fix: resolve orphaned recipes issue",
            body="This PR fixes the orphaned recipes bug.\n\nJira: TEST-123",
            head="ai/fix-TEST-123",
            base="main"
        )

    def test_add_pr_comment(self, mock_config, mocker):
        mock_github = MagicMock()
        mock_repo = MagicMock()
        mock_pr = MagicMock()
        mock_repo.get_pull.return_value = mock_pr
        mock_github.get_repo.return_value = mock_repo
        mocker.patch("alm_orchestrator.github_client.Github", return_value=mock_github)

        client = GitHubClient(mock_config)
        client.add_pr_comment(42, "## Code Review\n\nLooks good!")

        mock_repo.get_pull.assert_called_once_with(42)
        mock_pr.create_issue_comment.assert_called_once_with("## Code Review\n\nLooks good!")

    def test_get_pr_by_branch(self, mock_config, mocker):
        mock_github = MagicMock()
        mock_repo = MagicMock()
        mock_pr = MagicMock()
        mock_pr.number = 42
        mock_pr.head.ref = "ai/fix-TEST-123"
        mock_repo.get_pulls.return_value = [mock_pr]
        mock_github.get_repo.return_value = mock_repo
        mocker.patch("alm_orchestrator.github_client.Github", return_value=mock_github)

        client = GitHubClient(mock_config)
        pr = client.get_pr_by_branch("ai/fix-TEST-123")

        assert pr is not None
        assert pr.number == 42

    def test_get_pr_by_branch_not_found(self, mock_config, mocker):
        mock_github = MagicMock()
        mock_repo = MagicMock()
        mock_repo.get_pulls.return_value = []
        mock_github.get_repo.return_value = mock_repo
        mocker.patch("alm_orchestrator.github_client.Github", return_value=mock_github)

        client = GitHubClient(mock_config)
        pr = client.get_pr_by_branch("nonexistent-branch")

        assert pr is None
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_github_client.py::TestGitHubClientPR -v
```
Expected: FAIL - methods not found

**Step 3: Add PR methods to GitHubClient**

Add to `alm-orchestrator/src/alm_orchestrator/github_client.py`:

```python
    def create_pull_request(
        self,
        branch: str,
        title: str,
        body: str,
        base: str = "main"
    ):
        """Create a pull request.

        Args:
            branch: Head branch name.
            title: PR title.
            body: PR description body.
            base: Base branch to merge into. Defaults to "main".

        Returns:
            The created PullRequest object.
        """
        return self._repo.create_pull(
            title=title,
            body=body,
            head=branch,
            base=base
        )

    def add_pr_comment(self, pr_number: int, body: str) -> None:
        """Add a comment to a pull request.

        Args:
            pr_number: The PR number.
            body: Comment text (supports GitHub markdown).
        """
        pr = self._repo.get_pull(pr_number)
        pr.create_issue_comment(body)

    def get_pr_by_branch(self, branch: str):
        """Find an open PR for a given branch.

        Args:
            branch: The head branch name.

        Returns:
            PullRequest object if found, None otherwise.
        """
        prs = self._repo.get_pulls(state="open", head=f"{self._config.github_owner}:{branch}")
        for pr in prs:
            if pr.head.ref == branch:
                return pr
        return None
```

**Step 4: Run test to verify it passes**

```bash
cd alm-orchestrator && pytest tests/test_github_client.py -v
```
Expected: PASS

**Step 5: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/github_client.py alm-orchestrator/tests/test_github_client.py
git commit -m "feat: add GitHub PR creation and comment methods"
```

---

## Task 7: Claude Code Executor

**Files:**
- Create: `alm-orchestrator/src/alm_orchestrator/claude_executor.py`
- Create: `alm-orchestrator/tests/test_claude_executor.py`

**Step 1: Write failing tests for Claude Code CLI execution**

```python
# alm-orchestrator/tests/test_claude_executor.py
import json
import pytest
from unittest.mock import MagicMock
from alm_orchestrator.claude_executor import ClaudeExecutor, ClaudeExecutorError, ClaudeResult


def mock_json_response(content: str, cost: float = 0.01, duration: int = 5000) -> str:
    """Create a mock JSON response from Claude Code."""
    return json.dumps({
        "result": content,
        "cost_usd": cost,
        "duration_ms": duration,
        "session_id": "test-session-123"
    })


class TestClaudeExecutor:
    def test_execute_runs_claude_cli(self, mocker):
        mock_run = mocker.patch("subprocess.run")
        mock_run.return_value = MagicMock(
            returncode=0,
            stdout=mock_json_response("Analysis complete. The root cause is..."),
            stderr=""
        )

        executor = ClaudeExecutor()
        result = executor.execute(
            work_dir="/tmp/repo",
            prompt="Investigate this bug..."
        )

        assert isinstance(result, ClaudeResult)
        assert "Analysis complete" in result.content
        mock_run.assert_called_once()
        call_args = mock_run.call_args
        assert call_args[1]["cwd"] == "/tmp/repo"

    def test_execute_with_timeout(self, mocker):
        mock_run = mocker.patch("subprocess.run")
        mock_run.return_value = MagicMock(
            returncode=0,
            stdout=mock_json_response("Done"),
            stderr=""
        )

        executor = ClaudeExecutor(timeout_seconds=300)
        executor.execute(work_dir="/tmp/repo", prompt="Do something")

        call_args = mock_run.call_args
        assert call_args[1]["timeout"] == 300

    def test_execute_handles_nonzero_exit(self, mocker):
        mock_run = mocker.patch("subprocess.run")
        mock_run.return_value = MagicMock(
            returncode=1,
            stdout="",
            stderr="Error: something went wrong"
        )

        executor = ClaudeExecutor()
        with pytest.raises(ClaudeExecutorError) as exc_info:
            executor.execute(work_dir="/tmp/repo", prompt="Do something")

        assert "something went wrong" in str(exc_info.value)

    def test_execute_handles_timeout(self, mocker):
        import subprocess
        mock_run = mocker.patch("subprocess.run")
        mock_run.side_effect = subprocess.TimeoutExpired(cmd="claude", timeout=300)

        executor = ClaudeExecutor(timeout_seconds=300)
        with pytest.raises(ClaudeExecutorError) as exc_info:
            executor.execute(work_dir="/tmp/repo", prompt="Long task")

        assert "timed out" in str(exc_info.value).lower()

    def test_execute_uses_headless_flags(self, mocker):
        mock_run = mocker.patch("subprocess.run")
        mock_run.return_value = MagicMock(
            returncode=0,
            stdout=mock_json_response("Output"),
            stderr=""
        )

        executor = ClaudeExecutor()
        executor.execute(work_dir="/tmp/repo", prompt="Investigate")

        cmd = mock_run.call_args[0][0]
        assert "-p" in cmd                              # Print mode
        assert "--permission-mode" in cmd               # Permission handling
        assert "acceptEdits" in cmd                     # Auto-approve
        assert "--allowedTools" in cmd                  # Tool whitelist
        assert "--output-format" in cmd                 # Output format
        assert "json" in cmd                            # JSON output

    def test_execute_with_custom_tools(self, mocker):
        mock_run = mocker.patch("subprocess.run")
        mock_run.return_value = MagicMock(
            returncode=0,
            stdout=mock_json_response("Done"),
            stderr=""
        )

        executor = ClaudeExecutor()
        executor.execute(
            work_dir="/tmp/repo",
            prompt="Fix the bug",
            allowed_tools=ClaudeExecutor.TOOLS_READWRITE
        )

        cmd = mock_run.call_args[0][0]
        assert "Bash,Read,Write,Edit,Glob,Grep" in cmd

    def test_execute_parses_json_metadata(self, mocker):
        mock_run = mocker.patch("subprocess.run")
        mock_run.return_value = MagicMock(
            returncode=0,
            stdout=mock_json_response("Result", cost=0.05, duration=10000),
            stderr=""
        )

        executor = ClaudeExecutor()
        result = executor.execute(work_dir="/tmp/repo", prompt="Test")

        assert result.content == "Result"
        assert result.cost_usd == 0.05
        assert result.duration_ms == 10000
        assert result.session_id == "test-session-123"
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_claude_executor.py -v
```
Expected: FAIL - claude_executor module not found

**Step 3: Implement ClaudeExecutor**

```python
# alm-orchestrator/src/alm_orchestrator/claude_executor.py
"""Claude Code CLI executor for the ALM Orchestrator."""

import json
import subprocess
from dataclasses import dataclass
from typing import Optional


class ClaudeExecutorError(Exception):
    """Raised when Claude Code execution fails."""
    pass


@dataclass
class ClaudeResult:
    """Result from a Claude Code execution."""
    content: str
    cost_usd: float
    duration_ms: int
    session_id: str


class ClaudeExecutor:
    """Executes Claude Code CLI commands in headless mode."""

    DEFAULT_TIMEOUT_SECONDS = 600  # 10 minutes

    # Tool profiles for different action types
    TOOLS_READONLY = "Bash,Read,Glob,Grep"
    TOOLS_READWRITE = "Bash,Read,Write,Edit,Glob,Grep"

    def __init__(self, timeout_seconds: Optional[int] = None):
        """Initialize the executor.

        Args:
            timeout_seconds: Maximum time to wait for Claude Code to complete.
                           Defaults to 600 seconds (10 minutes).
        """
        self._timeout = timeout_seconds or self.DEFAULT_TIMEOUT_SECONDS

    def execute(
        self,
        work_dir: str,
        prompt: str,
        allowed_tools: Optional[str] = None
    ) -> ClaudeResult:
        """Execute Claude Code with the given prompt in headless mode.

        Args:
            work_dir: Working directory (the cloned repo).
            prompt: The prompt to send to Claude Code.
            allowed_tools: Comma-separated list of allowed tools.
                          Defaults to TOOLS_READONLY.

        Returns:
            ClaudeResult with content and metadata.

        Raises:
            ClaudeExecutorError: If execution fails or times out.
        """
        tools = allowed_tools or self.TOOLS_READONLY

        cmd = [
            "claude",
            "-p", prompt,                           # Non-interactive print mode
            "--permission-mode", "acceptEdits",     # Auto-approve edits
            "--allowedTools", tools,                # Whitelist tools
            "--output-format", "json",              # Structured output
        ]

        try:
            result = subprocess.run(
                cmd,
                cwd=work_dir,
                capture_output=True,
                text=True,
                timeout=self._timeout,
            )
        except subprocess.TimeoutExpired as e:
            raise ClaudeExecutorError(
                f"Claude Code timed out after {self._timeout} seconds"
            ) from e

        if result.returncode != 0:
            error_msg = result.stderr or result.stdout or "Unknown error"
            raise ClaudeExecutorError(f"Claude Code failed: {error_msg}")

        # Parse JSON output
        try:
            data = json.loads(result.stdout)
            return ClaudeResult(
                content=data.get("result", ""),
                cost_usd=data.get("cost_usd", 0.0),
                duration_ms=data.get("duration_ms", 0),
                session_id=data.get("session_id", ""),
            )
        except json.JSONDecodeError:
            # Fall back to raw output if JSON parsing fails
            return ClaudeResult(
                content=result.stdout,
                cost_usd=0.0,
                duration_ms=0,
                session_id="",
            )

    def execute_with_template(
        self,
        work_dir: str,
        template_path: str,
        context: dict,
        allowed_tools: Optional[str] = None
    ) -> ClaudeResult:
        """Execute Claude Code with a prompt template.

        Args:
            work_dir: Working directory (the cloned repo).
            template_path: Path to the prompt template file.
            context: Dictionary of variables to substitute in the template.
            allowed_tools: Comma-separated list of allowed tools.

        Returns:
            ClaudeResult with content and metadata.

        Raises:
            ClaudeExecutorError: If execution fails.
            FileNotFoundError: If template doesn't exist.
        """
        with open(template_path, "r") as f:
            template = f.read()

        prompt = template.format(**context)
        return self.execute(work_dir, prompt, allowed_tools)
```

**Step 4: Run test to verify it passes**

```bash
cd alm-orchestrator && pytest tests/test_claude_executor.py -v
```
Expected: PASS

**Step 5: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/claude_executor.py alm-orchestrator/tests/test_claude_executor.py
git commit -m "feat: add Claude Code CLI executor"
```

---

## Task 8: Label Router & Action Interface

**Files:**
- Create: `alm-orchestrator/src/alm_orchestrator/actions/__init__.py`
- Create: `alm-orchestrator/src/alm_orchestrator/actions/base.py`
- Create: `alm-orchestrator/src/alm_orchestrator/router.py`
- Create: `alm-orchestrator/tests/test_router.py`

**Step 1: Write failing tests for router and action interface**

```python
# alm-orchestrator/tests/test_router.py
import pytest
from unittest.mock import MagicMock
from alm_orchestrator.router import LabelRouter, UnknownLabelError
from alm_orchestrator.actions.base import BaseAction


class MockAction(BaseAction):
    """Test action implementation."""

    def execute(self, issue, jira_client, github_client, claude_executor):
        return "Mock action executed"


class TestLabelRouter:
    def test_register_and_route(self):
        router = LabelRouter()
        action = MockAction()

        router.register("ai-investigate", action)
        result = router.get_action("ai-investigate")

        assert result is action

    def test_unknown_label_raises(self):
        router = LabelRouter()

        with pytest.raises(UnknownLabelError):
            router.get_action("unknown-label")

    def test_register_multiple_labels(self):
        router = LabelRouter()
        investigate = MockAction()
        impact = MockAction()

        router.register("ai-investigate", investigate)
        router.register("ai-impact", impact)

        assert router.get_action("ai-investigate") is investigate
        assert router.get_action("ai-impact") is impact

    def test_has_action(self):
        router = LabelRouter()
        action = MockAction()
        router.register("ai-investigate", action)

        assert router.has_action("ai-investigate") is True
        assert router.has_action("unknown") is False
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_router.py -v
```
Expected: FAIL - modules not found

**Step 3: Create action base class**

```python
# alm-orchestrator/src/alm_orchestrator/actions/__init__.py
"""Action handlers for AI labels."""

from alm_orchestrator.actions.base import BaseAction

__all__ = ["BaseAction"]
```

```python
# alm-orchestrator/src/alm_orchestrator/actions/base.py
"""Base class for AI action handlers."""

import os
from abc import ABC, abstractmethod
from typing import Any


class BaseAction(ABC):
    """Abstract base class for all AI actions.

    Each action handles a specific AI label (e.g., ai-investigate, ai-fix).
    """

    def __init__(self, prompts_dir: str):
        """Initialize with prompts directory.

        Args:
            prompts_dir: Path to directory containing prompt templates.
        """
        self._prompts_dir = prompts_dir

    @abstractmethod
    def execute(
        self,
        issue: Any,
        jira_client: Any,
        github_client: Any,
        claude_executor: Any
    ) -> str:
        """Execute the action for the given Jira issue.

        Args:
            issue: The Jira issue object.
            jira_client: JiraClient instance for posting comments.
            github_client: GitHubClient instance for repo/PR operations.
            claude_executor: ClaudeExecutor instance for running Claude Code.

        Returns:
            A summary of what was done.
        """
        pass

    @property
    @abstractmethod
    def label(self) -> str:
        """The AI label this action handles (e.g., 'ai-investigate')."""
        pass

    def get_template_path(self) -> str:
        """Get the path to this action's prompt template.

        Convention: ai-{name} label uses {name}.md template.

        Returns:
            Absolute path to the template file.
        """
        template_name = self.label.replace("ai-", "") + ".md"
        return os.path.join(self._prompts_dir, template_name)
```

**Step 4: Create router**

```python
# alm-orchestrator/src/alm_orchestrator/router.py
"""Label-to-action routing for the ALM Orchestrator."""

from typing import Dict
from alm_orchestrator.actions.base import BaseAction


class UnknownLabelError(Exception):
    """Raised when no action is registered for a label."""
    pass


class LabelRouter:
    """Routes AI labels to their corresponding action handlers."""

    def __init__(self):
        """Initialize an empty router."""
        self._actions: Dict[str, BaseAction] = {}

    def register(self, label: str, action: BaseAction) -> None:
        """Register an action handler for a label.

        Args:
            label: The AI label (e.g., "ai-investigate").
            action: The action handler instance.
        """
        self._actions[label] = action

    def get_action(self, label: str) -> BaseAction:
        """Get the action handler for a label.

        Args:
            label: The AI label.

        Returns:
            The registered action handler.

        Raises:
            UnknownLabelError: If no action is registered for the label.
        """
        if label not in self._actions:
            raise UnknownLabelError(f"No action registered for label: {label}")
        return self._actions[label]

    def has_action(self, label: str) -> bool:
        """Check if an action is registered for a label.

        Args:
            label: The AI label.

        Returns:
            True if an action is registered, False otherwise.
        """
        return label in self._actions


def discover_actions(prompts_dir: str) -> LabelRouter:
    """Auto-discover and register all action handlers.

    Scans the actions package for BaseAction subclasses,
    instantiates each with prompts_dir, and registers them.

    Args:
        prompts_dir: Path to prompt templates directory.

    Returns:
        LabelRouter with all discovered actions registered.
    """
    import importlib
    import pkgutil
    from alm_orchestrator import actions

    router = LabelRouter()

    # Iterate through all modules in the actions package
    for importer, modname, ispkg in pkgutil.iter_modules(actions.__path__):
        if modname == "base":
            continue  # Skip the base module

        module = importlib.import_module(f"alm_orchestrator.actions.{modname}")

        # Find all BaseAction subclasses in this module
        for name in dir(module):
            obj = getattr(module, name)
            if (isinstance(obj, type) and
                issubclass(obj, BaseAction) and
                obj is not BaseAction):
                action = obj(prompts_dir)
                router.register(action.label, action)

    return router
```

**Step 5: Run test to verify it passes**

```bash
cd alm-orchestrator && pytest tests/test_router.py -v
```
Expected: PASS

**Step 6: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/actions/ alm-orchestrator/src/alm_orchestrator/router.py alm-orchestrator/tests/test_router.py
git commit -m "feat: add label router and action base class"
```

---

## Task 9: Prompt Templates

**Files:**
- Create: `alm-orchestrator/prompts/investigate.md`
- Create: `alm-orchestrator/prompts/impact.md`
- Create: `alm-orchestrator/prompts/recommend.md`
- Create: `alm-orchestrator/prompts/fix.md`
- Create: `alm-orchestrator/prompts/implement.md`
- Create: `alm-orchestrator/prompts/code_review.md`
- Create: `alm-orchestrator/prompts/security_review.md`

**Step 1: Create investigate prompt template**

```markdown
# prompts/investigate.md
# Root Cause Investigation

## Jira Ticket
**{issue_key}**: {issue_summary}

## Description
{issue_description}

## Your Task

Investigate this issue and identify the root cause. You have access to the full codebase.

1. **Understand the reported problem** - What is the user experiencing?
2. **Explore the codebase** - Find the relevant code paths
3. **Identify the root cause** - What code is causing this behavior?
4. **Explain your findings** - Provide a clear explanation

## Output Format

Provide your findings in this format:

### Summary
[One paragraph explaining the root cause]

### Files Involved
- `path/to/file.java:line` - [what this file does]

### Root Cause
[Detailed explanation of what's wrong and why]

### Evidence
[Code snippets or log analysis that supports your conclusion]
```

**Step 2: Create impact prompt template**

```markdown
# prompts/impact.md
# Impact Analysis

## Jira Ticket
**{issue_key}**: {issue_summary}

## Description
{issue_description}

## Your Task

Analyze the potential impact of changes to address this issue.

1. **Identify affected code** - What files/functions would need to change?
2. **Assess dependencies** - What depends on the affected code?
3. **Evaluate test coverage** - What tests exist? What new tests are needed?
4. **Consider side effects** - What could break?

## Output Format

### Files That Would Change
- `path/to/file.java` - [what changes needed]

### Dependent Code
- `path/to/dependent.java` - [how it's affected]

### Test Impact
- Existing tests: [list tests that would need updating]
- New tests needed: [describe coverage gaps]

### Risk Assessment
[Low/Medium/High] - [explanation of risks and mitigation]
```

**Step 3: Create recommend prompt template**

```markdown
# prompts/recommend.md
# Recommended Approaches

## Jira Ticket
**{issue_key}**: {issue_summary}

## Description
{issue_description}

## Your Task

Propose 2-3 approaches to address this issue. Do not write code, just describe the options.

For each approach:
1. **Describe the approach** - What would be done?
2. **List pros and cons** - Trade-offs of this approach
3. **Estimate complexity** - How much work is involved?

## Output Format

### Option 1: [Name]
**Description:** [What this approach does]

**Pros:**
- [advantage 1]
- [advantage 2]

**Cons:**
- [disadvantage 1]

**Complexity:** [Low/Medium/High]

### Option 2: [Name]
...

### Recommendation
[Which option you recommend and why]
```

**Step 4: Create fix prompt template**

```markdown
# prompts/fix.md
# Bug Fix Implementation

## Jira Ticket
**{issue_key}**: {issue_summary}

## Description
{issue_description}

## Your Task

Fix this bug following TDD principles:

1. **Write a failing test** that reproduces the bug
2. **Implement the fix** with minimal changes
3. **Verify tests pass** including the new test
4. **Keep changes focused** - only fix the reported issue

## Requirements

- Follow existing code conventions
- Add appropriate test coverage
- Do not refactor unrelated code
- Keep the fix minimal and focused

## When Done

Summarize:
- What files you changed
- What the fix does
- How to verify it works
```

**Step 5: Create implement prompt template**

```markdown
# prompts/implement.md
# Feature Implementation

## Jira Ticket
**{issue_key}**: {issue_summary}

## Description
{issue_description}

## Your Task

Implement this feature following TDD principles:

1. **Understand requirements** from the ticket description
2. **Write failing tests** for the feature
3. **Implement the feature** to make tests pass
4. **Refactor if needed** while keeping tests green

## Requirements

- Follow existing code conventions and architecture
- Add comprehensive test coverage
- Update any affected documentation
- Keep the implementation focused on requirements

## When Done

Summarize:
- What files you created/changed
- How the feature works
- How to test it manually
```

**Step 6: Create code review prompt template**

```markdown
# prompts/code_review.md
# Code Review

## Context
Reviewing changes in this repository for quality and correctness.

## Your Task

Perform a thorough code review focusing on:

1. **Correctness** - Does the code do what it claims?
2. **Design** - Is the approach sound? Are there better alternatives?
3. **Readability** - Is the code clear and well-organized?
4. **Testing** - Are there adequate tests? Are edge cases covered?
5. **Performance** - Any obvious performance issues?

## Output Format

### Summary
[Overall assessment - Approve/Request Changes]

### High Priority Issues
[Issues that must be fixed before merging]

### Low Priority Suggestions
[Nice-to-haves that could be addressed later]

### What's Good
[Positive observations about the code]
```

**Step 7: Create security review prompt template**

```markdown
# prompts/security_review.md
# Security Review

## Context
Reviewing changes in this repository for security vulnerabilities.

## Your Task

Perform a security-focused review checking for:

1. **Injection vulnerabilities** - SQL, command, XSS, etc.
2. **Authentication/Authorization** - Proper access controls?
3. **Sensitive data handling** - Secrets, PII, logging
4. **Input validation** - All inputs properly validated?
5. **Dependencies** - Known vulnerable dependencies?
6. **OWASP Top 10** - Any of the common vulnerabilities?

## Output Format

### Summary
[Overall security assessment]

### High Priority Findings
[Security issues that must be fixed - include severity and remediation]

### Low Priority Findings
[Minor security improvements]

### Security Recommendations
[General hardening suggestions]
```

**Step 8: Commit**

```bash
git add alm-orchestrator/prompts/
git commit -m "feat: add prompt templates for all AI actions"
```

---

## Task 10: Analysis Actions

**Files:**
- Create: `alm-orchestrator/src/alm_orchestrator/actions/investigate.py`
- Create: `alm-orchestrator/src/alm_orchestrator/actions/impact.py`
- Create: `alm-orchestrator/src/alm_orchestrator/actions/recommend.py`
- Create: `alm-orchestrator/tests/test_actions/test_investigate.py`

**Step 1: Write failing test for investigate action**

```python
# alm-orchestrator/tests/test_actions/__init__.py
"""Tests for action handlers."""
```

```python
# alm-orchestrator/tests/test_actions/test_investigate.py
import pytest
from unittest.mock import MagicMock, patch
from alm_orchestrator.actions.investigate import InvestigateAction


class TestInvestigateAction:
    def test_label_property(self):
        action = InvestigateAction(prompts_dir="/tmp/prompts")
        assert action.label == "ai-investigate"

    def test_execute_flow(self, mocker):
        # Setup mocks
        mock_issue = MagicMock()
        mock_issue.key = "TEST-123"
        mock_issue.fields.summary = "Bug in recipe deletion"
        mock_issue.fields.description = "When deleting an author, recipes are orphaned"

        mock_jira = MagicMock()
        mock_github = MagicMock()
        mock_github.clone_repo.return_value = "/tmp/work-dir"

        mock_claude = MagicMock()
        mock_claude.execute_with_template.return_value = "Root cause: Missing cascade delete"

        # Mock file reading for template
        mocker.patch("builtins.open", mocker.mock_open(read_data="Template {issue_key}"))

        action = InvestigateAction(prompts_dir="/tmp/prompts")
        result = action.execute(mock_issue, mock_jira, mock_github, mock_claude)

        # Verify clone happened
        mock_github.clone_repo.assert_called_once()

        # Verify Claude was invoked
        mock_claude.execute_with_template.assert_called_once()

        # Verify comment was posted to Jira
        mock_jira.add_comment.assert_called_once()
        comment_body = mock_jira.add_comment.call_args[0][1]
        assert "Root cause" in comment_body

        # Verify label was removed
        mock_jira.remove_label.assert_called_once_with("TEST-123", "ai-investigate")

        # Verify cleanup
        mock_github.cleanup.assert_called_once_with("/tmp/work-dir")
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_actions/test_investigate.py -v
```
Expected: FAIL - module not found

**Step 3: Implement InvestigateAction**

```python
# alm-orchestrator/src/alm_orchestrator/actions/investigate.py
"""Investigate action handler for root cause analysis."""

import os
from alm_orchestrator.actions.base import BaseAction
from alm_orchestrator.claude_executor import ClaudeExecutor


class InvestigateAction(BaseAction):
    """Handles ai-investigate label - performs root cause analysis."""

    def __init__(self, prompts_dir: str):
        """Initialize with prompts directory.

        Args:
            prompts_dir: Path to directory containing prompt templates.
        """
        self._prompts_dir = prompts_dir

    @property
    def label(self) -> str:
        return "ai-investigate"

    def execute(self, issue, jira_client, github_client, claude_executor) -> str:
        """Execute root cause investigation.

        Args:
            issue: Jira issue object.
            jira_client: JiraClient for posting results.
            github_client: GitHubClient for cloning repo.
            claude_executor: ClaudeExecutor for running analysis.

        Returns:
            Summary of the action.
        """
        issue_key = issue.key
        summary = issue.fields.summary
        description = issue.fields.description or ""

        # Clone the repo
        work_dir = github_client.clone_repo()

        try:
            # Run Claude with the investigate template (read-only tools)
            template_path = os.path.join(self._prompts_dir, "investigate.md")
            result = claude_executor.execute_with_template(
                work_dir=work_dir,
                template_path=template_path,
                context={
                    "issue_key": issue_key,
                    "issue_summary": summary,
                    "issue_description": description,
                },
                allowed_tools=ClaudeExecutor.TOOLS_READONLY,
            )

            # Post findings as Jira comment
            comment = f"## AI Investigation Results\n\n{result.content}"
            jira_client.add_comment(issue_key, comment)

            # Remove the label to mark as processed
            jira_client.remove_label(issue_key, self.label)

            return f"Investigation complete for {issue_key}"

        finally:
            # Always cleanup
            github_client.cleanup(work_dir)
```

**Step 4: Implement ImpactAction (similar pattern)**

```python
# alm-orchestrator/src/alm_orchestrator/actions/impact.py
"""Impact analysis action handler."""

import os
from alm_orchestrator.actions.base import BaseAction
from alm_orchestrator.claude_executor import ClaudeExecutor


class ImpactAction(BaseAction):
    """Handles ai-impact label - performs impact analysis."""

    def __init__(self, prompts_dir: str):
        self._prompts_dir = prompts_dir

    @property
    def label(self) -> str:
        return "ai-impact"

    def execute(self, issue, jira_client, github_client, claude_executor) -> str:
        issue_key = issue.key
        summary = issue.fields.summary
        description = issue.fields.description or ""

        work_dir = github_client.clone_repo()

        try:
            template_path = os.path.join(self._prompts_dir, "impact.md")
            result = claude_executor.execute_with_template(
                work_dir=work_dir,
                template_path=template_path,
                context={
                    "issue_key": issue_key,
                    "issue_summary": summary,
                    "issue_description": description,
                },
                allowed_tools=ClaudeExecutor.TOOLS_READONLY,
            )

            comment = f"## AI Impact Analysis\n\n{result.content}"
            jira_client.add_comment(issue_key, comment)
            jira_client.remove_label(issue_key, self.label)

            return f"Impact analysis complete for {issue_key}"

        finally:
            github_client.cleanup(work_dir)
```

**Step 5: Implement RecommendAction (similar pattern)**

```python
# alm-orchestrator/src/alm_orchestrator/actions/recommend.py
"""Recommendation action handler."""

import os
from alm_orchestrator.actions.base import BaseAction
from alm_orchestrator.claude_executor import ClaudeExecutor


class RecommendAction(BaseAction):
    """Handles ai-recommend label - suggests approaches."""

    def __init__(self, prompts_dir: str):
        self._prompts_dir = prompts_dir

    @property
    def label(self) -> str:
        return "ai-recommend"

    def execute(self, issue, jira_client, github_client, claude_executor) -> str:
        issue_key = issue.key
        summary = issue.fields.summary
        description = issue.fields.description or ""

        work_dir = github_client.clone_repo()

        try:
            template_path = os.path.join(self._prompts_dir, "recommend.md")
            result = claude_executor.execute_with_template(
                work_dir=work_dir,
                template_path=template_path,
                context={
                    "issue_key": issue_key,
                    "issue_summary": summary,
                    "issue_description": description,
                },
                allowed_tools=ClaudeExecutor.TOOLS_READONLY,
            )

            comment = f"## AI Recommendations\n\n{result.content}"
            jira_client.add_comment(issue_key, comment)
            jira_client.remove_label(issue_key, self.label)

            return f"Recommendations posted for {issue_key}"

        finally:
            github_client.cleanup(work_dir)
```

**Step 6: Run tests to verify they pass**

```bash
cd alm-orchestrator && pytest tests/test_actions/ -v
```
Expected: PASS

**Step 7: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/actions/ alm-orchestrator/tests/test_actions/
git commit -m "feat: add analysis actions (investigate, impact, recommend)"
```

---

## Task 11: Code Change Actions

**Files:**
- Create: `alm-orchestrator/src/alm_orchestrator/actions/fix.py`
- Create: `alm-orchestrator/src/alm_orchestrator/actions/implement.py`
- Create: `alm-orchestrator/tests/test_actions/test_fix.py`

**Step 1: Write failing test for fix action**

```python
# alm-orchestrator/tests/test_actions/test_fix.py
import pytest
from unittest.mock import MagicMock
from alm_orchestrator.actions.fix import FixAction


class TestFixAction:
    def test_label_property(self):
        action = FixAction(prompts_dir="/tmp/prompts")
        assert action.label == "ai-fix"

    def test_execute_creates_pr(self, mocker):
        mock_issue = MagicMock()
        mock_issue.key = "TEST-123"
        mock_issue.fields.summary = "Fix orphaned recipes"
        mock_issue.fields.description = "Delete cascades incorrectly"

        mock_jira = MagicMock()

        mock_pr = MagicMock()
        mock_pr.number = 42
        mock_pr.html_url = "https://github.com/owner/repo/pull/42"

        mock_github = MagicMock()
        mock_github.clone_repo.return_value = "/tmp/work-dir"
        mock_github.create_pull_request.return_value = mock_pr

        mock_claude = MagicMock()
        mock_claude.execute_with_template.return_value = "Fixed the cascade delete"

        mocker.patch("builtins.open", mocker.mock_open(read_data="Template {issue_key}"))

        action = FixAction(prompts_dir="/tmp/prompts")
        result = action.execute(mock_issue, mock_jira, mock_github, mock_claude)

        # Verify branch was created
        mock_github.create_branch.assert_called_once()
        branch_name = mock_github.create_branch.call_args[0][1]
        assert "TEST-123" in branch_name

        # Verify changes were committed and pushed
        mock_github.commit_and_push.assert_called_once()

        # Verify PR was created
        mock_github.create_pull_request.assert_called_once()
        pr_args = mock_github.create_pull_request.call_args
        assert "TEST-123" in pr_args[1]["title"] or "TEST-123" in pr_args[1]["body"]

        # Verify Jira comment with PR link
        mock_jira.add_comment.assert_called()
        comment_body = mock_jira.add_comment.call_args[0][1]
        assert "pull/42" in comment_body or mock_pr.html_url in comment_body

        # Verify label removed
        mock_jira.remove_label.assert_called_with("TEST-123", "ai-fix")
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_actions/test_fix.py -v
```
Expected: FAIL - module not found

**Step 3: Implement FixAction**

```python
# alm-orchestrator/src/alm_orchestrator/actions/fix.py
"""Fix action handler for bug fixes that create PRs."""

import os
from alm_orchestrator.actions.base import BaseAction
from alm_orchestrator.claude_executor import ClaudeExecutor


class FixAction(BaseAction):
    """Handles ai-fix label - implements bug fix and creates PR."""

    def __init__(self, prompts_dir: str):
        self._prompts_dir = prompts_dir

    @property
    def label(self) -> str:
        return "ai-fix"

    def execute(self, issue, jira_client, github_client, claude_executor) -> str:
        issue_key = issue.key
        summary = issue.fields.summary
        description = issue.fields.description or ""

        # Clone and create branch
        work_dir = github_client.clone_repo()
        branch_name = f"ai/fix-{issue_key.lower()}"

        try:
            github_client.create_branch(work_dir, branch_name)

            # Run Claude to implement the fix (read-write tools)
            template_path = os.path.join(self._prompts_dir, "fix.md")
            result = claude_executor.execute_with_template(
                work_dir=work_dir,
                template_path=template_path,
                context={
                    "issue_key": issue_key,
                    "issue_summary": summary,
                    "issue_description": description,
                },
                allowed_tools=ClaudeExecutor.TOOLS_READWRITE,
            )

            # Commit and push changes
            commit_message = f"fix: {summary}\n\nJira: {issue_key}"
            github_client.commit_and_push(work_dir, branch_name, commit_message)

            # Create PR
            pr = github_client.create_pull_request(
                branch=branch_name,
                title=f"fix: {summary} [{issue_key}]",
                body=f"## Summary\n\nFixes {issue_key}: {summary}\n\n## AI Implementation\n\n{result.content}\n\n---\n*This PR was created by AI.*"
            )

            # Post PR link to Jira
            comment = f"## AI Fix Created\n\nPull Request: {pr.html_url}\n\nReview the changes and merge when ready."
            jira_client.add_comment(issue_key, comment)

            # Remove label
            jira_client.remove_label(issue_key, self.label)

            return f"Fix PR created for {issue_key}: {pr.html_url}"

        finally:
            github_client.cleanup(work_dir)
```

**Step 4: Implement ImplementAction (similar pattern)**

```python
# alm-orchestrator/src/alm_orchestrator/actions/implement.py
"""Implement action handler for feature implementation."""

import os
from alm_orchestrator.actions.base import BaseAction
from alm_orchestrator.claude_executor import ClaudeExecutor


class ImplementAction(BaseAction):
    """Handles ai-implement label - implements feature and creates PR."""

    def __init__(self, prompts_dir: str):
        self._prompts_dir = prompts_dir

    @property
    def label(self) -> str:
        return "ai-implement"

    def execute(self, issue, jira_client, github_client, claude_executor) -> str:
        issue_key = issue.key
        summary = issue.fields.summary
        description = issue.fields.description or ""

        work_dir = github_client.clone_repo()
        branch_name = f"ai/feature-{issue_key.lower()}"

        try:
            github_client.create_branch(work_dir, branch_name)

            # Run Claude to implement the feature (read-write tools)
            template_path = os.path.join(self._prompts_dir, "implement.md")
            result = claude_executor.execute_with_template(
                work_dir=work_dir,
                template_path=template_path,
                context={
                    "issue_key": issue_key,
                    "issue_summary": summary,
                    "issue_description": description,
                },
                allowed_tools=ClaudeExecutor.TOOLS_READWRITE,
            )

            commit_message = f"feat: {summary}\n\nJira: {issue_key}"
            github_client.commit_and_push(work_dir, branch_name, commit_message)

            pr = github_client.create_pull_request(
                branch=branch_name,
                title=f"feat: {summary} [{issue_key}]",
                body=f"## Summary\n\nImplements {issue_key}: {summary}\n\n## Description\n\n{description}\n\n## AI Implementation\n\n{result.content}\n\n---\n*This PR was created by AI.*"
            )

            comment = f"## AI Implementation Created\n\nPull Request: {pr.html_url}\n\nReview the changes and merge when ready."
            jira_client.add_comment(issue_key, comment)
            jira_client.remove_label(issue_key, self.label)

            return f"Feature PR created for {issue_key}: {pr.html_url}"

        finally:
            github_client.cleanup(work_dir)
```

**Step 5: Run tests**

```bash
cd alm-orchestrator && pytest tests/test_actions/test_fix.py -v
```
Expected: PASS

**Step 6: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/actions/fix.py alm-orchestrator/src/alm_orchestrator/actions/implement.py alm-orchestrator/tests/test_actions/test_fix.py
git commit -m "feat: add code change actions (fix, implement) with PR creation"
```

---

## Task 12: Review Actions

**Files:**
- Create: `alm-orchestrator/src/alm_orchestrator/actions/code_review.py`
- Create: `alm-orchestrator/src/alm_orchestrator/actions/security_review.py`
- Create: `alm-orchestrator/tests/test_actions/test_code_review.py`

**Step 1: Write failing test for code review action**

```python
# alm-orchestrator/tests/test_actions/test_code_review.py
import pytest
from unittest.mock import MagicMock
from alm_orchestrator.actions.code_review import CodeReviewAction


class TestCodeReviewAction:
    def test_label_property(self):
        action = CodeReviewAction(prompts_dir="/tmp/prompts")
        assert action.label == "ai-code-review"

    def test_execute_reviews_pr(self, mocker):
        mock_issue = MagicMock()
        mock_issue.key = "TEST-123"
        mock_issue.fields.summary = "Review fix for orphaned recipes"
        mock_issue.fields.description = "PR: https://github.com/owner/repo/pull/42"

        mock_jira = MagicMock()

        mock_pr = MagicMock()
        mock_pr.number = 42

        mock_github = MagicMock()
        mock_github.clone_repo.return_value = "/tmp/work-dir"
        mock_github.get_pr_by_branch.return_value = mock_pr

        mock_claude = MagicMock()
        mock_claude.execute_with_template.return_value = "## Code Review\n\nApproved with minor suggestions."

        mocker.patch("builtins.open", mocker.mock_open(read_data="Template"))

        action = CodeReviewAction(prompts_dir="/tmp/prompts")
        # Need to pass PR number somehow - via description or custom field
        result = action.execute(mock_issue, mock_jira, mock_github, mock_claude)

        # Verify PR comment was posted
        mock_github.add_pr_comment.assert_called_once()
        comment = mock_github.add_pr_comment.call_args[0][1]
        assert "Code Review" in comment

        # Verify Jira label removed
        mock_jira.remove_label.assert_called_with("TEST-123", "ai-code-review")
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_actions/test_code_review.py -v
```
Expected: FAIL - module not found

**Step 3: Implement CodeReviewAction**

```python
# alm-orchestrator/src/alm_orchestrator/actions/code_review.py
"""Code review action handler."""

import os
import re
from alm_orchestrator.actions.base import BaseAction
from alm_orchestrator.claude_executor import ClaudeExecutor


class CodeReviewAction(BaseAction):
    """Handles ai-code-review label - performs code review on PR."""

    def __init__(self, prompts_dir: str):
        self._prompts_dir = prompts_dir

    @property
    def label(self) -> str:
        return "ai-code-review"

    def _extract_pr_number(self, description: str) -> int | None:
        """Extract PR number from issue description.

        Looks for patterns like:
        - PR: https://github.com/owner/repo/pull/42
        - Pull Request: #42
        - PR #42
        """
        patterns = [
            r"github\.com/[^/]+/[^/]+/pull/(\d+)",
            r"PR[:\s#]+(\d+)",
            r"Pull Request[:\s#]+(\d+)",
        ]
        for pattern in patterns:
            match = re.search(pattern, description, re.IGNORECASE)
            if match:
                return int(match.group(1))
        return None

    def execute(self, issue, jira_client, github_client, claude_executor) -> str:
        issue_key = issue.key
        description = issue.fields.description or ""

        pr_number = self._extract_pr_number(description)
        if not pr_number:
            jira_client.add_comment(
                issue_key,
                "## AI Code Review Failed\n\nCould not find PR number in issue description. "
                "Please include the PR URL or number."
            )
            jira_client.remove_label(issue_key, self.label)
            return f"No PR found for {issue_key}"

        work_dir = github_client.clone_repo()

        try:
            # Run Claude for code review (read-only tools)
            template_path = os.path.join(self._prompts_dir, "code_review.md")
            result = claude_executor.execute_with_template(
                work_dir=work_dir,
                template_path=template_path,
                context={"issue_key": issue_key},
                allowed_tools=ClaudeExecutor.TOOLS_READONLY,
            )

            # Post review as PR comment
            comment = f"## AI Code Review\n\n{result.content}"
            github_client.add_pr_comment(pr_number, comment)

            # Notify in Jira
            jira_client.add_comment(
                issue_key,
                f"## AI Code Review Complete\n\nReview posted to PR #{pr_number}"
            )
            jira_client.remove_label(issue_key, self.label)

            return f"Code review complete for PR #{pr_number}"

        finally:
            github_client.cleanup(work_dir)
```

**Step 4: Implement SecurityReviewAction**

```python
# alm-orchestrator/src/alm_orchestrator/actions/security_review.py
"""Security review action handler."""

import os
import re
from alm_orchestrator.actions.base import BaseAction
from alm_orchestrator.claude_executor import ClaudeExecutor


class SecurityReviewAction(BaseAction):
    """Handles ai-security-review label - performs security review on PR."""

    def __init__(self, prompts_dir: str):
        self._prompts_dir = prompts_dir

    @property
    def label(self) -> str:
        return "ai-security-review"

    def _extract_pr_number(self, description: str) -> int | None:
        patterns = [
            r"github\.com/[^/]+/[^/]+/pull/(\d+)",
            r"PR[:\s#]+(\d+)",
            r"Pull Request[:\s#]+(\d+)",
        ]
        for pattern in patterns:
            match = re.search(pattern, description, re.IGNORECASE)
            if match:
                return int(match.group(1))
        return None

    def execute(self, issue, jira_client, github_client, claude_executor) -> str:
        issue_key = issue.key
        description = issue.fields.description or ""

        pr_number = self._extract_pr_number(description)
        if not pr_number:
            jira_client.add_comment(
                issue_key,
                "## AI Security Review Failed\n\nCould not find PR number in issue description."
            )
            jira_client.remove_label(issue_key, self.label)
            return f"No PR found for {issue_key}"

        work_dir = github_client.clone_repo()

        try:
            # Run Claude for security review (read-only tools)
            template_path = os.path.join(self._prompts_dir, "security_review.md")
            result = claude_executor.execute_with_template(
                work_dir=work_dir,
                template_path=template_path,
                context={"issue_key": issue_key},
                allowed_tools=ClaudeExecutor.TOOLS_READONLY,
            )

            comment = f"## AI Security Review\n\n{result.content}"
            github_client.add_pr_comment(pr_number, comment)

            jira_client.add_comment(
                issue_key,
                f"## AI Security Review Complete\n\nReview posted to PR #{pr_number}"
            )
            jira_client.remove_label(issue_key, self.label)

            return f"Security review complete for PR #{pr_number}"

        finally:
            github_client.cleanup(work_dir)
```

**Step 5: Run tests**

```bash
cd alm-orchestrator && pytest tests/test_actions/test_code_review.py -v
```
Expected: PASS

**Step 6: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/actions/code_review.py alm-orchestrator/src/alm_orchestrator/actions/security_review.py alm-orchestrator/tests/test_actions/test_code_review.py
git commit -m "feat: add review actions (code_review, security_review)"
```

---

## Task 13: Main Daemon Loop

**Files:**
- Create: `alm-orchestrator/src/alm_orchestrator/daemon.py`
- Create: `alm-orchestrator/tests/test_daemon.py`

**Step 1: Write failing test for daemon**

```python
# alm-orchestrator/tests/test_daemon.py
import pytest
from unittest.mock import MagicMock, patch
from alm_orchestrator.daemon import Daemon
from alm_orchestrator.config import Config


@pytest.fixture
def mock_config():
    return Config(
        jira_url="https://test.atlassian.net",
        jira_user="test@example.com",
        jira_api_token="test-token",
        jira_project_key="TEST",
        github_token="ghp_test",
        github_repo="owner/repo",
        anthropic_api_key="sk-ant-test",
        poll_interval_seconds=1,
    )


class TestDaemon:
    def test_initialization(self, mock_config, mocker):
        mocker.patch("alm_orchestrator.daemon.JiraClient")
        mocker.patch("alm_orchestrator.daemon.GitHubClient")
        mocker.patch("alm_orchestrator.daemon.ClaudeExecutor")

        daemon = Daemon(mock_config, prompts_dir="/tmp/prompts")

        assert daemon is not None

    def test_single_poll_processes_issues(self, mock_config, mocker):
        mock_jira = MagicMock()
        mock_github = MagicMock()
        mock_claude = MagicMock()

        mock_issue = MagicMock()
        mock_issue.key = "TEST-123"
        mock_issue.fields.labels = ["ai-investigate"]
        mock_jira.fetch_issues_with_ai_labels.return_value = [mock_issue]
        mock_jira.get_ai_labels.return_value = ["ai-investigate"]

        mocker.patch("alm_orchestrator.daemon.JiraClient", return_value=mock_jira)
        mocker.patch("alm_orchestrator.daemon.GitHubClient", return_value=mock_github)
        mocker.patch("alm_orchestrator.daemon.ClaudeExecutor", return_value=mock_claude)

        mock_action = MagicMock()
        mock_router = MagicMock()
        mock_router.has_action.return_value = True
        mock_router.get_action.return_value = mock_action

        daemon = Daemon(mock_config, prompts_dir="/tmp/prompts")
        daemon._router = mock_router

        daemon.poll_once()

        # Verify action was executed
        mock_action.execute.assert_called_once()

    def test_run_can_be_stopped(self, mock_config, mocker):
        mocker.patch("alm_orchestrator.daemon.JiraClient")
        mocker.patch("alm_orchestrator.daemon.GitHubClient")
        mocker.patch("alm_orchestrator.daemon.ClaudeExecutor")

        daemon = Daemon(mock_config, prompts_dir="/tmp/prompts")

        # Stop immediately
        daemon.stop()
        daemon.run()  # Should return immediately

        assert daemon._running is False
```

**Step 2: Run test to verify it fails**

```bash
cd alm-orchestrator && pytest tests/test_daemon.py -v
```
Expected: FAIL - daemon module not found

**Step 3: Implement Daemon**

```python
# alm-orchestrator/src/alm_orchestrator/daemon.py
"""Main daemon loop for the ALM Orchestrator."""

import logging
import signal
import time

from alm_orchestrator.config import Config
from alm_orchestrator.jira_client import JiraClient
from alm_orchestrator.github_client import GitHubClient
from alm_orchestrator.claude_executor import ClaudeExecutor
from alm_orchestrator.router import discover_actions


logger = logging.getLogger(__name__)


class Daemon:
    """Long-running daemon that polls Jira and processes AI labels."""

    def __init__(self, config: Config, prompts_dir: str):
        """Initialize the daemon.

        Args:
            config: Application configuration.
            prompts_dir: Path to prompt templates directory.
        """
        self._config = config
        self._prompts_dir = prompts_dir
        self._running = False

        # Initialize clients
        self._jira = JiraClient(config)
        self._github = GitHubClient(config)
        self._claude = ClaudeExecutor()

        # Auto-discover and register all actions
        self._router = discover_actions(prompts_dir)
        logger.info(f"Discovered {len(self._router._actions)} action(s)")

        # Setup signal handlers
        signal.signal(signal.SIGINT, self._handle_signal)
        signal.signal(signal.SIGTERM, self._handle_signal)

    def _handle_signal(self, signum, frame):
        """Handle shutdown signals gracefully."""
        logger.info(f"Received signal {signum}, shutting down...")
        self.stop()

    def stop(self) -> None:
        """Stop the daemon."""
        self._running = False

    def poll_once(self) -> int:
        """Execute a single poll cycle.

        Returns:
            Number of issues processed.
        """
        issues = self._jira.fetch_issues_with_ai_labels()
        processed = 0

        for issue in issues:
            ai_labels = self._jira.get_ai_labels(issue)

            for label in ai_labels:
                if self._router.has_action(label):
                    # Mark as processing to prevent duplicate pickup
                    self._jira.add_label(issue.key, JiraClient.PROCESSING_LABEL)

                    try:
                        logger.info(f"Processing {issue.key} with action: {label}")
                        action = self._router.get_action(label)
                        result = action.execute(
                            issue=issue,
                            jira_client=self._jira,
                            github_client=self._github,
                            claude_executor=self._claude,
                        )
                        logger.info(f"Completed: {result}")
                        processed += 1
                    except Exception as e:
                        logger.error(f"Error processing {issue.key}/{label}: {e}")
                        # Post error to Jira as comment (fail fast)
                        self._jira.add_comment(
                            issue.key,
                            f"## AI Action Failed\n\n**Label:** {label}\n**Error:** {str(e)}"
                        )
                        # Remove the action label so it won't retry automatically
                        self._jira.remove_label(issue.key, label)
                    finally:
                        # Always remove processing label
                        self._jira.remove_label(issue.key, JiraClient.PROCESSING_LABEL)

        return processed

    def run(self) -> None:
        """Run the daemon loop."""
        self._running = True
        poll_interval = self._config.poll_interval_seconds

        logger.info(f"Starting daemon, polling every {poll_interval} seconds")

        while self._running:
            try:
                processed = self.poll_once()
                if processed > 0:
                    logger.info(f"Processed {processed} issue(s)")
            except Exception as e:
                logger.error(f"Error in poll cycle: {e}")

            # Sleep in small increments to allow for quick shutdown
            for _ in range(poll_interval):
                if not self._running:
                    break
                time.sleep(1)

        logger.info("Daemon stopped")
```

**Step 4: Run tests**

```bash
cd alm-orchestrator && pytest tests/test_daemon.py -v
```
Expected: PASS

**Step 5: Commit**

```bash
git add alm-orchestrator/src/alm_orchestrator/daemon.py alm-orchestrator/tests/test_daemon.py
git commit -m "feat: add main daemon loop with signal handling"
```

---

## Task 14: Entry Point & CLI

**Files:**
- Create: `alm-orchestrator/main.py`
- Modify: `alm-orchestrator/pyproject.toml` (add entry point)

**Step 1: Create main entry point**

```python
# alm-orchestrator/main.py
#!/usr/bin/env python3
"""ALM Orchestrator - Jira + Claude Code + GitHub integration daemon."""

import argparse
import json
import logging
import os
import sys
from datetime import datetime
from pathlib import Path

from dotenv import load_dotenv

from alm_orchestrator.config import Config, ConfigError
from alm_orchestrator.daemon import Daemon


class JSONFormatter(logging.Formatter):
    """Format log records as JSON for structured logging."""

    def format(self, record):
        log_data = {
            "timestamp": datetime.utcnow().isoformat() + "Z",
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        return json.dumps(log_data)


def setup_logging(verbose: bool = False, logs_dir: str = "logs") -> None:
    """Configure dual logging: console + structured JSON file.

    Args:
        verbose: If True, console shows DEBUG level.
        logs_dir: Directory for log files.
    """
    # Create logs directory if needed
    Path(logs_dir).mkdir(parents=True, exist_ok=True)

    # Generate log filename with timestamp
    timestamp = datetime.now().strftime("%Y%m%d-%H%M%S")
    log_file = Path(logs_dir) / f"run-{timestamp}.json"

    # Root logger configuration
    root_logger = logging.getLogger()
    root_logger.setLevel(logging.DEBUG)  # Capture all, handlers filter

    # Console handler - human readable
    console_handler = logging.StreamHandler()
    console_handler.setLevel(logging.DEBUG if verbose else logging.INFO)
    console_handler.setFormatter(logging.Formatter(
        "%(asctime)s [%(levelname)s] %(name)s: %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S"
    ))
    root_logger.addHandler(console_handler)

    # File handler - JSON structured, DEBUG level
    file_handler = logging.FileHandler(log_file)
    file_handler.setLevel(logging.DEBUG)
    file_handler.setFormatter(JSONFormatter())
    root_logger.addHandler(file_handler)

    logging.info(f"Logging to: {log_file}")


def get_prompts_dir() -> str:
    """Get path to prompts directory."""
    # Look relative to this file
    this_dir = Path(__file__).parent
    prompts_dir = this_dir / "prompts"
    if prompts_dir.exists():
        return str(prompts_dir)

    # Fall back to current directory
    return str(Path.cwd() / "prompts")


def main() -> int:
    """Main entry point."""
    parser = argparse.ArgumentParser(
        description="ALM Orchestrator - Poll Jira for AI labels and invoke Claude Code"
    )
    parser.add_argument(
        "--poll-interval",
        type=int,
        help="Override poll interval in seconds (default: from env or 30)",
    )
    parser.add_argument(
        "--dry-run",
        action="store_true",
        help="Poll once and exit without processing",
    )
    parser.add_argument(
        "--verbose", "-v",
        action="store_true",
        help="Enable verbose logging",
    )
    parser.add_argument(
        "--env-file",
        type=str,
        default=".env",
        help="Path to .env file (default: .env)",
    )
    parser.add_argument(
        "--logs-dir",
        type=str,
        default="logs",
        help="Directory for log files (default: logs)",
    )

    args = parser.parse_args()

    setup_logging(args.verbose, args.logs_dir)
    logger = logging.getLogger(__name__)

    # Load environment variables
    if os.path.exists(args.env_file):
        load_dotenv(args.env_file)
        logger.info(f"Loaded environment from {args.env_file}")

    # Override poll interval if specified
    if args.poll_interval:
        os.environ["POLL_INTERVAL_SECONDS"] = str(args.poll_interval)

    try:
        config = Config.from_env()
    except ConfigError as e:
        logger.error(f"Configuration error: {e}")
        return 1

    prompts_dir = get_prompts_dir()
    if not os.path.exists(prompts_dir):
        logger.error(f"Prompts directory not found: {prompts_dir}")
        return 1

    logger.info(f"Using prompts from: {prompts_dir}")

    daemon = Daemon(config, prompts_dir)

    if args.dry_run:
        logger.info("Dry run mode - polling once")
        issues_found = daemon.poll_once()
        logger.info(f"Found {issues_found} issues with AI labels")
        return 0

    daemon.run()
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Step 2: Update pyproject.toml with entry point**

Add to `alm-orchestrator/pyproject.toml`:

```toml
[project.scripts]
alm-orchestrator = "main:main"
```

**Step 3: Verify CLI works**

```bash
cd alm-orchestrator && python main.py --help
```
Expected: Help text displayed

**Step 4: Commit**

```bash
git add alm-orchestrator/main.py alm-orchestrator/pyproject.toml
git commit -m "feat: add CLI entry point with argparse"
```

---

## Task 15: Run Full Test Suite

**Step 1: Run all tests**

```bash
cd alm-orchestrator && pytest tests/ -v
```
Expected: All tests pass

**Step 2: Verify project installs cleanly**

```bash
cd alm-orchestrator && pip install -e ".[dev]"
```
Expected: Successfully installed

**Step 3: Final commit**

```bash
git add .
git commit -m "chore: alm-orchestrator complete"
```

---

## Summary

The ALM Orchestrator is complete with:

| Component | Status |
|-----------|--------|
| Configuration module | Done |
| Jira client (poll, comment, labels) | Done |
| GitHub client (clone, branch, PR) | Done |
| Claude Code executor | Done |
| Label router | Done |
| 7 action handlers | Done |
| Main daemon loop | Done |
| CLI with argparse | Done |
| Prompt templates | Done |

**Labels Supported:**

| Label | Action | Creates PR? |
|-------|--------|-------------|
| `ai-investigate` | Root cause analysis | No |
| `ai-impact` | Impact analysis | No |
| `ai-recommend` | Suggest approaches | No |
| `ai-fix` | Bug fix implementation | Yes |
| `ai-implement` | Feature implementation | Yes |
| `ai-code-review` | Code review on PR | No |
| `ai-security-review` | Security review on PR | No |

**Usage:**

```bash
# Start daemon with default settings
python main.py

# Start with custom poll interval
python main.py --poll-interval 10

# Dry run (poll once, don't process)
python main.py --dry-run

# Verbose logging
python main.py -v
```
