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

## Popular JS linters

1. JSLint <br/>
JSLint is a JavaScript syntax checker and validator. JSLint scans JavaScript source code to find a problem; it returns a message describing the problem and an approximate location (line number) within the source. It reports a syntax error, some style conventions issues, and other structural problems of code.

2. ESLint <br/>
ESLint is completely configurable and pluggable, every single rule is a plug-in, and you can add more dynamically during runtime. Every rule runs with only basic syntax validation, or mixes and matches the bundled rules and your custom rules to make ESLint perfect for your project. A developer can modify which rules your project uses either by using a configuration file.

3. JSHint <br/>
It has support for many libraries, such as jQuery, QUnit, NodeJS, Mocha, and so on. JSHint is used to enforce coding conventions and style guides. JSHint is configurable and available through the node package manager (npm). Developers can control JSHint's behavior through specifying linting options. <br/>
[(Bellairs, 2019)](#bronnen)

## My linter choice
I've downloaded ESLint. I still have some problems using it. I don't see the errors ESLint encounter on Sublime, but if I type `npx eslint index.js` in the terminal it does find errors. I have installed ESLint based on my preferences. I instantly got 58 errors because I didn't use semicolons, but I want to start to use them, and mixed tabs and spaces as indents. I did some quick fixes by using `eslint --fix index.js`.

<img width="556" alt="Schermafbeelding 2020-06-04 om 22 36 30" src="https://user-images.githubusercontent.com/59770136/83808074-68c0a080-a6b4-11ea-89ef-f60573c814af.png">

## Installed packages
[Emmet](https://emmet.io/): This package enables you to type dynamic CSS expressions or ‘abbreviations’ and have them expand into fully-functioning code.

[Less2css](https://packagecontrol.io/packages/Less2Css): This package converts less files to css compressed css files. I used this during my internship, but I actually want to start using Sass instead because it is better on a lot of fronts. [This](https://css-tricks.com/sass-vs-less/) article explains it in more detail. <br/>

I also adjusted the color theme, but I didn't install a package for that. I like to switch between themes based on how late it is. I tried to look for a package that has color themes for json files, because it is a quite bland look currently.

### Bronnen
Guimarães, G. (2019, 6 december). What is a linter and why your team should use it? Geraadpleegd op 4 juni 2020, van https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it

Bellairs, R. (2019, 19 maart). The Top JavaScript Linting Tools. Geraadpleegd op 4 juni 2020, van https://www.codeguru.com/tools/the-top-five-javascript-linting-tools.html

