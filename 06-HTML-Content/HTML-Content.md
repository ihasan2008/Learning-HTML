# Topic 06 — HTML Content

## 1. HTML Content কী?

HTML Content হলো একটি Web Page-এর ভিতরে থাকা সকল দৃশ্যমান (Visible) এবং অর্থবহ (Meaningful) তথ্য, যেমন—লেখা, ছবি, লিংক, তালিকা, টেবিল, ফর্ম, অডিও, ভিডিও ইত্যাদি, যা Browser ব্যবহারকারীর সামনে প্রদর্শন করে।

---

## 2. HTML Content Types

HTML Content বিভিন্ন ধরনের হতে পারে। প্রতিটি ধরনের Content নির্দিষ্ট উদ্দেশ্যে ব্যবহার করা হয়।

### 2.1 Text Content
- Heading
- Paragraph
- Text Formatting
- সাধারণ লেখা প্রদর্শনের জন্য ব্যবহৃত হয়।

### 2.2 Image Content
- Image
- Picture
- Figure
- Website-এ ছবি প্রদর্শনের জন্য ব্যবহৃত হয়।

### 2.3 Link Content
- Internal Link
- External Link
- Email Link
- Phone Link
- এক Page থেকে অন্য Page-এ যাওয়ার জন্য ব্যবহৃত হয়।

### 2.4 List Content
- Ordered List
- Unordered List
- Description List
- তথ্য তালিকা আকারে প্রদর্শনের জন্য ব্যবহৃত হয়।

### 2.5 Table Content
- Table
- Row
- Column
- Header
- সারণি আকারে তথ্য প্রদর্শনের জন্য ব্যবহৃত হয়।

### 2.6 Form Content
- Form
- Input
- Button
- Select
- Textarea
- ব্যবহারকারীর তথ্য সংগ্রহের জন্য ব্যবহৃত হয়।

### 2.7 Media Content (Audio / Video)
- Audio
- Video
- Source
- Track
- মাল্টিমিডিয়া প্রদর্শনের জন্য ব্যবহৃত হয়।

### 2.8 Semantic Content
- Header
- Main
- Section
- Article
- Aside
- Footer
- Content-এর অর্থ ও Structure বোঝানোর জন্য ব্যবহৃত হয়।

### 2.9 Preformatted Content
- pre
- Whitespace
- Line Break
- মূল Formatting ঠিক রেখে Content প্রদর্শনের জন্য ব্যবহৃত হয়।

### 2.10 Code Content
- code
- kbd
- samp
- var
- Programming Code প্রদর্শনের জন্য ব্যবহৃত হয়।

### 2.11 Quote Content
- blockquote
- q
- cite
- abbr
- উদ্ধৃতি ও রেফারেন্স প্রদর্শনের জন্য ব্যবহৃত হয়।

### 2.12 Inline Content
- span
- em
- strong
- mark
- small
- একই লাইনের ভিতরে ছোট Content প্রদর্শনের জন্য ব্যবহৃত হয়।

---

## 3. HTML Content Structure

HTML Content একটি নির্দিষ্ট Structure অনুসরণ করে।

HTML Document
│
▼
<body>
│
├── Heading
├── Paragraph
├── Image
├── List
├── Table
├── Form
├── Media
└── Footer

Content Parent ও Child Relationship অনুসরণ করে Nested Structure তৈরি করে।

---

## 4. Empty Content Elements (Void Elements)

Void Element হলো এমন HTML Element যেগুলোর কোনো Closing Tag থাকে না এবং এগুলোর ভিতরে কোনো Content লেখা যায় না।

উদাহরণ—

- `<br>`
- `<hr>`
- `<img>`
- `<input>`
- `<meta>`
- `<link>`
- `<base>`
- `<source>`
- `<track>`
- `<area>`
- `<embed>`
- `<col>`
- `<param>`

---

## 5. HTML Content Rules

HTML Content লেখার সময় কিছু নিয়ম অনুসরণ করা উচিত।

- Proper Nesting ব্যবহার করুন।
- Closing Tag সঠিকভাবে লিখুন।
- Void Element-এ Closing Tag লিখবেন না।
- সঠিক Indentation বজায় রাখুন।
- Semantic Tag ব্যবহার করুন।
- Accessibility অনুসরণ করুন।
- অর্থবহ Content লিখুন।
- HTML Validation অনুসরণ করুন।

---

## 6. Real Website Content Example

একটি সাধারণ Website-এ নিচের ধরনের Content থাকে—

- Website Logo
- Navigation Menu
- Hero Section
- Heading
- Paragraph
- Image
- Product Card
- Table
- Contact Form
- Audio / Video
- Footer
- Copyright Information

এই সব Content একত্রে একটি সম্পূর্ণ এবং ব্যবহারযোগ্য Web Page তৈরি করে।

---

## 7. Semantic Content বনাম Generic Content

Semantic element তার content-এর অর্থ বা ভূমিকা প্রকাশ করে। যেমন `<nav>` navigation, `<main>` page-এর প্রধান content এবং `<article>` স্বতন্ত্র content বোঝায়।

Generic container `<div>` এবং inline container `<span>` নিজে থেকে নির্দিষ্ট semantic meaning দেয় না।

~~~html
<!-- Semantic structure -->
<main>
  <article>
    <h1>Learning HTML</h1>
    <p>HTML gives a page its structure.</p>
  </article>
</main>

<!-- Generic containers: meaning must be understood from context/classes -->
<div class="main">
  <div class="article">
    <h1>Learning HTML</h1>
    <p>HTML gives a page its structure.</p>
  </div>
</div>
~~~

যেখানে উপযুক্ত semantic element আছে, সেখানে শুধু styling-এর সুবিধার জন্য `div` ব্যবহার না করে semantic element বেছে নাও।

## 8. একটি Page-এ বিভিন্ন Content একসাথে

নিচের উদাহরণে heading, paragraph, link, image, list এবং semantic section একসাথে ব্যবহার করা হয়েছে।

~~~html
<main>
  <article>
    <h1>My Learning Journey</h1>
    <p>I am learning HTML step by step.</p>

    <figure>
      <img src="images/study.jpg" alt="A desk with a laptop and notebook">
      <figcaption>My study setup</figcaption>
    </figure>

    <h2>My learning goals</h2>
    <ul>
      <li>Understand HTML structure</li>
      <li>Practice semantic elements</li>
      <li>Build a small website</li>
    </ul>

    <p>
      Read the
      <a href="https://developer.mozilla.org/en-US/docs/Web/HTML">
        MDN HTML guide
      </a>.
    </p>
  </article>
</main>
~~~

### Example থেকে যা শিখবে

- Heading দিয়ে content-এর hierarchy তৈরি হয়।
- Paragraph সাধারণ text content ধারণ করে।
- Figure ও figcaption image-এর সাথে caption যুক্ত করে।
- List related item-গুলোকে group করে।
- Anchor অন্য resource-এ navigation তৈরি করে।
- Alt text image দেখতে না পাওয়া বা screen reader ব্যবহারকারীদের জন্য image-এর অর্থ জানায়।

## 9. HTML Content লেখার Accessibility Rules

1. Heading level অর্থপূর্ণ ক্রমে ব্যবহার করো; শুধু বড় font পাওয়ার জন্য heading tag বেছে নিও না।
2. Informative image-এ context অনুযায়ী meaningful `alt` text দাও।
3. Link text যেন destination বা purpose বোঝায়; শুধু “Click here” এড়িয়ে চলো।
4. Form control-এর সাথে `label` যুক্ত করো।
5. Table ব্যবহার করো tabular data-এর জন্য, page layout-এর জন্য নয়।
6. Video বা audio-এর প্রয়োজন অনুযায়ী caption, transcript বা alternative দাও।

## 10. Practice Tasks

1. Heading, paragraph, list এবং link দিয়ে একটি profile section তৈরি করো।
2. Image-এর সাথে meaningful alt text ও caption যোগ করো।
3. `div`-ভিত্তিক layout-কে উপযুক্ত semantic element দিয়ে সাজাও।
4. একটি ছোট article page তৈরি করে keyboard দিয়ে সব link ব্যবহার করা যায় কি না পরীক্ষা করো।
5. HTML Validator দিয়ে markup পরীক্ষা করো।


## References

- [MDN — Content Categories](https://developer.mozilla.org/en-US/docs/Web/HTML/Content_categories)
- [MDN — Structuring Content](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
- [MDN — HTML Elements Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
