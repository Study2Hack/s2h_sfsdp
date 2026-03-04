# Study2Hack – HTML5 Fundamentals (Beginner Notes)

## What is HTML5?
HTML (HyperText Markup Language) is the standard language used to **structure content on the web**.  
HTML5 is the modern version that introduces:
- Semantic elements
- Better accessibility
- Cleaner structure
- Native multimedia support

> HTML defines **structure**, not styling or logic.

---

## Basic HTML5 Document Structure

```html
<!DOCTYPE html>
<html lang="en-US">
  <head>
    <meta charset="UTF-8">
    <title>Hello HTML!</title>
  </head>
  <body>
    <!-- Page content goes here -->
  </body>
</html>
```

## Key Elements Explained


- Declares the document as HTML5 (must be the first line).

```bash
<!DOCTYPE html>
```

- Helps screen readers, search engines, and accessibility tools.

```bash
<html lang="en-US">
```

- Ensures proper character encoding for all languages.

```bash
<meta charset="UTF-8">
```

- Appears in the browser tab and search engine results.

```bash
<title>
```

## Semantic Layout Example

```bash
<header>
  <h1>Hello World!</h1>
  <h2>Hello World!</h2>
  <h3>Hello World!</h3>
  <h4>Hello World!</h4>
  <h5>Hello World!</h5>
  <h6>Hello World!</h6>
</header>
```

## Headings (h1 - h6)

- Used for structure, not styling
- Only ONE ``` <h1> ``` per page
- Do not skip heading levels
- ``` <h1> ``` is the most important, ``` <h6> ``` the least

## Sectioned Content

```bash
<section>
  <img src="https://placehold.it/200x200" alt="placeholder image">

  <p>This is a paragraph.</p>

  <p>
    This is a paragraph with <strong>bolded text</strong>.
  </p>

  <ul>
    <li>This is list item one</li>
    <li>This is list item two</li>
    <li>This is list item three</li>
  </ul>

  <ol>
    <li>First item</li>
    <li>Second item</li>
    <li>Third item</li>
  </ol>

  <a href="https://www.google.com">This is a link to Google.com</a>
</section>
```

## Images (img)

```bash
<img src="image.png" alt="description">
```

## Important Notes

- ```<img>``` is a self-closing tag

- alt attribute is mandatory

- Used by screen readers

- Displayed if the image fails to load

❌ Incorrect:

```bash
<img></img>
```

## Paragraphs (p)

```bash
<p> This is a paragraph.</p>
```
- Used for standard text
- Browser automatically adds spacing

## Text_emphasis

```bash
    <strong>Important text</strong>
```

- ``` <strong> ``` adds semantic importance
- Screen readers emphasize this text

## Strong_vs_bold

- ``` <strong> ``` - Semantic importance (Recommended) 
- ``` <b> ``` - Visual bold only Not semantic

### Use ``` <strong> ``` in modern HTML5
## List
### Unordered List

```bash 
    <ul>
      <li>Item one</li>
      <li>Item two</li>
    </ul>
```

### Ordered List

```bash
    <ol>
      <li>First</li>
      <li>Second</li>
    </ol>
```

- Lists must contain ``` <li> ``` elements

 ## Links

 ```bash
    <a href="https://www.google.com">Visit Google</a>
```

## Notes

- href defines the destination URL
- Without href, the link is not clickable

❌ Incorrect:

```bash
    <a>Text</a>
```

## Self_closing_tags

  Common self-closing tags

```bash
    <img>
    <br>
    <hr>
    <meta>
    <link>
    <input>
```

## These tags do not require a closing tag

- Always include alt for images
- Use semantic tags (header, section)
- Only one ``` <h1> ``` per page
- Do not skip heading levels
- Use ``` <strong> ``` instead of ``` <b> ```

## You've learned
- HTML5 document structure
- Semantic layout
- Headings hierarchy
- Images with accessibility
- Paragraphs and text emphasis
- Ordered and unordered lists
- Links and navigation
- Self-closing tags

---
© 2026 Study2Hack, LLC, brand. Confidential and Proprietary. All Rights Reserved.