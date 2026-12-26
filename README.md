# UniApp

UniApp is a Java desktop application for finding universities worldwide.

## Features

- Search for universities by name or country.
- View details about each university.

## Getting started

1. Install Apache NetBeans 23 and JDK 19. The project's Ant configuration selects a Java platform named `JDK_19` and targets Java 19.
2. Clone the [UniApp repository](https://github.com/doulouvasp/UniApp).
3. In NetBeans, select **File > Open Project** and open the cloned folder. If NetBeans reports a missing Java platform, register JDK 19 under **Tools > Java Platforms** and select it in the project properties.
4. Choose **Run > Run Project**. Close the About window to open the main application window.

## Database

UniApp uses an embedded Apache Derby database. On startup, it creates the local database and any missing tables.
