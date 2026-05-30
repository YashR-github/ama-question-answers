# ama-question-answers

### What is margin collapsing?
Margin collapse is a CSS behavior where the top and bottom margins of adjacent block-level elements are combined into a single margin. Instead of the two margins adding up (e.g., \(20px + 20px = 40px\)), the resulting space is typically equal to the largest of the individual margins (e.g., \(20px\)).

### Why do void elements not have a closing tag?
Void elements do not contain any content, so they do not require a closing tag.
Examples: `<img>`, `<br>`, `<hr>`, `<input>`.

### What does the rel attribute tell in a link tag?
The `rel` attribute specifies the relationship between the current document and the linked resource.
Example: `rel="stylesheet"` indicates the linked file is a CSS stylesheet.

### How to import a font which is not in HTML?
If the font is available through a URL (such as Google Fonts), use href with link tag to import using its url.<br>
Eg:
```
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Roboto&display=swap">
```
If the font is available as a locally stored file:
Use `@font-face`:
Eg:
For a font file such as myfont.ttf, use CSS @font-face with src:
```
@font-face {
  font-family: 'MyFont';
  src: url('./fonts/myfont.ttf');
}

body {
  font-family: 'MyFont';
}
```
### Can we have multiple body tags?
According to the official mdn docs, multiple `<body>` tags are not allowed in an HTML document.
If we use more than one `<body>` tags in an HTML document, it will lead to following issues:
1. Browser Correction: Modern web browsers try to fix bad code. If you write two <body> tags, the browser will automatically merge their contents into a single <body> element when building the Document Object Model (DOM).<b2>
2. Invalid Markup: Your document will fail official W3C HTML Validation standards.<br>
3. Broken Layouts: It can cause unexpected rendering glitches, break CSS cascading rules, and cause issues with JavaScript scripts.

### What is the use of the required attribute in forms?
The `required` attribute (act as a boolean attribute) is used on interactive form elements inside an HTML <form> to make a form field mandatory before submission.

### Difference between wrap and wrap-reverse?
- `wrap`: Extra flex items move to the next line below.
- `wrap-reverse`: Extra flex items move to the next line above.

### What are breakpoints in responsive design?
Breakpoints are screen widths where different CSS rules are applied using media queries. <br>
Examples of common breakpoint ranges:
- < 576px: Mobile portrait view (small screens) <br>
- 576px - 767px: Mobile landscape view <br>
- 768px - 991px: Tablets (medium screens) <br>
- 992px - 1199px: Laptops and small desktops (large screens) <br>
- \>= 1200px: Extra-large desktop monitors

### Difference between HTML and HTML5?
- HTML: Older version of the markup language.
- HTML5: Latest version with semantic tags, audio/video support, canvas, and improved document structure. 

###  What is overflow?
Overflow is when the content inside an element is larger than the specified width or height of its bounding container. To control how the browser handles this extra, spilling content, you use the CSS `overflow` property.<br>
The `overflow` property controls what happens when content exceeds an element's size.
Values used with `overflow`: `visible`, `hidden`, `scroll`, `auto`.

### When is align-content used?
`align-content` is used in flexbox or grid when there are multiple rows/columns and extra space along the cross-axis.

### What are table tags in HTML?
Common table tags:
- `<table>` — table
- `<tr>` — table row
- `<th>` — header cell
- `<td>` — data cell
- `<thead>` — table header section
- `<tbody>` — table body section
- `<tfoot>` — table footer section

### Does justify-content change its alignment axis?
No. `justify-content` always aligns items along the main axis. The main axis changes based on `flex-direction`.

### What is a pseudo-element in CSS?
A pseudo-element is a keyword added to a selector that lets you style a specific part of an HTML element or insert virtual content without changing your HTML structure.<br>
pseudo-elements use a double colon (::) notation to distinguish them from pseudo-classes (which use a single colon :).
Examples: `::before`, `::after`, `::first-letter`, `::first-line`.

### Difference between display:none and opacity:0?
- `display: none` → Element is removed from layout and not visible, even for the screen readers.
- `opacity: 0` → Element is invisible due to being transparent but still occupies space and can receive interactions.
