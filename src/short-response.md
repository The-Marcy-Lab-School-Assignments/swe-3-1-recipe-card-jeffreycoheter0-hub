# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**
`<head>` contains **"meta data"** that is not shown in the webpage. `<meta>` has the configuration of the website, and `<title>` is the tab name of the webpage ("document"). `<body>` contains all the main information that is shown on the front page of the website.

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**
1. We should use elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything, as this is simply for organization and clean-looking code. The “header” is the introduction, “main” is the content related to the “document”, and the “footer” is well known for copyright data, or links related to the “document”.

## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:
1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**

```css
ul {
  background-color: yellow;
}

.vegetable {
  color: green;
}

#favorite {
  font-style: bold;
}
```


## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**
1. **content** contains the "content" the element holds (img, `<tags>`, etc...).
2. **padding** is the space around the **content**. Background of the content. 
3. **border** is the space around the **padding**.
4. **margin** creates a space between the elements and other elements.

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**
1. When using `box-sizing: border-box`, we solve the issue of manually changing "padding" and "dimensions" that affect the content box. Instead, the affected content is automatically shrunk to fit in the padding box. 
2. We include it in a CSS reset in our CSS file to remove default CSS styles.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**

1. The difference between the 3 displays is that `block` stacks elements vertically, `inline` displays elements horizontally in a line of text, and `inline-block` is similar to `inline`, but now you have control over the height and width.
2. An example of using `inline-block` is when you want to create space between each `nav` link.