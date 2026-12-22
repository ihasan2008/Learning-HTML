# Topic 02 — HTML Document

একটি HTML Document হলো একটি Web Page-এর সম্পূর্ণ কাঠামো (Structure)। Browser এই Document পড়ে একটি Web Page তৈরি করে এবং ব্যবহারকারীর সামনে প্রদর্শন করে।

প্রতিটি HTML File সাধারণত নিচের কাঠামো অনুসরণ করে।

```html
<!DOCTYPE html>
<html>
    <head>
        <title>My Website</title>
    </head>
    <body>

    </body>
</html>
```

---

## HTML Document-এর অংশসমূহ

একটি HTML Document প্রধানত ৫টি অংশ নিয়ে গঠিত।

1. `<!DOCTYPE html>`
2. `<html>`
3. `<head>`
4. `<title>`
5. `<body>`

---

## HTML Document Structure Diagram

```text
HTML Document
│
├── <!DOCTYPE html>
│
└── <html>
    │
    ├── <head>
    │   │
    │   └── <title>
    │
    └── <body>
```

---

## প্রতিটি অংশের কাজ

### ১. `<!DOCTYPE html>`

এটি Browser-কে জানায় যে এটি একটি **HTML5 Document**।

এটি কোনো HTML Tag নয়।

এর কাজ হলো Browser-কে সঠিক Rendering Mode-এ Page প্রদর্শন করতে বলা।

```html
<!DOCTYPE html>
```

---

### ২. `<html>`

এটি পুরো HTML Document-এর Root Element।

Document-এর সকল Element এই Tag-এর ভিতরে থাকে।

```html
<html>

</html>
```

সব HTML Code এই Tag-এর ভিতরে লেখা হয়।

---

### ৩. `<head>`

`<head>` অংশে এমন তথ্য থাকে যা Browser ব্যবহার করে, কিন্তু ব্যবহারকারী সরাসরি Web Page-এ দেখতে পায় না।

এখানে সাধারণত থাকে—

* Title
* Meta Tag
* CSS Link
* JavaScript File Link
* Favicon
* Font Link

উদাহরণ—

```html
<head>

</head>
```

---

### ৪. `<title>`

`<title>` Tag Browser Tab-এর নাম নির্ধারণ করে।

উদাহরণ—

```html
<title>My Website</title>
```

Browser-এর Tab-এ দেখা যাবে—

```text
My Website
```

এটি SEO-এর জন্যও গুরুত্বপূর্ণ।

---

### ৫. `<body>`

`<body>` অংশে Website-এর সব দৃশ্যমান (Visible) Content লেখা হয়।

যেমন—

* Heading
* Paragraph
* Image
* Button
* Table
* Form
* Video

উদাহরণ—

```html
<body>

    <h1>Welcome</h1>

    <p>Hello World</p>

</body>
```

Browser-এ এই অংশটিই দেখা যায়।

---

## Browser কীভাবে HTML Document পড়ে?

Browser HTML File-টি উপরের দিক থেকে নিচের দিকে পড়ে।

প্রক্রিয়াটি সাধারণত এমন হয়—

```text
Read DOCTYPE
        │
        ▼
Read HTML
        │
        ▼
Read HEAD
        │
        ▼
Read TITLE
        │
        ▼
Read BODY
        │
        ▼
Display Web Page
```

---

## HTML Document-এর Flow

```text
HTML File
     │
     ▼
Browser
     │
     ▼
DOCTYPE
     │
     ▼
HTML
     │
     ▼
HEAD
     │
     ▼
BODY
     │
     ▼
Web Page
```

---

## বাস্তব উদাহরণ

ধরুন আপনি একটি **বই** তৈরি করছেন।

* `<!DOCTYPE html>` → বইটি কোন ভাষা বা ফরম্যাটে লেখা তা জানায়।
* `<html>` → পুরো বই।
* `<head>` → বইয়ের কভার ও তথ্য (শিরোনাম, লেখক, প্রকাশক ইত্যাদি)।
* `<title>` → বইয়ের নাম।
* `<body>` → বইয়ের মূল লেখা।

অর্থাৎ—

* **DOCTYPE** → Document-এর ধরন।
* **HTML** → পুরো Document।
* **HEAD** → তথ্য (Metadata)।
* **TITLE** → Page-এর নাম।
* **BODY** → দৃশ্যমান Content।

---

## HTML Document-এর বৈশিষ্ট্য

* প্রতিটি HTML File-এর একটি মৌলিক কাঠামো থাকে।
* `<!DOCTYPE html>` HTML5 নির্দেশ করে।
* `<html>` হলো Root Element।
* `<head>` Metadata ধারণ করে।
* `<title>` Browser Tab-এর নাম নির্ধারণ করে।
* `<body>`-তে দৃশ্যমান Content থাকে।
* Browser এই কাঠামো অনুসরণ করেই Web Page তৈরি করে।

---

## সম্পূর্ণ উদাহরণ

```html
<!DOCTYPE html>
<html>
    <head>
        <title>My First Website</title>
    </head>

    <body>

        <h1>Welcome</h1>

        <p>This is my first HTML page.</p>

    </body>
</html>
```

Browser-এ দেখা যাবে—

```text
------------------------------------
| My First Website              ✕ |
------------------------------------

Welcome

This is my first HTML page.
```

---

## Modern HTML Document Template

বাস্তব Project-এ শুধু `html`, `head` ও `body` লিখলেই যথেষ্ট নয়। Language, character encoding, responsive viewport এবং page metadata-ও ঠিকভাবে নির্ধারণ করা উচিত।

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="A short description of this page.">
  <title>My First Website</title>
  <link rel="icon" href="images/favicon.png">
  <link rel="stylesheet" href="css/style.css">
  <script src="js/main.js" defer></script>
</head>
<body>
  <header>
    <h1>Welcome to My Website</h1>
  </header>

  <main>
    <p>I am learning how an HTML document works.</p>
  </main>
</body>
</html>
~~~

### Template-এর গুরুত্বপূর্ণ অংশ

| Code | কাজ |
|---|---|
| `lang="en"` | মূল page language জানায়; বাংলা page হলে `lang="bn"` ব্যবহার করো। |
| `charset="UTF-8"` | বাংলা, English এবং অন্যান্য Unicode character সঠিকভাবে দেখাতে সাহায্য করে। |
| `name="viewport"` | Mobile screen-এ page-এর layout ও viewport scale ঠিক রাখতে সাহায্য করে। |
| `name="description"` | Page-এর সংক্ষিপ্ত বর্ণনা দেয়; search result-এ ব্যবহার হতে পারে। |
| `rel="icon"` | Browser tab-এর favicon যুক্ত করে। |
| `rel="stylesheet"` | External CSS file যুক্ত করে। |
| `defer` | HTML parsing চলাকালে script download করে এবং parsing শেষ হলে execute করে। |

## Head এবং Body-এর পার্থক্য

- `head`-এ page সম্পর্কে metadata, title, stylesheet link এবং script reference থাকে।
- `body`-তে user-এর জন্য page content থাকে।
- `head`-এর metadata সাধারণত page-এর মূল content হিসেবে দেখা যায় না।
- CSS দিয়ে `head`-এর কোনো element-এর style করা আর সেটিকে page-এর visible content হিসেবে দেখানো এক বিষয় নয়।

## File Path কীভাবে কাজ করে?

HTML document থেকে image, CSS বা JavaScript file যুক্ত করার সময় সঠিক path দিতে হয়।

~~~html
<!-- একই folder -->
<img src="logo.png" alt="Website logo">

<!-- images folder-এর ভিতরে -->
<img src="images/logo.png" alt="Website logo">

<!-- parent folder-এর file -->
<link rel="stylesheet" href="../style.css">
~~~

Path ভুল হলে resource load হবে না। Browser DevTools-এর Network panel-এ 404 error আছে কি না পরীক্ষা করো।

## Common Mistakes

1. `<!doctype html>` বাদ দেওয়া।
2. বাংলা content থাকা সত্ত্বেও `lang` attribute ভুল বা অনুপস্থিত রাখা।
3. `charset="UTF-8"` না দেওয়া।
4. Mobile viewport meta tag বাদ দেওয়া।
5. CSS বা JavaScript-এর file path ভুল লেখা।
6. একাধিক conflicting `title` বা metadata রাখা।

## Practice Tasks

1. `index.html` নামে একটি file তৈরি করে modern template লিখো।
2. `lang="bn"` দিয়ে বাংলা paragraph যোগ করো।
3. নিজের page title ও description নির্ধারণ করো।
4. আলাদা CSS file যুক্ত করে background পরিবর্তন করো।
5. Browser tab, mobile preview এবং DevTools Network panel পরীক্ষা করো।


## সারসংক্ষেপ

একটি HTML Document হলো একটি Web Page-এর মৌলিক কাঠামো। এতে `<!DOCTYPE html>` Browser-কে HTML5 সম্পর্কে জানায়, `<html>` পুরো Document ধারণ করে, `<head>` Metadata সংরক্ষণ করে, `<title>` Browser Tab-এর নাম নির্ধারণ করে এবং `<body>`-তে ব্যবহারকারীর জন্য দৃশ্যমান সব Content থাকে। HTML শেখার প্রথম ব্যবহারিক ধাপ হলো এই Document Structure ভালোভাবে বোঝা।

---

## References

- [MDN — Basic HTML Syntax](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax)
- [MDN — The Head Metadata](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata)
- [MDN — HTML Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference)
- [WHATWG — Document Metadata](https://html.spec.whatwg.org/multipage/semantics.html#document-metadata)
