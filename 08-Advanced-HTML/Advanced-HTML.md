# Topic 08 — Advanced HTML

Advanced HTML হলো HTML-এর এমন কিছু আধুনিক (Modern) এবং উন্নত (Advanced) Feature ও Technique, যা ব্যবহার করে আরও Professional, Responsive, Accessible এবং SEO-Friendly Website তৈরি করা যায়। Basic HTML শেখার পর এই বিষয়গুলো শেখা একজন Web Developer-এর জন্য অত্যন্ত গুরুত্বপূর্ণ।

---

## 1. Advanced HTML কী?

Advanced HTML হলো HTML-এর উন্নত বিষয়গুলোর সমষ্টি। এতে Semantic Tag, Multimedia, Graphics, Accessibility, SEO, Web API এবং অন্যান্য আধুনিক Feature সম্পর্কে শেখানো হয়।

---

## 2. Semantic HTML

Semantic HTML এমন Tag ব্যবহার করে যা Content-এর অর্থ (Meaning) স্পষ্টভাবে প্রকাশ করে। যেমন—`<header>`, `<main>`, `<section>`, `<article>` এবং `<footer>`।

---

## 3. HTML Entities

HTML Entities ব্যবহার করে বিশেষ Character ও Symbol প্রদর্শন করা হয়, যেগুলো সরাসরি HTML-এ লেখা যায় না। যেমন—`&copy;`, `&lt;`, `&gt;` এবং `&nbsp;`।

---

## 4. HTML Emojis

HTML-এ Unicode Character ব্যবহার করে বিভিন্ন Emoji প্রদর্শন করা যায়। এটি Website-কে আরও আকর্ষণীয় ও ব্যবহারকারী-বান্ধব করে।

---

## 5. HTML Character Encoding

Character Encoding Browser-কে জানায় HTML File-এর লেখা কীভাবে পড়তে হবে। বর্তমানে `UTF-8` সবচেয়ে বেশি ব্যবহৃত Character Encoding।

---

## 6. HTML Iframe

`<iframe>` Tag ব্যবহার করে একটি Web Page-এর ভিতরে অন্য Website, YouTube Video, Google Map অথবা অন্য Content Embed করা যায়।

---

## 7. HTML Canvas

`<canvas>` Element JavaScript-এর সাহায্যে বিভিন্ন Shape, Line, Text, Animation এবং Game Graphics আঁকার জন্য ব্যবহৃত হয়।

---

## 8. HTML SVG

SVG (Scalable Vector Graphics) ব্যবহার করে উচ্চ মানের (High Quality) Vector Graphics, Icon এবং Diagram তৈরি করা যায়, যা Zoom করলেও ঝাপসা হয় না।

---

## 9. HTML Drag & Drop

Drag & Drop Feature-এর মাধ্যমে ব্যবহারকারী Mouse দিয়ে Element টেনে (Drag) অন্য জায়গায় রাখতে (Drop) পারে। এটি Interactive Application তৈরিতে ব্যবহৃত হয়।

---

## 10. HTML Geolocation

Geolocation API ব্যবহার করে ব্যবহারকারীর বর্তমান অবস্থান (Location) যেমন Latitude ও Longitude জানা যায়, যদি ব্যবহারকারী অনুমতি দেয়।

---

## 11. HTML Web Storage

Web Storage ব্যবহার করে Browser-এ Data সংরক্ষণ করা যায়। এর দুটি অংশ হলো `localStorage` এবং `sessionStorage`।

---

## 12. HTML Web Workers

Web Worker ব্যবহার করে Background-এ JavaScript Code চালানো যায়, ফলে Website ধীর (Slow) হয়ে যায় না এবং User Experience উন্নত হয়।

---

## 13. HTML Accessibility

Accessibility (A11Y) এমনভাবে Website তৈরি করার পদ্ধতি, যাতে প্রতিবন্ধী (Disabled) ব্যক্তিরাও সহজে Website ব্যবহার করতে পারেন। Screen Reader, Keyboard Navigation এবং ARIA Attribute এতে গুরুত্বপূর্ণ ভূমিকা রাখে।

---

## 14. HTML SEO Basics

SEO (Search Engine Optimization) হলো Website-কে Search Engine-এর জন্য উপযোগী করার প্রক্রিয়া। সঠিক Title, Meta Tag, Heading, Semantic HTML এবং Image-এর `alt` Attribute SEO উন্নত করতে সাহায্য করে।

---

## 15. HTML Best Practices

Professional HTML Code লেখার জন্য কিছু নিয়ম অনুসরণ করা উচিত। যেমন—Semantic Tag ব্যবহার করা, Proper Indentation বজায় রাখা, Meaningful Attribute লেখা, Accessibility অনুসরণ করা এবং HTML Validation করা।

---

## 16. Common HTML Mistakes

HTML শেখার সময় কিছু সাধারণ ভুল হয়, যেমন—Tag ঠিকভাবে Nest না করা, Closing Tag ভুলে যাওয়া, `alt` Attribute না লেখা, Deprecated Tag ব্যবহার করা এবং একই `id` একাধিকবার ব্যবহার করা।

---

## 17. HTML Validation

HTML Validation-এর মাধ্যমে HTML Code Standard অনুযায়ী সঠিক কিনা তা পরীক্ষা করা হয়। Validation করলে Error কমে এবং Browser Compatibility বৃদ্ধি পায়।

---

## 18. Real Project Example

Advanced HTML ব্যবহার করে Portfolio Website, Blog Website, Business Website, E-commerce Website, Landing Page এবং Dashboard-এর মতো বাস্তব Project তৈরি করা যায়।

---

## 19. Next Learning Steps

Advanced HTML শেখার পর নিচের বিষয়গুলো শেখা উচিত—

1. CSS (Styling)
2. Responsive Web Design
3. CSS Flexbox
4. CSS Grid
5. JavaScript
6. DOM Manipulation
7. Bootstrap
8. Git & GitHub
9. React.js
10. Backend Development

---

## Practical Advanced HTML Examples

এই section-এ কয়েকটি গুরুত্বপূর্ণ advanced concept-এর ব্যবহারিক code দেওয়া হলো। কিছু feature HTML element দিয়ে তৈরি হলেও সেগুলো চালাতে JavaScript, CSS, browser permission অথবা external service প্রয়োজন হতে পারে।

### Responsive Images

~~~html
<picture>
  <source media="(min-width: 800px)" srcset="images/large.webp">
  <source media="(min-width: 400px)" srcset="images/medium.webp">
  <img src="images/small.webp" alt="A mountain landscape">
</picture>
~~~

Browser উপযুক্ত source বেছে নিতে পারে। `img`-এর fallback source এবং meaningful `alt` text রাখা জরুরি।

### Form Validation

~~~html
<form action="/register" method="post">
  <label for="email">Email address</label>
  <input
    id="email"
    name="email"
    type="email"
    autocomplete="email"
    required
  >
  <button type="submit">Register</button>
</form>
~~~

`type="email"` এবং `required` browser-এর built-in validation চালু করে। তবে client-side validation নিরাপত্তার বিকল্প নয়; server-এও input validate করতে হয়।

### Audio and Video

~~~html
<video controls width="640" poster="images/video-cover.jpg">
  <source src="media/lesson.mp4" type="video/mp4">
  <track
    src="media/lesson-en.vtt"
    kind="captions"
    srclang="en"
    label="English"
  >
  Your browser does not support the video element.
</video>
~~~

ভিডিওর জন্য caption এবং প্রয়োজনে transcript দাও। Autoplay এড়িয়ে চলো, বিশেষ করে sound-সহ autoplay ব্যবহারকারীর অভিজ্ঞতা নষ্ট করতে পারে।

### Iframe-এর নিরাপদ ব্যবহার

~~~html
<iframe
  src="https://example.com/embed"
  title="Embedded example"
  loading="lazy"
  sandbox
  referrerpolicy="strict-origin-when-cross-origin">
</iframe>
~~~

- `title` embedded content-এর উদ্দেশ্য বোঝায়।
- `loading="lazy"` off-screen content পরে load করতে সাহায্য করতে পারে।
- `sandbox` embedded document-এর ক্ষমতা সীমিত করে। প্রয়োজন ছাড়া permission যোগ কোরো না।
- কেবল বিশ্বাসযোগ্য source embed করো এবং provider-এর security নির্দেশনা অনুসরণ করো।

### SVG এবং Canvas

~~~html
<svg viewBox="0 0 100 100" role="img" aria-labelledby="circle-title">
  <title id="circle-title">Blue circle</title>
  <circle cx="50" cy="50" r="35" fill="blue">
  </circle>
</svg>

<canvas id="drawing" width="200" height="100">
  A simple drawing area.
</canvas>
~~~

SVG নিজেই vector graphics markup। Canvas-এর ভিতরে drawing করতে JavaScript Canvas API ব্যবহার করতে হয়; canvas-এর fallback text-ও দাও।

### Web Storage

~~~javascript
localStorage.setItem("theme", "dark");
const savedTheme = localStorage.getItem("theme");

sessionStorage.setItem("formStep", "2");
~~~

`localStorage` browser session-এর পরেও data রাখতে পারে; `sessionStorage` সাধারণত tab session পর্যন্ত থাকে। Sensitive data, password বা authentication secret Web Storage-এ রাখা উচিত নয়। Storage user-এর browser-এ থাকে এবং user তা clear করতে পারেন।

### Accessibility Checklist

- Semantic landmark যেমন `header`, `nav`, `main`, `footer` ব্যবহার করো।
- সব interactive control keyboard দিয়ে ব্যবহার করা যায় কি না পরীক্ষা করো।
- Form control-এর সাথে visible label যুক্ত করো।
- Image-এর অর্থপূর্ণ alternative text দাও।
- Video-তে captions এবং প্রয়োজন হলে transcript দাও।
- Native HTML control কাজ করলে অকারণে custom ARIA widget বানিও না।

### SEO and Metadata Example

~~~html
<head>
  <title>Learning HTML — Beginner Guide</title>
  <meta
    name="description"
    content="Learn HTML structure, elements, forms, and semantic markup."
  >
</head>
~~~

প্রতিটি page-এর জন্য আলাদা ও বর্ণনামূলক title এবং page-এর সাথে সম্পর্কিত description লেখো। Metadata search ranking নিশ্চিত করে না; এটি page সম্পর্কে পরিষ্কার তথ্য দিতে সাহায্য করে।

### Performance and Security Basics

1. প্রয়োজন অনুযায়ী image dimension নির্ধারণ করো এবং উপযুক্ত modern image format ব্যবহার করো।
2. নিচের দিকে থাকা image-এর জন্য `loading="lazy"` বিবেচনা করো; page-এর গুরুত্বপূর্ণ প্রথম image অকারণে lazy-load কোরো না।
3. Third-party script ও embed সীমিত রাখো।
4. User input-কে বিশ্বাস কোরো না; backend-এ validate ও sanitize করো।
5. HTTPS ব্যবহার করো এবং sensitive data URL বা HTML comment-এ রেখো না।
6. External link-এ নতুন tab খোলার প্রয়োজন থাকলে নিরাপদ `rel` value ও উপযুক্ত UX বিবেচনা করো।

## Advanced HTML Practice Project

একটি Accessible Portfolio Page তৈরি করো। এতে থাকবে:

- Semantic header, nav, main, section, article এবং footer।
- Responsive image এবং descriptive alt text।
- Contact form with labels and built-in validation।
- একটি video বা audio element with captions/transcript।
- Page title ও meta description।
- Keyboard navigation ও HTML validation test।


## সারসংক্ষেপ

Advanced HTML হলো HTML-এর আধুনিক ও উন্নত অংশ, যেখানে Semantic HTML, Entity, Emoji, Character Encoding, Iframe, Canvas, SVG, Drag & Drop, Geolocation, Web Storage, Accessibility, SEO এবং অন্যান্য গুরুত্বপূর্ণ বিষয় শেখানো হয়। এগুলো শেখার মাধ্যমে আরও Professional, Modern এবং User-Friendly Website তৈরি করা সম্ভব হয়। এরপর CSS এবং JavaScript শেখার মাধ্যমে পূর্ণাঙ্গ Frontend Development শুরু করা যায়।

---

## References

- [MDN — HTML Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference)
- [MDN — Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [MDN — HTML Forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
- [WHATWG — HTML Standard](https://html.spec.whatwg.org/multipage/)
- [W3C — WAI Tutorials](https://www.w3.org/WAI/tutorials/)
