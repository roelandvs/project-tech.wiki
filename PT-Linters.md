# Linters

## What is a Linter
A linter is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs. They started with those simple checks, but nowadays, they are getting more and more sophisticated. They perform Static Analysis, enforce configuration flags, check for compliance with a given style-guide or security rule, and a lot more.

## Benefits of Linters

1. Makes code look like written by a single person
If everyone uses the same settings the code will be used the same way by every developer. This will make tthe code more readable and makes the code of a project more consistent

2. Gives visibility of your codebase health
You can do this by adding a step in your CI/CD pipeline to measure the evolution of your code health status. 

3. Spreads awareness and ownership over code quality
This makes it easier for new developers to locate where part of code are.

## Different Linters
There are many different linters out there. Depending on the programming language, there are even more than one linters for each job. Different linters have aspects they focus on. 

## Here are a few examples:

### Focus on Security
- Brakeman for Ruby
- Bandit for Python
- Node Security for JavaScript

### Focus on the style guide and coding conventions
- CSSLint. SCSS Lint and Sass Lint for Cascading Style Sheet
- Gofmt for Go language
- Swiftlint for Switft
- rustfmt for Rust

### Focus on Static Analysis
- pep8 for Python
- Phan for PHP
- kibit for Clojure, ClojureScript, cljx, and other Clojure variants. <br/>
[(Guimarães, 2019)](#bronnen)

### Bronnen
Guimarães, G. (2019, 6 december). What is a linter and why your team should use it? Geraadpleegd op 4 juni 2020, van https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it




