# Java Recipe Manager

A desktop recipe management application built with Java and Swing, demonstrating object-oriented software development, event-driven programming, and local data persistence.

## Project Overview

Developed as an academic project at San Diego Miramar College, this application combines my background in Nutritional Science with practical software engineering.

The application allows users to organize, view, add, remove, save, and load recipes through a graphical desktop interface.

## Features

- Interactive graphical user interface built with Java Swing
- Recipe and ingredient management
- Main course and dessert recipe categories
- Display of ingredients, cooking times, and preparation instructions
- Addition and removal of recipe entries
- Case-insensitive recipe lookup
- Local data persistence using text files
- Saving and loading recipe collections
- Basic input validation and exception handling
- Preloaded example recipes

## Technologies

- Java 21
- Java Swing
- Java AWT
- Java Collections Framework
- File I/O
- Eclipse IDE
- Git and GitHub

## Object-Oriented Programming Concepts

The application demonstrates:

- Encapsulation through private attributes and accessor methods
- Inheritance through specialized recipe subclasses
- Abstraction through an abstract Recipe superclass
- Polymorphism through shared Recipe references
- Composition through relationships between application objects
- Event-driven programming through graphical interface listeners

## Project Architecture

| File | Responsibility |
| --- | --- |
| Recipe.java | Abstract superclass representing recipe data |
| Ingredient.java | Ingredient names and quantities |
| DessertRecipe.java | Specialized dessert recipe class |
| MainCourseRecipe.java | Specialized main course recipe class |
| RecipeBook.java | Collection management and recipe lookup |
| RecipeManager.java | Application logic and recipe management |
| RecipeGUI.java | Swing graphical user interface and file operations |
| RecipeApp.java | Application entry point and example data |

## Getting Started

### Requirements

- Java Development Kit (JDK) 21
- A graphical desktop environment

No external libraries are required.

### Compile and Run

Clone the repository:

```bash
git clone https://github.com/mochapolina7/java-recipe-manager.git
cd java-recipe-manager
```

Compile the source files:

```bash
javac *.java
```

Launch the application:

```bash
java RecipeApp
```

## Data Persistence

Recipes can be saved locally to a `recipes.txt` file and loaded again through the graphical interface.

The application uses Java PrintWriter and Scanner for file-based storage and retrieval.

## Current Limitations

- Newly added recipes use placeholder ingredients, instructions, and cooking times.
- Storage is file-based rather than database-driven.
- The current interface does not support full recipe editing.

## Future Improvements

- Complete recipe creation and editing forms
- Search and filtering within the graphical interface
- Improved input validation
- Database integration
- Automated unit testing
- Enhanced user interface design

## Academic Context

This project was developed as part of my Java programming coursework at San Diego Miramar College.

It represents an early milestone in my software engineering journey and demonstrates the practical application of computer science to a nutrition-related use case.

## Reference

Morelli, R., & Walde, R. (2016).
Java, Java, Java: Object-Oriented Problem Solving.

## Author

**Polina Mochalova**

Applied Computer Science Student | Purdue Global

Professional interests: Healthcare Technology, FemTech, Data Science, Artificial Intelligence, and Software Engineering.
