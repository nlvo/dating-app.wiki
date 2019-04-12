## Linting (implementation)

What is 'linting'?
> Linting is the process of checking the source code for Programmatic as well as Stylistic errors. This is most helpful in identifying some common and uncommon mistakes that are made during coding.

> A Lint or a Linter is a program that supports linting (verifying code quality). They are available for most languages like JavaScript, CSS, HTML, Python, etc..

[Source](https://stackoverflow.com/questions/8503559/what-is-linting)

What are common tools for 'linting'?

Javascript
* JS Lint
* JS Hint
* ES Lint

[source](https://codeburst.io/javascript-linting-tools-comparison-ebcb4aa23c49)

## Code editor with theme
<img width="1440" alt="vscode-theme" src="https://user-images.githubusercontent.com/8554238/54475430-8e346680-47f1-11e9-8c22-78e95c227304.png">

This is one of my personal favorite theme, it's called [material theme](https://material-theme.site/). Whenever I try a new editor, this is what I look for. The theme is not to dark or to light, I've been using this in sublime and also in phpstorm. So far so good.

## Extensions
At the moment I'm trying vscode, so far so good. I used to use sublime, so there shortcuts aren't that different, which makes it a bit easier to use.

* material theme
* eslint
* beautify

### Eslint
Is a linter who will help you to find stylistic errors. This will help to prevent me from having bugs or errors which are created by stylistic errors. It also helps you to be consistent for example using just ES5 or ES6.

### Beautify
The reason I use beautify is to cleanup my code structure if needed or when I work together with others who aren't consistent or have used different spaces/tabs.

Compared to sublime I didn't need to install as many extensions as I thought, a lot of it existed already in vscode.

## Ejs VS Pug
Personally I tried both of them, but with pug you had to be quite carefull with nesting. Which gave me a ton of headache. But even though it looked cleaner, I liked to actually see the html structure/nesting and seeing where everything was closed.

With Ejs it's pretty straightforward it's just like HTML but with Javascript in it. It also lookes a bit like PHP templating engines, which did help a bit. And it's easier to work together with others who haven't worked with ejs before, pug has a bit of a learning curve. Whereas ejs, anyone who knows how to write HTML can easily jump right into it.

So in the end I chose to go with Ejs it's bit easier to use, I could use HTML tags like I usually do. And it has the option to include partials which was all I needed for this project.