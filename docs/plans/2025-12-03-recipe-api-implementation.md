# Recipe REST API Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a Spring Boot REST API for recipes with seeded data and intentional bugs for AI demo purposes.

**Architecture:** Standard Spring Boot layered architecture — entities, JPA repositories, REST controllers. H2 in-memory database with data loaded on startup via CommandLineRunner.

**Tech Stack:** Java 17+, Spring Boot 3.x, Spring Data JPA, H2 Database, Maven, JUnit 5

---

## Task 1: Project Setup

**Files:**
- Create: `recipe-api/pom.xml`
- Create: `recipe-api/src/main/java/com/example/recipeapi/RecipeApiApplication.java`
- Create: `recipe-api/src/main/resources/application.properties`

**Step 1: Create project directory structure**

```bash
mkdir -p recipe-api/src/main/java/com/example/recipeapi
mkdir -p recipe-api/src/main/resources
mkdir -p recipe-api/src/test/java/com/example/recipeapi
```

**Step 2: Create pom.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>recipe-api</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>recipe-api</name>
    <description>Recipe REST API for AI integration demo</description>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

**Step 3: Create application.properties**

```properties
spring.application.name=recipe-api
spring.datasource.url=jdbc:h2:mem:recipedb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.h2.console.enabled=true
```

**Step 4: Create main application class**

```java
package com.example.recipeapi;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class RecipeApiApplication {
    public static void main(String[] args) {
        SpringApplication.run(RecipeApiApplication.class, args);
    }
}
```

**Step 5: Verify project compiles**

```bash
cd recipe-api && ./mvnw compile
```
Expected: BUILD SUCCESS

**Step 6: Commit**

```bash
git add recipe-api/
git commit -m "feat: initialize Spring Boot recipe-api project"
```

---

## Task 2: Author Entity and Repository

**Files:**
- Create: `recipe-api/src/main/java/com/example/recipeapi/entity/Author.java`
- Create: `recipe-api/src/main/java/com/example/recipeapi/repository/AuthorRepository.java`
- Create: `recipe-api/src/test/java/com/example/recipeapi/repository/AuthorRepositoryTest.java`

**Step 1: Write failing test for Author entity persistence**

```java
package com.example.recipeapi.repository;

import com.example.recipeapi.entity.Author;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest
class AuthorRepositoryTest {

    @Autowired
    private AuthorRepository authorRepository;

    @Test
    void shouldSaveAndRetrieveAuthor() {
        Author author = new Author();
        author.setName("Eliza Acton");

        Author saved = authorRepository.save(author);

        assertThat(saved.getId()).isNotNull();
        assertThat(saved.getName()).isEqualTo("Eliza Acton");
    }
}
```

**Step 2: Run test to verify it fails**

```bash
cd recipe-api && ./mvnw test -Dtest=AuthorRepositoryTest
```
Expected: FAIL - Author class not found

**Step 3: Create Author entity**

```java
package com.example.recipeapi.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Author {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

**Step 4: Create AuthorRepository**

```java
package com.example.recipeapi.repository;

import com.example.recipeapi.entity.Author;
import org.springframework.data.jpa.repository.JpaRepository;

public interface AuthorRepository extends JpaRepository<Author, Long> {
}
```

**Step 5: Run test to verify it passes**

```bash
cd recipe-api && ./mvnw test -Dtest=AuthorRepositoryTest
```
Expected: PASS

**Step 6: Commit**

```bash
git add recipe-api/src/
git commit -m "feat: add Author entity and repository"
```

---

## Task 3: Recipe Entity and Repository

**Files:**
- Create: `recipe-api/src/main/java/com/example/recipeapi/entity/Recipe.java`
- Create: `recipe-api/src/main/java/com/example/recipeapi/repository/RecipeRepository.java`
- Create: `recipe-api/src/test/java/com/example/recipeapi/repository/RecipeRepositoryTest.java`

**Step 1: Write failing test for Recipe entity**

```java
package com.example.recipeapi.repository;

import com.example.recipeapi.entity.Author;
import com.example.recipeapi.entity.Recipe;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest
class RecipeRepositoryTest {

    @Autowired
    private RecipeRepository recipeRepository;

    @Autowired
    private AuthorRepository authorRepository;

    @Test
    void shouldSaveRecipeWithAuthor() {
        Author author = new Author();
        author.setName("Escoffier");
        author = authorRepository.save(author);

        Recipe recipe = new Recipe();
        recipe.setTitle("Peach Melba");
        recipe.setDescription("Classic French dessert");
        recipe.setInstructions("Poach peaches, add ice cream, top with raspberry sauce.");
        recipe.setAuthor(author);

        Recipe saved = recipeRepository.save(recipe);

        assertThat(saved.getId()).isNotNull();
        assertThat(saved.getTitle()).isEqualTo("Peach Melba");
        assertThat(saved.getAuthor().getName()).isEqualTo("Escoffier");
    }
}
```

**Step 2: Run test to verify it fails**

```bash
cd recipe-api && ./mvnw test -Dtest=RecipeRepositoryTest
```
Expected: FAIL - Recipe class not found

**Step 3: Create Recipe entity**

```java
package com.example.recipeapi.entity;

import jakarta.persistence.*;

@Entity
public class Recipe {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;

    @Column(length = 1000)
    private String description;

    @Column(columnDefinition = "TEXT")
    private String instructions;

    @ManyToOne
    @JoinColumn(name = "author_id")
    private Author author;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public String getInstructions() {
        return instructions;
    }

    public void setInstructions(String instructions) {
        this.instructions = instructions;
    }

    public Author getAuthor() {
        return author;
    }

    public void setAuthor(Author author) {
        this.author = author;
    }
}
```

**Step 4: Create RecipeRepository**

```java
package com.example.recipeapi.repository;

import com.example.recipeapi.entity.Recipe;
import org.springframework.data.jpa.repository.JpaRepository;

public interface RecipeRepository extends JpaRepository<Recipe, Long> {
}
```

**Step 5: Run test to verify it passes**

```bash
cd recipe-api && ./mvnw test -Dtest=RecipeRepositoryTest
```
Expected: PASS

**Step 6: Commit**

```bash
git add recipe-api/src/
git commit -m "feat: add Recipe entity with Author relationship"
```

---

## Task 4: Ingredient Entity and Repository

**Files:**
- Create: `recipe-api/src/main/java/com/example/recipeapi/entity/Ingredient.java`
- Create: `recipe-api/src/main/java/com/example/recipeapi/repository/IngredientRepository.java`
- Create: `recipe-api/src/test/java/com/example/recipeapi/repository/IngredientRepositoryTest.java`

**Step 1: Write failing test for Ingredient entity**

Note: This test intentionally allows negative quantities (the seeded validation bug).

```java
package com.example.recipeapi.repository;

import com.example.recipeapi.entity.Author;
import com.example.recipeapi.entity.Ingredient;
import com.example.recipeapi.entity.Recipe;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest
class IngredientRepositoryTest {

    @Autowired
    private IngredientRepository ingredientRepository;

    @Autowired
    private RecipeRepository recipeRepository;

    @Autowired
    private AuthorRepository authorRepository;

    @Test
    void shouldSaveIngredientWithRecipe() {
        Author author = new Author();
        author.setName("Test Author");
        author = authorRepository.save(author);

        Recipe recipe = new Recipe();
        recipe.setTitle("Test Recipe");
        recipe.setAuthor(author);
        recipe = recipeRepository.save(recipe);

        Ingredient ingredient = new Ingredient();
        ingredient.setName("Sugar");
        ingredient.setQuantity(2.0f);
        ingredient.setUnit("cups");
        ingredient.setRecipe(recipe);

        Ingredient saved = ingredientRepository.save(ingredient);

        assertThat(saved.getId()).isNotNull();
        assertThat(saved.getName()).isEqualTo("Sugar");
        assertThat(saved.getQuantity()).isEqualTo(2.0f);
    }

    @Test
    void shouldAllowNegativeQuantity() {
        // INTENTIONAL BUG: No validation prevents negative quantities
        Author author = new Author();
        author.setName("Test Author");
        author = authorRepository.save(author);

        Recipe recipe = new Recipe();
        recipe.setTitle("Test Recipe");
        recipe.setAuthor(author);
        recipe = recipeRepository.save(recipe);

        Ingredient ingredient = new Ingredient();
        ingredient.setName("Sugar");
        ingredient.setQuantity(-5.0f);  // Negative! This should fail but doesn't.
        ingredient.setUnit("cups");
        ingredient.setRecipe(recipe);

        Ingredient saved = ingredientRepository.save(ingredient);

        // Bug: This passes when it shouldn't
        assertThat(saved.getQuantity()).isEqualTo(-5.0f);
    }
}
```

**Step 2: Run test to verify it fails**

```bash
cd recipe-api && ./mvnw test -Dtest=IngredientRepositoryTest
```
Expected: FAIL - Ingredient class not found

**Step 3: Create Ingredient entity (without validation - intentional bug)**

```java
package com.example.recipeapi.entity;

import jakarta.persistence.*;

@Entity
public class Ingredient {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    // INTENTIONAL BUG: No @Min or @Positive validation
    private Float quantity;

    private String unit;

    @ManyToOne
    @JoinColumn(name = "recipe_id")
    private Recipe recipe;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public Float getQuantity() {
        return quantity;
    }

    public void setQuantity(Float quantity) {
        this.quantity = quantity;
    }

    public String getUnit() {
        return unit;
    }

    public void setUnit(String unit) {
        this.unit = unit;
    }

    public Recipe getRecipe() {
        return recipe;
    }

    public void setRecipe(Recipe recipe) {
        this.recipe = recipe;
    }
}
```

**Step 4: Create IngredientRepository**

```java
package com.example.recipeapi.repository;

import com.example.recipeapi.entity.Ingredient;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface IngredientRepository extends JpaRepository<Ingredient, Long> {
    List<Ingredient> findByRecipeId(Long recipeId);
}
```

**Step 5: Run test to verify it passes**

```bash
cd recipe-api && ./mvnw test -Dtest=IngredientRepositoryTest
```
Expected: PASS (including the negative quantity test - this is the bug)

**Step 6: Commit**

```bash
git add recipe-api/src/
git commit -m "feat: add Ingredient entity (missing quantity validation)"
```

---

## Task 5: Author REST Controller

**Files:**
- Create: `recipe-api/src/main/java/com/example/recipeapi/controller/AuthorController.java`
- Create: `recipe-api/src/test/java/com/example/recipeapi/controller/AuthorControllerTest.java`

**Step 1: Write failing test for Author endpoints**

```java
package com.example.recipeapi.controller;

import com.example.recipeapi.entity.Author;
import com.example.recipeapi.repository.AuthorRepository;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
class AuthorControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private AuthorRepository authorRepository;

    @Autowired
    private ObjectMapper objectMapper;

    @BeforeEach
    void setUp() {
        authorRepository.deleteAll();
    }

    @Test
    void shouldCreateAuthor() throws Exception {
        Author author = new Author();
        author.setName("Eliza Acton");

        mockMvc.perform(post("/authors")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(author)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").exists())
                .andExpect(jsonPath("$.name").value("Eliza Acton"));
    }

    @Test
    void shouldGetAllAuthors() throws Exception {
        Author author = new Author();
        author.setName("Escoffier");
        authorRepository.save(author);

        mockMvc.perform(get("/authors"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].name").value("Escoffier"));
    }

    @Test
    void shouldGetAuthorById() throws Exception {
        Author author = new Author();
        author.setName("Escoffier");
        author = authorRepository.save(author);

        mockMvc.perform(get("/authors/" + author.getId()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value("Escoffier"));
    }

    @Test
    void shouldUpdateAuthor() throws Exception {
        Author author = new Author();
        author.setName("Old Name");
        author = authorRepository.save(author);

        author.setName("New Name");

        mockMvc.perform(put("/authors/" + author.getId())
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(author)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value("New Name"));
    }

    @Test
    void shouldDeleteAuthor() throws Exception {
        Author author = new Author();
        author.setName("To Delete");
        author = authorRepository.save(author);

        mockMvc.perform(delete("/authors/" + author.getId()))
                .andExpect(status().isNoContent());
    }
}
```

**Step 2: Run test to verify it fails**

```bash
cd recipe-api && ./mvnw test -Dtest=AuthorControllerTest
```
Expected: FAIL - 404 errors (no controller)

**Step 3: Create AuthorController**

```java
package com.example.recipeapi.controller;

import com.example.recipeapi.entity.Author;
import com.example.recipeapi.repository.AuthorRepository;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/authors")
public class AuthorController {

    private final AuthorRepository authorRepository;

    public AuthorController(AuthorRepository authorRepository) {
        this.authorRepository = authorRepository;
    }

    @GetMapping
    public List<Author> getAllAuthors() {
        return authorRepository.findAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Author> getAuthorById(@PathVariable Long id) {
        return authorRepository.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping
    public ResponseEntity<Author> createAuthor(@RequestBody Author author) {
        Author saved = authorRepository.save(author);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }

    @PutMapping("/{id}")
    public ResponseEntity<Author> updateAuthor(@PathVariable Long id, @RequestBody Author author) {
        return authorRepository.findById(id)
                .map(existing -> {
                    existing.setName(author.getName());
                    return ResponseEntity.ok(authorRepository.save(existing));
                })
                .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteAuthor(@PathVariable Long id) {
        // INTENTIONAL BUG: Does not check for or delete associated recipes
        // This will leave orphaned recipes when an author is deleted
        if (authorRepository.existsById(id)) {
            authorRepository.deleteById(id);
            return ResponseEntity.noContent().build();
        }
        return ResponseEntity.notFound().build();
    }
}
```

**Step 4: Run test to verify it passes**

```bash
cd recipe-api && ./mvnw test -Dtest=AuthorControllerTest
```
Expected: PASS

**Step 5: Commit**

```bash
git add recipe-api/src/
git commit -m "feat: add Author REST controller (missing cascade delete)"
```

---

## Task 6: Recipe REST Controller

**Files:**
- Create: `recipe-api/src/main/java/com/example/recipeapi/controller/RecipeController.java`
- Create: `recipe-api/src/test/java/com/example/recipeapi/controller/RecipeControllerTest.java`

**Step 1: Write failing test for Recipe endpoints**

```java
package com.example.recipeapi.controller;

import com.example.recipeapi.entity.Author;
import com.example.recipeapi.entity.Recipe;
import com.example.recipeapi.repository.AuthorRepository;
import com.example.recipeapi.repository.RecipeRepository;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
class RecipeControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private RecipeRepository recipeRepository;

    @Autowired
    private AuthorRepository authorRepository;

    @Autowired
    private ObjectMapper objectMapper;

    private Author testAuthor;

    @BeforeEach
    void setUp() {
        recipeRepository.deleteAll();
        authorRepository.deleteAll();

        testAuthor = new Author();
        testAuthor.setName("Test Author");
        testAuthor = authorRepository.save(testAuthor);
    }

    @Test
    void shouldCreateRecipe() throws Exception {
        Recipe recipe = new Recipe();
        recipe.setTitle("Chocolate Cake");
        recipe.setDescription("Rich chocolate cake");
        recipe.setInstructions("Mix and bake.");
        recipe.setAuthor(testAuthor);

        mockMvc.perform(post("/recipes")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(recipe)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.title").value("Chocolate Cake"));
    }

    @Test
    void shouldGetAllRecipes() throws Exception {
        Recipe recipe = new Recipe();
        recipe.setTitle("Apple Pie");
        recipe.setAuthor(testAuthor);
        recipeRepository.save(recipe);

        mockMvc.perform(get("/recipes"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].title").value("Apple Pie"));
    }

    @Test
    void shouldGetRecipeById() throws Exception {
        Recipe recipe = new Recipe();
        recipe.setTitle("Pavlova");
        recipe.setAuthor(testAuthor);
        recipe = recipeRepository.save(recipe);

        mockMvc.perform(get("/recipes/" + recipe.getId()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("Pavlova"));
    }

    @Test
    void shouldUpdateRecipe() throws Exception {
        Recipe recipe = new Recipe();
        recipe.setTitle("Old Title");
        recipe.setAuthor(testAuthor);
        recipe = recipeRepository.save(recipe);

        recipe.setTitle("New Title");

        mockMvc.perform(put("/recipes/" + recipe.getId())
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(recipe)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("New Title"));
    }

    @Test
    void shouldDeleteRecipe() throws Exception {
        Recipe recipe = new Recipe();
        recipe.setTitle("To Delete");
        recipe.setAuthor(testAuthor);
        recipe = recipeRepository.save(recipe);

        mockMvc.perform(delete("/recipes/" + recipe.getId()))
                .andExpect(status().isNoContent());
    }
}
```

**Step 2: Run test to verify it fails**

```bash
cd recipe-api && ./mvnw test -Dtest=RecipeControllerTest
```
Expected: FAIL - 404 errors

**Step 3: Create RecipeController**

```java
package com.example.recipeapi.controller;

import com.example.recipeapi.entity.Recipe;
import com.example.recipeapi.repository.RecipeRepository;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/recipes")
public class RecipeController {

    private final RecipeRepository recipeRepository;

    public RecipeController(RecipeRepository recipeRepository) {
        this.recipeRepository = recipeRepository;
    }

    @GetMapping
    public List<Recipe> getAllRecipes() {
        return recipeRepository.findAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Recipe> getRecipeById(@PathVariable Long id) {
        return recipeRepository.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping
    public ResponseEntity<Recipe> createRecipe(@RequestBody Recipe recipe) {
        Recipe saved = recipeRepository.save(recipe);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }

    @PutMapping("/{id}")
    public ResponseEntity<Recipe> updateRecipe(@PathVariable Long id, @RequestBody Recipe recipe) {
        return recipeRepository.findById(id)
                .map(existing -> {
                    existing.setTitle(recipe.getTitle());
                    existing.setDescription(recipe.getDescription());
                    existing.setInstructions(recipe.getInstructions());
                    existing.setAuthor(recipe.getAuthor());
                    return ResponseEntity.ok(recipeRepository.save(existing));
                })
                .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteRecipe(@PathVariable Long id) {
        if (recipeRepository.existsById(id)) {
            recipeRepository.deleteById(id);
            return ResponseEntity.noContent().build();
        }
        return ResponseEntity.notFound().build();
    }
}
```

**Step 4: Run test to verify it passes**

```bash
cd recipe-api && ./mvnw test -Dtest=RecipeControllerTest
```
Expected: PASS

**Step 5: Commit**

```bash
git add recipe-api/src/
git commit -m "feat: add Recipe REST controller"
```

---

## Task 7: Ingredient REST Controller

**Files:**
- Create: `recipe-api/src/main/java/com/example/recipeapi/controller/IngredientController.java`
- Create: `recipe-api/src/test/java/com/example/recipeapi/controller/IngredientControllerTest.java`

**Step 1: Write failing test for Ingredient endpoints**

```java
package com.example.recipeapi.controller;

import com.example.recipeapi.entity.Author;
import com.example.recipeapi.entity.Ingredient;
import com.example.recipeapi.entity.Recipe;
import com.example.recipeapi.repository.AuthorRepository;
import com.example.recipeapi.repository.IngredientRepository;
import com.example.recipeapi.repository.RecipeRepository;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
class IngredientControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private IngredientRepository ingredientRepository;

    @Autowired
    private RecipeRepository recipeRepository;

    @Autowired
    private AuthorRepository authorRepository;

    @Autowired
    private ObjectMapper objectMapper;

    private Recipe testRecipe;

    @BeforeEach
    void setUp() {
        ingredientRepository.deleteAll();
        recipeRepository.deleteAll();
        authorRepository.deleteAll();

        Author author = new Author();
        author.setName("Test Author");
        author = authorRepository.save(author);

        testRecipe = new Recipe();
        testRecipe.setTitle("Test Recipe");
        testRecipe.setAuthor(author);
        testRecipe = recipeRepository.save(testRecipe);
    }

    @Test
    void shouldCreateIngredient() throws Exception {
        Ingredient ingredient = new Ingredient();
        ingredient.setName("Flour");
        ingredient.setQuantity(2.0f);
        ingredient.setUnit("cups");

        mockMvc.perform(post("/recipes/" + testRecipe.getId() + "/ingredients")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(ingredient)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.name").value("Flour"));
    }

    @Test
    void shouldGetIngredientsForRecipe() throws Exception {
        Ingredient ingredient = new Ingredient();
        ingredient.setName("Sugar");
        ingredient.setQuantity(1.0f);
        ingredient.setUnit("cup");
        ingredient.setRecipe(testRecipe);
        ingredientRepository.save(ingredient);

        mockMvc.perform(get("/recipes/" + testRecipe.getId() + "/ingredients"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].name").value("Sugar"));
    }

    @Test
    void shouldUpdateIngredient() throws Exception {
        Ingredient ingredient = new Ingredient();
        ingredient.setName("Butter");
        ingredient.setQuantity(1.0f);
        ingredient.setUnit("stick");
        ingredient.setRecipe(testRecipe);
        ingredient = ingredientRepository.save(ingredient);

        ingredient.setQuantity(2.0f);

        mockMvc.perform(put("/recipes/" + testRecipe.getId() + "/ingredients/" + ingredient.getId())
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(ingredient)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.quantity").value(2.0));
    }

    @Test
    void shouldDeleteIngredient() throws Exception {
        Ingredient ingredient = new Ingredient();
        ingredient.setName("Salt");
        ingredient.setQuantity(1.0f);
        ingredient.setUnit("tsp");
        ingredient.setRecipe(testRecipe);
        ingredient = ingredientRepository.save(ingredient);

        mockMvc.perform(delete("/recipes/" + testRecipe.getId() + "/ingredients/" + ingredient.getId()))
                .andExpect(status().isNoContent());
    }

    @Test
    void shouldAllowNegativeQuantityOnCreate() throws Exception {
        // INTENTIONAL BUG: Negative quantities are accepted
        Ingredient ingredient = new Ingredient();
        ingredient.setName("Sugar");
        ingredient.setQuantity(-5.0f);  // Negative!
        ingredient.setUnit("cups");

        mockMvc.perform(post("/recipes/" + testRecipe.getId() + "/ingredients")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(ingredient)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.quantity").value(-5.0));
    }
}
```

**Step 2: Run test to verify it fails**

```bash
cd recipe-api && ./mvnw test -Dtest=IngredientControllerTest
```
Expected: FAIL - 404 errors

**Step 3: Create IngredientController**

```java
package com.example.recipeapi.controller;

import com.example.recipeapi.entity.Ingredient;
import com.example.recipeapi.repository.IngredientRepository;
import com.example.recipeapi.repository.RecipeRepository;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/recipes/{recipeId}/ingredients")
public class IngredientController {

    private final IngredientRepository ingredientRepository;
    private final RecipeRepository recipeRepository;

    public IngredientController(IngredientRepository ingredientRepository,
                                RecipeRepository recipeRepository) {
        this.ingredientRepository = ingredientRepository;
        this.recipeRepository = recipeRepository;
    }

    @GetMapping
    public ResponseEntity<List<Ingredient>> getIngredients(@PathVariable Long recipeId) {
        if (!recipeRepository.existsById(recipeId)) {
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.ok(ingredientRepository.findByRecipeId(recipeId));
    }

    @PostMapping
    public ResponseEntity<Ingredient> createIngredient(@PathVariable Long recipeId,
                                                        @RequestBody Ingredient ingredient) {
        return recipeRepository.findById(recipeId)
                .map(recipe -> {
                    ingredient.setRecipe(recipe);
                    // INTENTIONAL BUG: No validation on quantity
                    Ingredient saved = ingredientRepository.save(ingredient);
                    return ResponseEntity.status(HttpStatus.CREATED).body(saved);
                })
                .orElse(ResponseEntity.notFound().build());
    }

    @PutMapping("/{ingredientId}")
    public ResponseEntity<Ingredient> updateIngredient(@PathVariable Long recipeId,
                                                        @PathVariable Long ingredientId,
                                                        @RequestBody Ingredient ingredient) {
        if (!recipeRepository.existsById(recipeId)) {
            return ResponseEntity.notFound().build();
        }
        return ingredientRepository.findById(ingredientId)
                .map(existing -> {
                    existing.setName(ingredient.getName());
                    existing.setQuantity(ingredient.getQuantity());
                    existing.setUnit(ingredient.getUnit());
                    return ResponseEntity.ok(ingredientRepository.save(existing));
                })
                .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{ingredientId}")
    public ResponseEntity<Void> deleteIngredient(@PathVariable Long recipeId,
                                                  @PathVariable Long ingredientId) {
        if (!recipeRepository.existsById(recipeId)) {
            return ResponseEntity.notFound().build();
        }
        if (ingredientRepository.existsById(ingredientId)) {
            ingredientRepository.deleteById(ingredientId);
            return ResponseEntity.noContent().build();
        }
        return ResponseEntity.notFound().build();
    }
}
```

**Step 4: Run test to verify it passes**

```bash
cd recipe-api && ./mvnw test -Dtest=IngredientControllerTest
```
Expected: PASS

**Step 5: Commit**

```bash
git add recipe-api/src/
git commit -m "feat: add Ingredient REST controller (no quantity validation)"
```

---

## Task 8: Sample Data Loader

**Files:**
- Create: `recipe-api/src/main/resources/data/recipes.json`
- Create: `recipe-api/src/main/java/com/example/recipeapi/DataLoader.java`
- Create: `recipe-api/src/main/java/com/example/recipeapi/dto/RecipeData.java`

**Step 1: Create JSON data file**

Create `recipe-api/src/main/resources/data/recipes.json`:

```json
{
  "authors": [
    { "name": "Eliza Acton" },
    { "name": "Auguste Escoffier" },
    { "name": "Modern Chef" }
  ],
  "recipes": [
    {
      "title": "Pavlova",
      "description": "Light meringue dessert topped with cream and fruit",
      "instructions": "Beat egg whites until stiff peaks form. Gradually add sugar. Shape into nest and bake at low temperature until crisp outside and marshmallow inside. Top with whipped cream and fresh berries.",
      "author": "Modern Chef",
      "ingredients": [
        { "quantity": 4, "unit": "large", "name": "egg whites" },
        { "quantity": 1, "unit": "cup", "name": "caster sugar" },
        { "quantity": 1, "unit": "tsp", "name": "vanilla extract" },
        { "quantity": 1, "unit": "cup", "name": "heavy cream" },
        { "quantity": 2, "unit": "cups", "name": "mixed berries" }
      ]
    },
    {
      "title": "Apple Pie",
      "description": "Classic American apple pie with flaky crust",
      "instructions": "Prepare pie crust. Slice apples and toss with sugar, cinnamon, and flour. Fill crust, dot with butter, cover with top crust. Bake at 375F for 50 minutes until golden.",
      "author": "Modern Chef",
      "ingredients": [
        { "quantity": 6, "unit": "large", "name": "Granny Smith apples" },
        { "quantity": 0.75, "unit": "cup", "name": "sugar" },
        { "quantity": 2, "unit": "tsp", "name": "cinnamon" },
        { "quantity": 2, "unit": "tbsp", "name": "flour" },
        { "quantity": 2, "unit": "tbsp", "name": "butter" },
        { "quantity": 2, "unit": "", "name": "pie crusts" }
      ]
    },
    {
      "title": "Chocolate Cake",
      "description": "Rich, moist chocolate layer cake",
      "instructions": "Mix dry ingredients. Combine wet ingredients. Add wet to dry, mix until smooth. Pour into prepared pans and bake at 350F for 30-35 minutes. Cool and frost with chocolate buttercream.",
      "author": "Modern Chef",
      "ingredients": [
        { "quantity": 2, "unit": "cups", "name": "all-purpose flour" },
        { "quantity": 2, "unit": "cups", "name": "sugar" },
        { "quantity": 0.75, "unit": "cup", "name": "cocoa powder" },
        { "quantity": 2, "unit": "tsp", "name": "baking soda" },
        { "quantity": 1, "unit": "cup", "name": "buttermilk" },
        { "quantity": 1, "unit": "cup", "name": "hot coffee" },
        { "quantity": 0.5, "unit": "cup", "name": "vegetable oil" },
        { "quantity": 2, "unit": "large", "name": "eggs" }
      ]
    },
    {
      "title": "Lemon Tart",
      "description": "Tangy lemon curd in sweet pastry shell",
      "instructions": "Prepare and blind bake tart shell. Whisk eggs, sugar, lemon juice and zest. Cook over double boiler until thickened. Pour into shell and chill until set.",
      "author": "Modern Chef",
      "ingredients": [
        { "quantity": 1, "unit": "", "name": "tart shell" },
        { "quantity": 4, "unit": "large", "name": "eggs" },
        { "quantity": 1, "unit": "cup", "name": "sugar" },
        { "quantity": 0.5, "unit": "cup", "name": "lemon juice" },
        { "quantity": 2, "unit": "tbsp", "name": "lemon zest" },
        { "quantity": 0.5, "unit": "cup", "name": "butter" }
      ]
    },
    {
      "title": "Cheesecake",
      "description": "New York style creamy cheesecake",
      "instructions": "Make graham cracker crust and press into pan. Beat cream cheese until smooth, add sugar, eggs, and vanilla. Pour over crust. Bake in water bath at 325F for 1 hour. Cool slowly in oven.",
      "author": "Modern Chef",
      "ingredients": [
        { "quantity": 2, "unit": "lbs", "name": "cream cheese" },
        { "quantity": 1, "unit": "cup", "name": "sugar" },
        { "quantity": 5, "unit": "large", "name": "eggs" },
        { "quantity": 2, "unit": "tsp", "name": "vanilla extract" },
        { "quantity": 2, "unit": "cups", "name": "graham cracker crumbs" },
        { "quantity": 0.5, "unit": "cup", "name": "melted butter" }
      ]
    },
    {
      "title": "Suet Pudding",
      "description": "Traditional English steamed suet pudding",
      "instructions": "Mix flour with suet, add sugar and spices. Stir in milk to form soft dough. Place in greased pudding basin, cover with cloth. Steam for 3 hours. Serve with custard.",
      "author": "Eliza Acton",
      "ingredients": [
        { "quantity": 8, "unit": "oz", "name": "self-raising flour" },
        { "quantity": 4, "unit": "oz", "name": "shredded suet" },
        { "quantity": 2, "unit": "oz", "name": "caster sugar" },
        { "quantity": 0.5, "unit": "tsp", "name": "mixed spice" },
        { "quantity": 0.5, "unit": "pint", "name": "milk" }
      ]
    },
    {
      "title": "Plum Pudding",
      "description": "Rich Christmas pudding with dried fruits",
      "instructions": "Mix all dry ingredients. Add eggs and stout to bind. Pack into greased basins, cover tightly. Steam for 6 hours. Store for at least a month before serving. Re-steam to serve.",
      "author": "Eliza Acton",
      "ingredients": [
        { "quantity": 1, "unit": "lb", "name": "mixed dried fruit" },
        { "quantity": 4, "unit": "oz", "name": "breadcrumbs" },
        { "quantity": 4, "unit": "oz", "name": "suet" },
        { "quantity": 4, "unit": "oz", "name": "brown sugar" },
        { "quantity": 2, "unit": "oz", "name": "flour" },
        { "quantity": 2, "unit": "large", "name": "eggs" },
        { "quantity": 0.25, "unit": "pint", "name": "stout" },
        { "quantity": 1, "unit": "tsp", "name": "mixed spice" }
      ]
    },
    {
      "title": "Baked Apple Pudding",
      "description": "Simple baked apple dessert",
      "instructions": "Peel and slice apples into dish. Sprinkle with sugar and spice. Make sponge batter, pour over apples. Bake at 350F for 45 minutes until golden and set.",
      "author": "Eliza Acton",
      "ingredients": [
        { "quantity": 1.5, "unit": "lbs", "name": "cooking apples" },
        { "quantity": 4, "unit": "oz", "name": "sugar" },
        { "quantity": 4, "unit": "oz", "name": "butter" },
        { "quantity": 4, "unit": "oz", "name": "self-raising flour" },
        { "quantity": 2, "unit": "large", "name": "eggs" },
        { "quantity": 1, "unit": "tsp", "name": "cinnamon" }
      ]
    },
    {
      "title": "Raisin Pudding",
      "description": "Steamed pudding studded with raisins",
      "instructions": "Cream butter and sugar. Add eggs and flour alternately. Fold in raisins. Pour into greased basin, steam for 2 hours. Serve with warm custard.",
      "author": "Eliza Acton",
      "ingredients": [
        { "quantity": 6, "unit": "oz", "name": "butter" },
        { "quantity": 6, "unit": "oz", "name": "caster sugar" },
        { "quantity": 3, "unit": "large", "name": "eggs" },
        { "quantity": 8, "unit": "oz", "name": "self-raising flour" },
        { "quantity": 6, "unit": "oz", "name": "raisins" },
        { "quantity": 2, "unit": "tbsp", "name": "milk" }
      ]
    },
    {
      "title": "Bread Pudding",
      "description": "Economical pudding using stale bread",
      "instructions": "Soak bread in milk until soft. Mash and add sugar, eggs, spices, and dried fruit. Pour into greased dish. Bake at 350F for 1 hour until set and golden.",
      "author": "Eliza Acton",
      "ingredients": [
        { "quantity": 8, "unit": "oz", "name": "stale bread" },
        { "quantity": 1, "unit": "pint", "name": "milk" },
        { "quantity": 4, "unit": "oz", "name": "brown sugar" },
        { "quantity": 2, "unit": "large", "name": "eggs" },
        { "quantity": 4, "unit": "oz", "name": "mixed dried fruit" },
        { "quantity": 1, "unit": "tsp", "name": "mixed spice" },
        { "quantity": 2, "unit": "oz", "name": "melted butter" }
      ]
    },
    {
      "title": "Crepes Suzette",
      "description": "Thin pancakes in orange butter sauce, flambeed",
      "instructions": "Make thin crepes. Prepare sauce with butter, sugar, orange juice and zest. Fold crepes in sauce. Add Grand Marnier and flambe at table. Serve immediately.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 1, "unit": "cup", "name": "flour" },
        { "quantity": 2, "unit": "large", "name": "eggs" },
        { "quantity": 1.5, "unit": "cups", "name": "milk" },
        { "quantity": 4, "unit": "oz", "name": "butter" },
        { "quantity": 0.5, "unit": "cup", "name": "sugar" },
        { "quantity": 0.5, "unit": "cup", "name": "orange juice" },
        { "quantity": 2, "unit": "tbsp", "name": "orange zest" },
        { "quantity": 0.25, "unit": "cup", "name": "Grand Marnier" }
      ]
    },
    {
      "title": "Peche Melba",
      "description": "Poached peaches with vanilla ice cream and raspberry sauce",
      "instructions": "Poach peach halves in vanilla syrup until tender. Place on vanilla ice cream. Top with fresh raspberry puree. Garnish with sliced almonds.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 4, "unit": "", "name": "ripe peaches" },
        { "quantity": 2, "unit": "cups", "name": "sugar" },
        { "quantity": 4, "unit": "cups", "name": "water" },
        { "quantity": 1, "unit": "", "name": "vanilla bean" },
        { "quantity": 1, "unit": "pint", "name": "vanilla ice cream" },
        { "quantity": 2, "unit": "cups", "name": "raspberries" },
        { "quantity": 2, "unit": "tbsp", "name": "sliced almonds" }
      ]
    },
    {
      "title": "Creme Brulee",
      "description": "Rich custard with caramelized sugar top",
      "instructions": "Heat cream with vanilla. Whisk yolks and sugar. Temper eggs with hot cream. Strain into ramekins. Bake in water bath at 300F for 45 minutes. Chill. Torch sugar before serving.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 2, "unit": "cups", "name": "heavy cream" },
        { "quantity": 1, "unit": "", "name": "vanilla bean" },
        { "quantity": 5, "unit": "large", "name": "egg yolks" },
        { "quantity": 0.5, "unit": "cup", "name": "sugar" },
        { "quantity": 0.25, "unit": "cup", "name": "sugar for topping" }
      ]
    },
    {
      "title": "Souffle",
      "description": "Light chocolate souffle",
      "instructions": "Make thick chocolate pastry cream base. Whip egg whites to stiff peaks. Fold whites into base gently. Pour into prepared ramekins. Bake at 375F for 12-14 minutes. Serve immediately.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 4, "unit": "oz", "name": "dark chocolate" },
        { "quantity": 3, "unit": "tbsp", "name": "butter" },
        { "quantity": 3, "unit": "tbsp", "name": "flour" },
        { "quantity": 1, "unit": "cup", "name": "milk" },
        { "quantity": 4, "unit": "large", "name": "eggs separated" },
        { "quantity": 0.5, "unit": "cup", "name": "sugar" }
      ]
    },
    {
      "title": "Baba au Rhum",
      "description": "Yeast cake soaked in rum syrup",
      "instructions": "Make rich yeast dough with eggs and butter. Bake in ring molds. Soak warm cakes in rum syrup. Brush with apricot glaze. Fill center with whipped cream.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 2, "unit": "cups", "name": "flour" },
        { "quantity": 0.25, "unit": "oz", "name": "active dry yeast" },
        { "quantity": 3, "unit": "large", "name": "eggs" },
        { "quantity": 4, "unit": "oz", "name": "butter" },
        { "quantity": 2, "unit": "cups", "name": "sugar" },
        { "quantity": 2, "unit": "cups", "name": "water" },
        { "quantity": 0.5, "unit": "cup", "name": "dark rum" }
      ]
    },
    {
      "title": "Beef Bourguignon",
      "description": "Classic French beef stew braised in red wine",
      "instructions": "Brown beef cubes. Saute vegetables. Deglaze with wine. Combine all in Dutch oven with stock and herbs. Braise at 325F for 3 hours until tender.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 3, "unit": "lbs", "name": "beef chuck" },
        { "quantity": 1, "unit": "bottle", "name": "Burgundy wine" },
        { "quantity": 4, "unit": "oz", "name": "bacon lardons" },
        { "quantity": 1, "unit": "lb", "name": "pearl onions" },
        { "quantity": 1, "unit": "lb", "name": "mushrooms" },
        { "quantity": 4, "unit": "cloves", "name": "garlic" },
        { "quantity": 2, "unit": "cups", "name": "beef stock" },
        { "quantity": 1, "unit": "", "name": "bouquet garni" }
      ]
    },
    {
      "title": "Consomme",
      "description": "Crystal clear clarified beef broth",
      "instructions": "Combine ground meat, mirepoix, egg whites, and tomatoes. Add to cold stock. Heat slowly, stirring. Once raft forms, simmer 1.5 hours. Strain through cheesecloth.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 2, "unit": "quarts", "name": "beef stock" },
        { "quantity": 1, "unit": "lb", "name": "ground beef" },
        { "quantity": 2, "unit": "large", "name": "egg whites" },
        { "quantity": 1, "unit": "cup", "name": "diced tomatoes" },
        { "quantity": 1, "unit": "cup", "name": "mirepoix" },
        { "quantity": 1, "unit": "", "name": "bouquet garni" }
      ]
    },
    {
      "title": "Blanquette de Veau",
      "description": "Veal stew in white sauce",
      "instructions": "Poach veal in white stock with aromatics. Remove meat. Reduce stock, add roux to thicken. Finish with cream and egg yolk liaison. Return meat to sauce.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 2, "unit": "lbs", "name": "veal shoulder" },
        { "quantity": 1, "unit": "quart", "name": "white stock" },
        { "quantity": 1, "unit": "lb", "name": "button mushrooms" },
        { "quantity": 12, "unit": "", "name": "pearl onions" },
        { "quantity": 3, "unit": "tbsp", "name": "butter" },
        { "quantity": 3, "unit": "tbsp", "name": "flour" },
        { "quantity": 1, "unit": "cup", "name": "heavy cream" },
        { "quantity": 2, "unit": "large", "name": "egg yolks" }
      ]
    },
    {
      "title": "Roast Chicken",
      "description": "Perfect roast chicken with pan gravy",
      "instructions": "Truss chicken. Season inside and out. Roast at 425F for 20 minutes, reduce to 375F for 1 hour until juices run clear. Rest 15 minutes. Make gravy from pan drippings.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 1, "unit": "", "name": "whole chicken (4 lbs)" },
        { "quantity": 4, "unit": "tbsp", "name": "softened butter" },
        { "quantity": 1, "unit": "", "name": "lemon halved" },
        { "quantity": 1, "unit": "head", "name": "garlic" },
        { "quantity": 4, "unit": "sprigs", "name": "thyme" },
        { "quantity": 2, "unit": "cups", "name": "chicken stock" }
      ]
    },
    {
      "title": "Sauce Bechamel",
      "description": "Classic white sauce base",
      "instructions": "Melt butter, add flour to make roux. Cook 2 minutes without browning. Gradually whisk in warm milk. Simmer until thickened. Season with nutmeg, salt, pepper.",
      "author": "Auguste Escoffier",
      "ingredients": [
        { "quantity": 4, "unit": "tbsp", "name": "butter" },
        { "quantity": 4, "unit": "tbsp", "name": "flour" },
        { "quantity": 4, "unit": "cups", "name": "whole milk" },
        { "quantity": 0.25, "unit": "tsp", "name": "nutmeg" },
        { "quantity": 1, "unit": "", "name": "bay leaf" },
        { "quantity": 1, "unit": "small", "name": "onion studded with cloves" }
      ]
    }
  ]
}
```

**Step 2: Create DTO classes for JSON parsing**

Create `recipe-api/src/main/java/com/example/recipeapi/dto/RecipeData.java`:

```java
package com.example.recipeapi.dto;

import java.util.List;

public class RecipeData {
    private List<AuthorData> authors;
    private List<RecipeItemData> recipes;

    public List<AuthorData> getAuthors() { return authors; }
    public void setAuthors(List<AuthorData> authors) { this.authors = authors; }
    public List<RecipeItemData> getRecipes() { return recipes; }
    public void setRecipes(List<RecipeItemData> recipes) { this.recipes = recipes; }

    public static class AuthorData {
        private String name;
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
    }

    public static class RecipeItemData {
        private String title;
        private String description;
        private String instructions;
        private String author;
        private List<IngredientData> ingredients;

        public String getTitle() { return title; }
        public void setTitle(String title) { this.title = title; }
        public String getDescription() { return description; }
        public void setDescription(String description) { this.description = description; }
        public String getInstructions() { return instructions; }
        public void setInstructions(String instructions) { this.instructions = instructions; }
        public String getAuthor() { return author; }
        public void setAuthor(String author) { this.author = author; }
        public List<IngredientData> getIngredients() { return ingredients; }
        public void setIngredients(List<IngredientData> ingredients) { this.ingredients = ingredients; }
    }

    public static class IngredientData {
        private Float quantity;
        private String unit;
        private String name;

        public Float getQuantity() { return quantity; }
        public void setQuantity(Float quantity) { this.quantity = quantity; }
        public String getUnit() { return unit; }
        public void setUnit(String unit) { this.unit = unit; }
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
    }
}
```

**Step 3: Create DataLoader that reads from JSON**

```java
package com.example.recipeapi;

import com.example.recipeapi.dto.RecipeData;
import com.example.recipeapi.entity.Author;
import com.example.recipeapi.entity.Ingredient;
import com.example.recipeapi.entity.Recipe;
import com.example.recipeapi.repository.AuthorRepository;
import com.example.recipeapi.repository.IngredientRepository;
import com.example.recipeapi.repository.RecipeRepository;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.boot.CommandLineRunner;
import org.springframework.core.io.ClassPathResource;
import org.springframework.stereotype.Component;

import java.io.InputStream;
import java.util.HashMap;
import java.util.Map;

@Component
public class DataLoader implements CommandLineRunner {

    private final AuthorRepository authorRepository;
    private final RecipeRepository recipeRepository;
    private final IngredientRepository ingredientRepository;
    private final ObjectMapper objectMapper;

    public DataLoader(AuthorRepository authorRepository,
                      RecipeRepository recipeRepository,
                      IngredientRepository ingredientRepository,
                      ObjectMapper objectMapper) {
        this.authorRepository = authorRepository;
        this.recipeRepository = recipeRepository;
        this.ingredientRepository = ingredientRepository;
        this.objectMapper = objectMapper;
    }

    @Override
    public void run(String... args) throws Exception {
        InputStream inputStream = new ClassPathResource("data/recipes.json").getInputStream();
        RecipeData data = objectMapper.readValue(inputStream, RecipeData.class);

        // Create authors and build lookup map
        Map<String, Author> authorMap = new HashMap<>();
        for (RecipeData.AuthorData authorData : data.getAuthors()) {
            Author author = new Author();
            author.setName(authorData.getName());
            author = authorRepository.save(author);
            authorMap.put(authorData.getName(), author);
        }

        // Create recipes with ingredients
        for (RecipeData.RecipeItemData recipeData : data.getRecipes()) {
            Recipe recipe = new Recipe();
            recipe.setTitle(recipeData.getTitle());
            recipe.setDescription(recipeData.getDescription());
            recipe.setInstructions(recipeData.getInstructions());
            recipe.setAuthor(authorMap.get(recipeData.getAuthor()));
            recipe = recipeRepository.save(recipe);

            for (RecipeData.IngredientData ingredientData : recipeData.getIngredients()) {
                Ingredient ingredient = new Ingredient();
                ingredient.setQuantity(ingredientData.getQuantity());
                ingredient.setUnit(ingredientData.getUnit());
                ingredient.setName(ingredientData.getName());
                ingredient.setRecipe(recipe);
                ingredientRepository.save(ingredient);
            }
        }

        System.out.println("Loaded " + data.getRecipes().size() + " recipes from JSON.");
    }
}
```

**Step 4: Run application and verify data loads**

```bash
cd recipe-api && ./mvnw spring-boot:run
```

In another terminal:
```bash
curl http://localhost:8080/recipes | jq length
```
Expected: `20`

```bash
curl http://localhost:8080/authors | jq '.[].name'
```
Expected: "Eliza Acton", "Auguste Escoffier", "Modern Chef"

**Step 3: Stop the application (Ctrl+C) and commit**

```bash
git add recipe-api/src/
git commit -m "feat: add sample data loader with 20 recipes"
```

---

## Task 9: Test for Orphaned Recipes Bug

**Files:**
- Create: `recipe-api/src/test/java/com/example/recipeapi/OrphanedRecipesBugTest.java`

This test documents the intentional bug — deleting an author leaves orphaned recipes.

**Step 1: Write test that demonstrates the bug**

```java
package com.example.recipeapi;

import com.example.recipeapi.entity.Author;
import com.example.recipeapi.entity.Recipe;
import com.example.recipeapi.repository.AuthorRepository;
import com.example.recipeapi.repository.RecipeRepository;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.transaction.annotation.Transactional;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Transactional
class OrphanedRecipesBugTest {

    @Autowired
    private AuthorRepository authorRepository;

    @Autowired
    private RecipeRepository recipeRepository;

    @Test
    void deletingAuthorLeavesOrphanedRecipes() {
        // Setup: Create author with recipe
        Author author = new Author();
        author.setName("Test Author");
        author = authorRepository.save(author);

        Recipe recipe = new Recipe();
        recipe.setTitle("Test Recipe");
        recipe.setAuthor(author);
        recipe = recipeRepository.save(recipe);

        Long authorId = author.getId();
        Long recipeId = recipe.getId();

        // Act: Delete the author
        authorRepository.deleteById(authorId);

        // Assert: Author is gone
        assertThat(authorRepository.findById(authorId)).isEmpty();

        // BUG DEMONSTRATION: Recipe still exists with null author reference
        // In a properly designed system, either:
        // 1. Deletion should fail (FK constraint), or
        // 2. Recipes should be cascade-deleted, or
        // 3. Recipes should be reassigned to a default author
        Recipe orphanedRecipe = recipeRepository.findById(recipeId).orElse(null);
        assertThat(orphanedRecipe).isNotNull();
        assertThat(orphanedRecipe.getAuthor()).isNull(); // This is the bug!
    }
}
```

**Step 2: Run the test**

```bash
cd recipe-api && ./mvnw test -Dtest=OrphanedRecipesBugTest
```
Expected: PASS (the bug exists as designed)

**Step 3: Commit**

```bash
git add recipe-api/src/test/
git commit -m "test: add test documenting orphaned recipes bug"
```

---

## Task 10: Run Full Test Suite and Verify

**Step 1: Run all tests**

```bash
cd recipe-api && ./mvnw test
```
Expected: All tests pass

**Step 2: Start application and manual smoke test**

```bash
cd recipe-api && ./mvnw spring-boot:run &
sleep 10
```

```bash
# List all recipes
curl -s http://localhost:8080/recipes | jq '.[].title'

# Get specific recipe
curl -s http://localhost:8080/recipes/1 | jq

# List ingredients for a recipe
curl -s http://localhost:8080/recipes/1/ingredients | jq

# Test negative quantity bug
curl -s -X POST http://localhost:8080/recipes/1/ingredients \
  -H "Content-Type: application/json" \
  -d '{"name":"Bug Ingredient","quantity":-10,"unit":"cups"}' | jq

# Stop the server
pkill -f 'spring-boot:run'
```

**Step 3: Final commit**

```bash
git add .
git commit -m "chore: recipe-api complete with seeded bugs for demo"
```

---

## Summary

The Recipe API is complete with:

| Component | Status |
|-----------|--------|
| Author entity + CRUD | Done |
| Recipe entity + CRUD | Done |
| Ingredient entity + CRUD | Done |
| Sample data (20 recipes) | Done |
| Bug: Orphaned recipes on author delete | Seeded |
| Bug: Negative ingredient quantities allowed | Seeded |

**Seeded Issues Ready for Demo:**

1. **Orphaned Recipes** — Delete an author via `DELETE /authors/{id}`, their recipes remain with null author
2. **Negative Quantities** — POST ingredient with negative quantity succeeds when it should fail
