# Topic 01 — HTML Basics

HTML (HyperText Markup Language) হলো একটি **Markup Language**, যা ওয়েব পেজ (Web Page) তৈরির জন্য ব্যবহৃত হয়। এটি কোনো Programming Language নয়; বরং এটি বিভিন্ন **Tag (ট্যাগ)** ব্যবহার করে একটি ওয়েব পেজের কাঠামো (Structure) তৈরি করে।

সহজ ভাষায়, HTML হলো একটি ওয়েবসাইটের **কঙ্কাল (Skeleton)**। যেমন একটি বাড়ি নির্মাণের আগে তার মূল কাঠামো তৈরি করা হয়, ঠিক তেমনি একটি ওয়েবসাইট তৈরির প্রথম ধাপ হলো HTML দিয়ে তার গঠন তৈরি করা।

HTML-এর মাধ্যমে আমরা একটি ওয়েব পেজে বিভিন্ন ধরনের উপাদান (Element) যোগ করতে পারি, যেমন—

* Heading (শিরোনাম)
* Paragraph (অনুচ্ছেদ)
* Image (ছবি)
* Link (লিংক)
* Button (বাটন)
* Table (টেবিল)
* List (তালিকা)
* Form (ফর্ম)
* Audio ও Video
* এবং আরও অনেক কিছু।

HTML একটি **Tag-based Language**। প্রতিটি উপাদান সাধারণত একটি Opening Tag (`<tag>`) এবং একটি Closing Tag (`</tag>`) এর মাধ্যমে লেখা হয়। ব্রাউজার এই ট্যাগগুলো পড়ে ব্যবহারকারীর সামনে একটি সুন্দর ও গঠনবদ্ধ ওয়েব পেজ প্রদর্শন করে।

## HTML-এর পূর্ণরূপ (Full Form)

**HTML = HyperText Markup Language**

* **HyperText** → একটি ডকুমেন্ট থেকে অন্য ডকুমেন্টে Link-এর মাধ্যমে সংযোগ স্থাপন করার পদ্ধতি।
* **Markup** → Tag ব্যবহার করে কনটেন্টের গঠন ও অর্থ নির্ধারণ করার প্রক্রিয়া।
* **Language** → নির্দিষ্ট নিয়ম (Syntax) অনুসরণ করে লেখা একটি ভাষা।

## HTML-এর প্রধান বৈশিষ্ট্য

1. এটি একটি Markup Language।
2. এটি Web Page-এর Structure তৈরি করে।
3. এটি Tag এবং Element-এর মাধ্যমে কাজ করে।
4. এটি শেখা সহজ।
5. এটি সকল আধুনিক Web Browser সমর্থন করে।
6. এটি CSS এবং JavaScript-এর সাথে একসাথে ব্যবহার করা হয়।
7. এটি Cross-Platform অর্থাৎ Windows, Linux এবং macOS-এ একইভাবে কাজ করে।
8. এটি Web Development-এর ভিত্তি (Foundation)।

## HTML কী করতে পারে?

HTML ব্যবহার করে আপনি—

* ওয়েব পেজ তৈরি করতে পারবেন।
* টেক্সট প্রদর্শন করতে পারবেন।
* ছবি যোগ করতে পারবেন।
* অন্য পেজে লিংক তৈরি করতে পারবেন।
* তালিকা (List) তৈরি করতে পারবেন।
* টেবিল তৈরি করতে পারবেন।
* ফর্ম (Form) তৈরি করতে পারবেন।
* Audio ও Video যুক্ত করতে পারবেন।
* সম্পূর্ণ ওয়েবসাইটের কাঠামো তৈরি করতে পারবেন।

## HTML কী করতে পারে না?

HTML একা নিচের কাজগুলো করতে পারে না—

* ওয়েব পেজকে সুন্দরভাবে ডিজাইন করতে পারে না (এর জন্য CSS ব্যবহার করা হয়)।
* Animation তৈরি করতে পারে না (CSS বা JavaScript প্রয়োজন)।
* User-এর সাথে Interaction পরিচালনা করতে পারে না (JavaScript প্রয়োজন)।
* Database পরিচালনা করতে পারে না।
* Server-side Processing করতে পারে না।

## বাস্তব উদাহরণ

ধরুন আপনি একটি বাড়ি তৈরি করছেন।

* HTML → বাড়ির কাঠামো (দেয়াল, দরজা, জানালা)
* CSS → বাড়ির রং, ডিজাইন ও সাজসজ্জা
* JavaScript → বাড়ির বৈদ্যুতিক ব্যবস্থা, অটোমেশন ও স্মার্ট ফিচার

অর্থাৎ—

**HTML = Structure**
**CSS = Design**
**JavaScript = Functionality**

## সারসংক্ষেপ

HTML হলো Web Development-এর সবচেয়ে গুরুত্বপূর্ণ এবং প্রথম প্রযুক্তি। এটি একটি ওয়েব পেজের সম্পূর্ণ কাঠামো তৈরি করে। HTML ছাড়া কোনো ওয়েবসাইট তৈরি করা সম্ভব নয়। আধুনিক Web Development-এ HTML, CSS এবং JavaScript একসাথে ব্যবহার করে একটি সম্পূর্ণ ওয়েবসাইট তৈরি করা হয়।






## 2. HyperText কী?

HyperText হলো এমন একটি Text বা Document, যার মধ্যে **Hyperlink (লিংক)** থাকে। এই লিংকের মাধ্যমে একটি Document থেকে অন্য একটি Document, Web Page, Website বা নির্দিষ্ট কোনো অংশে খুব সহজেই যাওয়া যায়।

সাধারণ Text শুধু পড়ার জন্য ব্যবহৃত হয়, কিন্তু **HyperText** ব্যবহারকারীকে এক জায়গা থেকে অন্য জায়গায় দ্রুত নিয়ে যেতে পারে। এই কারণেই এর নাম **HyperText**, অর্থাৎ এমন Text যা সাধারণ Text-এর চেয়ে বেশি ক্ষমতাসম্পন্ন।

Web Browser-এ আমরা যখন কোনো Link-এ ক্লিক করি এবং অন্য একটি Page-এ চলে যাই, তখন সেটি HyperText-এর মাধ্যমেই সম্ভব হয়।

## HyperText শব্দের অর্থ

* **Hyper** → সাধারণের চেয়ে বেশি বা উন্নত (Beyond Normal)
* **Text** → লেখা বা তথ্য

অর্থাৎ, **HyperText** হলো এমন লেখা, যা Link-এর মাধ্যমে অন্য তথ্য বা ডকুমেন্টের সাথে সংযুক্ত থাকে।

## HyperText-এর বৈশিষ্ট্য

1. এতে Hyperlink থাকে।
2. একটি Page থেকে অন্য Page-এ যাওয়া যায়।
3. একই Page-এর নির্দিষ্ট অংশে Jump করা যায়।
4. Website-গুলোর মধ্যে সংযোগ (Navigation) তৈরি করে।
5. ব্যবহারকারীর জন্য তথ্য খুঁজে পাওয়া সহজ করে।
6. World Wide Web (WWW)-এর মূল ভিত্তিগুলোর একটি।

## HyperText কীভাবে কাজ করে?

যখন একটি Web Page-এ কোনো Link যোগ করা হয়, তখন Browser সেই Link-টিকে শনাক্ত করে।

ব্যবহারকারী যদি Link-এ Click করে, তাহলে Browser—

* অন্য একটি Web Page খুলতে পারে।
* একই Page-এর নির্দিষ্ট অংশে যেতে পারে।
* অন্য কোনো Website-এ নিয়ে যেতে পারে।
* কোনো File Download করতে পারে।
* Email পাঠানোর জন্য Email Client খুলতে পারে।

এই পুরো প্রক্রিয়াটি HyperText-এর মাধ্যমে সম্পন্ন হয়।

## বাস্তব উদাহরণ

ধরুন আপনি একটি বই পড়ছেন।

সাধারণ বইয়ে যদি লেখা থাকে—

"বিস্তারিত জানতে ২৫ নম্বর পৃষ্ঠা দেখুন।"

তাহলে আপনাকে নিজেই ২৫ নম্বর পৃষ্ঠা খুঁজে বের করতে হবে।

কিন্তু একটি Website-এ যদি একই লেখার সাথে একটি Link থাকে, তাহলে সেই Link-এ Click করলেই Browser সরাসরি নির্দিষ্ট Page বা তথ্য খুলে দেয়।

এটাই HyperText-এর সবচেয়ে বড় সুবিধা।

## HTML-এ HyperText-এর উদাহরণ

```html
<a href="about.html">About Us</a>
```

এখানে—

* `<a>` হলো Anchor Tag।
* `href` Attribute-এর মাধ্যমে Link-এর ঠিকানা দেওয়া হয়।
* `About Us` হলো ব্যবহারকারী যে লেখাটি দেখতে পায়।
* Link-এ Click করলে Browser `about.html` Page-এ নিয়ে যাবে।

## HyperText-এর ব্যবহার

* Website-এর বিভিন্ন Page সংযুক্ত করা।
* অন্য Website-এ যাওয়া।
* একই Page-এর নির্দিষ্ট অংশে Jump করা।
* PDF, Image বা অন্য File Download করা।
* Email Link তৈরি করা।
* Navigation Menu তৈরি করা।

## HyperText-এর সুবিধা

* দ্রুত তথ্যে পৌঁছানো যায়।
* Website ব্যবহার করা সহজ হয়।
* Page-এর মধ্যে সহজে Navigation করা যায়।
* তথ্য একে অপরের সাথে সংযুক্ত রাখা যায়।
* ব্যবহারকারীর সময় ও পরিশ্রম কমে।

## সারসংক্ষেপ

HyperText হলো এমন একটি Text, যার মধ্যে Link থাকে। এই Link-এর মাধ্যমে ব্যবহারকারী একটি Page থেকে অন্য Page, একটি Website থেকে অন্য Website অথবা একই Page-এর নির্দিষ্ট অংশে সহজেই যেতে পারে। HTML-এর **HyperText** অংশটি এই Link-ভিত্তিক তথ্য সংযোগের ধারণাকেই বোঝায় এবং এটি World Wide Web-এর অন্যতম মৌলিক ভিত্তি।






## 3. Markup Language কী?

Markup Language হলো এমন একটি **Language**, যা **Tag (ট্যাগ)** ব্যবহার করে কোনো Document-এর **Structure (কাঠামো)**, **Meaning (অর্থ)** এবং **Content-এর বিন্যাস** নির্ধারণ করে। এটি কনটেন্ট কীভাবে সাজানো থাকবে এবং কোন অংশের কী ভূমিকা, তা Browser বা অন্য সফটওয়্যারকে বুঝতে সাহায্য করে।

Markup Language নিজে কোনো কাজ (Logic) সম্পাদন করে না, যেমন গণনা করা, সিদ্ধান্ত নেওয়া বা Loop চালানো। বরং এটি শুধু কনটেন্টকে **চিহ্নিত (Mark Up)** করে এবং তার গঠন নির্ধারণ করে।

HTML একটি **Markup Language**, কারণ এটি বিভিন্ন Tag ব্যবহার করে Web Page-এর কাঠামো তৈরি করে।

## Markup শব্দের অর্থ

**Markup** শব্দটি এসেছে **"Mark Up"** থেকে, যার অর্থ হলো **চিহ্নিত করা (Mark)** বা **ট্যাগের মাধ্যমে কোনো কনটেন্টকে নির্দিষ্ট পরিচয় দেওয়া**।

উদাহরণস্বরূপ—

* এটি একটি Heading।
* এটি একটি Paragraph।
* এটি একটি Image।
* এটি একটি Link।
* এটি একটি Table।

অর্থাৎ, Markup-এর কাজ হলো প্রতিটি Content-এর ধরন (Type) নির্ধারণ করা।

## Language শব্দের অর্থ

Language বলতে এমন একটি নিয়মভিত্তিক (Rule-based) পদ্ধতিকে বোঝায়, যার মাধ্যমে নির্দিষ্ট Syntax অনুসরণ করে তথ্য লেখা হয় এবং Browser বা Software তা বুঝতে পারে।

## Markup Language কীভাবে কাজ করে?

Markup Language-এ বিভিন্ন **Tag** ব্যবহার করে কনটেন্টকে ঘিরে (Wrap) দেওয়া হয়।

Browser যখন HTML File পড়ে, তখন সে প্রতিটি Tag-এর অর্থ বুঝে এবং সেই অনুযায়ী Web Page প্রদর্শন করে।

উদাহরণস্বরূপ—

* `<h1>` → বড় শিরোনাম
* `<p>` → অনুচ্ছেদ
* `<img>` → ছবি
* `<a>` → লিংক

Browser Tag-গুলো ব্যবহারকারীর সামনে দেখায় না; বরং Tag-এর নির্দেশনা অনুযায়ী কনটেন্ট প্রদর্শন করে।

## HTML-এ Markup-এর উদাহরণ

```html
<h1>Welcome to My Website</h1>

<p>This is my first HTML page.</p>
```

উপরের কোডে—

* `<h1>` Tag দ্বারা "Welcome to My Website" একটি প্রধান শিরোনাম হিসেবে চিহ্নিত হয়েছে।
* `<p>` Tag দ্বারা "This is my first HTML page." একটি Paragraph হিসেবে চিহ্নিত হয়েছে।

এখানে Tag-গুলো কনটেন্টকে **Mark Up** করেছে।

## Markup Language-এর বৈশিষ্ট্য

1. Tag ব্যবহার করে Content-এর ধরন নির্ধারণ করে।
2. Document-এর Structure তৈরি করে।
3. Browser-কে Content-এর অর্থ বুঝতে সাহায্য করে।
4. এটি Programming Language নয়।
5. Logic, Calculation বা Decision নেওয়ার কাজ করে না।
6. মানুষ এবং Browser—উভয়ের জন্য Document বোঝা সহজ করে।

## Markup Language-এর ব্যবহার

* Web Page-এর Structure তৈরি করা।
* Heading, Paragraph, Image, Table, Form ইত্যাদি নির্ধারণ করা।
* Content-কে সঠিকভাবে সংগঠিত করা।
* Browser-কে Document কীভাবে প্রদর্শন করতে হবে তা জানানো।
* Search Engine ও অন্যান্য Software-কে Content বুঝতে সাহায্য করা।

## Markup Language বনাম Programming Language

| Markup Language          | Programming Language                            |
| ------------------------ | ----------------------------------------------- |
| Structure তৈরি করে       | Logic ও Functionality তৈরি করে                  |
| Tag ব্যবহার করে          | Variables, Functions, Loops ইত্যাদি ব্যবহার করে |
| Calculation করতে পারে না | Calculation করতে পারে                           |
| Decision নিতে পারে না    | Decision নিতে পারে                              |
| HTML, XML উদাহরণ         | JavaScript, Python, Java, C++ উদাহরণ            |

## বাস্তব উদাহরণ

ধরুন, আপনি একটি বই প্রকাশ করছেন।

* **Markup Language** হলো সেই নির্দেশনা, যেখানে লেখা থাকে—"এটি শিরোনাম হবে", "এটি অনুচ্ছেদ হবে", "এখানে ছবি থাকবে"।
* **Programming Language** হলো সেই ব্যবস্থা, যা বইয়ের ডিজিটাল অ্যাপে Search, Bookmark, Login বা অন্যান্য কাজ পরিচালনা করে।

অর্থাৎ—

* **Markup Language** → কী আছে এবং কীভাবে সাজানো হবে।
* **Programming Language** → কী কাজ করবে এবং কীভাবে কাজ করবে।

## সারসংক্ষেপ

Markup Language হলো এমন একটি ভাষা, যা Tag ব্যবহার করে কোনো Document-এর Structure ও অর্থ নির্ধারণ করে। HTML একটি Markup Language, কারণ এটি বিভিন্ন Tag-এর মাধ্যমে Web Page-এর প্রতিটি অংশকে চিহ্নিত করে এবং Browser-কে জানায় কীভাবে সেই Page প্রদর্শন করতে হবে। এটি Programming Language নয়, বরং Web Development-এর ভিত্তি হিসেবে Web Page-এর কাঠামো তৈরি করার জন্য ব্যবহৃত হয়।






## 4. HTML এর কাজ কী?

HTML-এর প্রধান কাজ হলো **Web Page-এর Structure (কাঠামো) তৈরি করা**। এটি বিভিন্ন **Tag (ট্যাগ)** ব্যবহার করে Browser-কে জানায় কোন অংশটি Heading, কোনটি Paragraph, কোনটি Image, কোনটি Link, কোনটি Table বা Form।

HTML কোনো ওয়েবসাইটের ডিজাইন (Design) বা কার্যকারিতা (Functionality) তৈরি করে না। এটি শুধুমাত্র ওয়েব পেজের **Content** এবং **Structure** নির্ধারণ করে।

সহজ ভাষায়, HTML হলো একটি ওয়েবসাইটের **ভিত্তি (Foundation)** বা **কঙ্কাল (Skeleton)**। HTML ছাড়া কোনো Web Page-এর গঠন তৈরি করা সম্ভব নয়।

## HTML-এর প্রধান কাজ

### 1. Web Page-এর Structure তৈরি করা

HTML-এর সবচেয়ে গুরুত্বপূর্ণ কাজ হলো একটি Web Page-এর কাঠামো তৈরি করা।

উদাহরণস্বরূপ—

* Header
* Navigation Menu
* Main Content
* Sidebar
* Footer

এসব অংশ HTML-এর মাধ্যমেই তৈরি করা হয়।

### 2. Content প্রদর্শন করা

HTML ব্যবহার করে বিভিন্ন ধরনের তথ্য Browser-এ প্রদর্শন করা যায়।

যেমন—

* Heading
* Paragraph
* Text
* Quote
* Code
* List

### 3. Link তৈরি করা

HTML-এর মাধ্যমে একটি Page থেকে অন্য Page অথবা একটি Website থেকে অন্য Website-এ যাওয়ার জন্য Hyperlink তৈরি করা যায়।

উদাহরণ—

* Home Page
* About Page
* Contact Page
* External Website

### 4. Image যোগ করা

HTML-এর মাধ্যমে Web Page-এ ছবি যুক্ত করা যায়।

ছবির জন্য `<img>` Tag ব্যবহার করা হয়।

### 5. Audio ও Video যুক্ত করা

HTML ব্যবহার করে Browser-এর মধ্যেই Audio এবং Video চালানো যায়।

এর জন্য—

* `<audio>`
* `<video>`

Tag ব্যবহার করা হয়।

### 6. Table তৈরি করা

তথ্যকে সারি (Row) এবং কলাম (Column)-এ সাজানোর জন্য HTML Table ব্যবহার করা হয়।

যেমন—

* Student List
* Product List
* Employee Data
* Result Sheet

### 7. List তৈরি করা

HTML দিয়ে বিভিন্ন ধরনের তালিকা তৈরি করা যায়।

যেমন—

* Ordered List (Number)
* Unordered List (Bullet)
* Description List

### 8. Form তৈরি করা

ব্যবহারকারীর কাছ থেকে তথ্য নেওয়ার জন্য HTML Form ব্যবহার করা হয়।

যেমন—

* Login Form
* Registration Form
* Contact Form
* Search Box

### 9. Browser-কে Content-এর অর্থ বোঝানো

HTML Tag Browser-কে জানায় কোন Content কী ধরনের।

উদাহরণ—

* `<h1>` → প্রধান শিরোনাম
* `<p>` → Paragraph
* `<img>` → Image
* `<button>` → Button

Browser সেই অনুযায়ী Page প্রদর্শন করে।

### 10. Semantic Structure তৈরি করা

HTML5-এ Semantic Tag ব্যবহার করে Page-এর বিভিন্ন অংশকে অর্থপূর্ণভাবে ভাগ করা যায়।

যেমন—

* `<header>`
* `<nav>`
* `<main>`
* `<section>`
* `<article>`
* `<aside>`
* `<footer>`

এতে Browser, Search Engine এবং Developer—সবার জন্য Page বোঝা সহজ হয়।

## HTML কী কী তৈরি করতে পারে?

HTML ব্যবহার করে—

* সাধারণ Web Page
* Portfolio Website
* Blog
* News Website
* E-commerce Website-এর Structure
* School বা College Website
* Company Website
* Landing Page
* Documentation Page
* Web Application-এর Structure

তৈরি করা যায়।

## HTML কী করতে পারে না?

HTML একা নিচের কাজগুলো করতে পারে না—

* Web Page-কে সুন্দরভাবে ডিজাইন করতে পারে না।
* Animation তৈরি করতে পারে না।
* Button-এ Click করলে Logic চালাতে পারে না।
* Database-এর সাথে যোগাযোগ করতে পারে না।
* User Authentication করতে পারে না।
* Dynamic Data তৈরি করতে পারে না।

এসব কাজের জন্য CSS, JavaScript এবং Backend Technology ব্যবহার করা হয়।

## HTML, CSS এবং JavaScript-এর কাজ

| প্রযুক্তি  | প্রধান কাজ                                       |
| ---------- | ------------------------------------------------ |
| HTML       | Web Page-এর Structure তৈরি করে                   |
| CSS        | Web Page-এর Design ও Styling করে                 |
| JavaScript | Web Page-এ Functionality ও Interactivity যোগ করে |

এই তিনটি প্রযুক্তি একসাথে ব্যবহার করে একটি সম্পূর্ণ আধুনিক Website তৈরি করা হয়।

## বাস্তব উদাহরণ

ধরুন, আপনি একটি বাড়ি তৈরি করছেন।

* **HTML** → বাড়ির ভিত্তি, দেয়াল, দরজা, জানালা এবং কক্ষের কাঠামো তৈরি করে।
* **CSS** → বাড়ির রং, টাইলস, সাজসজ্জা এবং সৌন্দর্য বৃদ্ধি করে।
* **JavaScript** → দরজার অটোমেশন, লাইট নিয়ন্ত্রণ, স্মার্ট ডিভাইস এবং অন্যান্য কার্যকরী ব্যবস্থা পরিচালনা করে।

অর্থাৎ—

* **HTML** → কী থাকবে এবং কোথায় থাকবে।
* **CSS** → দেখতে কেমন হবে।
* **JavaScript** → কীভাবে কাজ করবে।

## সারসংক্ষেপ

HTML-এর মূল কাজ হলো একটি Web Page-এর **Structure** তৈরি করা এবং Browser-কে জানানো কোন অংশটি কী ধরনের Content। HTML ব্যবহার করে Heading, Paragraph, Image, Link, Table, List, Form, Audio, Video এবং অন্যান্য উপাদান তৈরি করা যায়। তবে HTML শুধুমাত্র কাঠামো তৈরি করে; Design-এর জন্য CSS এবং Functionality-এর জন্য JavaScript ব্যবহার করা হয়।






## 5. HTML Versions

HTML Versions বলতে HTML-এর বিভিন্ন **সংস্করণ (Version)** বোঝায়। Web Technology-এর উন্নয়নের সাথে সাথে HTML-এ নতুন নতুন Feature, Tag এবং API যুক্ত হয়েছে। তাই সময়ের প্রয়োজন অনুযায়ী HTML-এর একাধিক Version প্রকাশ করা হয়েছে।

প্রতিটি নতুন Version আগের Version-এর সীমাবদ্ধতা দূর করে আরও উন্নত সুবিধা প্রদান করেছে। বর্তমানে **HTML5** হলো সবচেয়ে আধুনিক এবং সর্বাধিক ব্যবহৃত Version।

## HTML Versions-এর ইতিহাস

| Version   | প্রকাশের বছর                   | প্রধান বৈশিষ্ট্য                                                                                                                                                    |
| --------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HTML 1.0  | 1993                           | HTML-এর প্রথম সংস্করণ। শুধুমাত্র মৌলিক Tag ব্যবহার করে সাধারণ Web Page তৈরি করা যেত।                                                                                |
| HTML 2.0  | 1995                           | HTML-এর প্রথম Official Standard। Form, Table-এর প্রাথমিক সমর্থন এবং আরও স্থিতিশীল Specification যুক্ত হয়।                                                          |
| HTML 3.2  | 1997                           | Table, Applet, Font Tag এবং আরও উন্নত Presentation Feature যোগ হয়।                                                                                                 |
| HTML 4.01 | 1999                           | CSS সমর্থন উন্নত করা হয়, Script ব্যবহার সহজ হয় এবং Semantic Structure-এর দিকে গুরুত্ব দেওয়া শুরু হয়।                                                            |
| XHTML 1.0 | 2000                           | HTML-কে XML-এর নিয়ম অনুযায়ী আরও Strict Syntax-এ লেখা শুরু হয়। প্রতিটি Tag সঠিকভাবে বন্ধ (Close) করতে হতো এবং ছোট হাতের (Lowercase) অক্ষর ব্যবহার করার নিয়ম ছিল। |
| HTML5     | 2014 (Official Recommendation) | Semantic Tag, Audio, Video, Canvas, SVG, Geolocation, Local Storage, Drag & Drop এবং অসংখ্য আধুনিক Web Feature যুক্ত হয়।                                           |

## প্রতিটি Version-এর সংক্ষিপ্ত পরিচয়

### HTML 1.0 (1993)

HTML-এর প্রথম Version।

এতে শুধুমাত্র মৌলিক উপাদান ছিল, যেমন—

* Heading
* Paragraph
* Link
* Basic Text Formatting

এটি খুবই সীমিত ক্ষমতাসম্পন্ন ছিল।

### HTML 2.0 (1995)

এটি HTML-এর প্রথম Official Standard।

নতুন কিছু সুবিধা যুক্ত হয়—

* Form
* উন্নত Link
* Input Field
* আরও নির্ভরযোগ্য Browser Support

### HTML 3.2 (1997)

এই Version-এ Web Page আরও আকর্ষণীয় করা সম্ভব হয়।

নতুন Feature—

* Table
* Font Tag
* Applet
* উন্নত Layout Support

### HTML 4.01 (1999)

দীর্ঘ সময় ধরে এটি সবচেয়ে জনপ্রিয় Version ছিল।

নতুন সুবিধা—

* CSS-এর ভালো সমর্থন
* JavaScript Integration
* Accessibility উন্নয়ন
* Internationalization Support

Presentation-এর পরিবর্তে Structure-এর উপর বেশি গুরুত্ব দেওয়া শুরু হয়।

### XHTML 1.0 (2000)

XHTML-এর পূর্ণরূপ হলো **Extensible HyperText Markup Language**।

এটি HTML এবং XML-এর সমন্বয়ে তৈরি।

XHTML-এ কিছু কঠোর নিয়ম ছিল—

* সব Tag অবশ্যই Close করতে হবে।
* সব Tag ছোট হাতের অক্ষরে লিখতে হবে।
* Attribute-এর মান সবসময় Quote-এর মধ্যে লিখতে হবে।
* Document অবশ্যই Well-Formed হতে হবে।

উদাহরণ—

```html id="j2m8c4"
<br />
<img src="photo.jpg" alt="Photo" />
```

### HTML5 (2014 - বর্তমান)

HTML5 হলো বর্তমান সময়ের Standard Version এবং আধুনিক Web Development-এর ভিত্তি।

HTML5-এ যুক্ত হয়েছে—

* Semantic Tag
* Audio Support
* Video Support
* Canvas Graphics
* SVG Graphics
* Local Storage
* Session Storage
* Geolocation API
* Drag and Drop API
* Web Storage
* Offline Support
* Responsive Web-এর জন্য উন্নত সুবিধা

HTML5-এর কিছু গুরুত্বপূর্ণ Semantic Tag—

* `<header>`
* `<nav>`
* `<main>`
* `<section>`
* `<article>`
* `<aside>`
* `<footer>`

## HTML5 কেন সবচেয়ে গুরুত্বপূর্ণ?

HTML5-এর মাধ্যমে—

* Plugin ছাড়াই Audio ও Video চালানো যায়।
* আরও পরিষ্কার ও অর্থবহ Structure তৈরি করা যায়।
* Mobile Device ভালোভাবে Support করে।
* আধুনিক Browser-এর সাথে সম্পূর্ণ সামঞ্জস্যপূর্ণ।
* Web Application তৈরি করা সহজ হয়েছে।
* Performance এবং User Experience উন্নত হয়েছে।

বর্তমানে নতুন Website বা Web Application তৈরির জন্য HTML5 ব্যবহার করাই Standard Practice।

## HTML Version-এর বিবর্তন

```text
HTML 1.0
     ↓
HTML 2.0
     ↓
HTML 3.2
     ↓
HTML 4.01
     ↓
XHTML 1.0
     ↓
HTML5 (Current Standard)
```

## বর্তমানে কোন Version ব্যবহার করা উচিত?

বর্তমানে **HTML5** ব্যবহার করা উচিত, কারণ—

* এটি Official Web Standard।
* সব আধুনিক Browser এটি সমর্থন করে।
* নতুন সব Feature এতে রয়েছে।
* Responsive Web Design-এর জন্য উপযোগী।
* CSS3 এবং JavaScript-এর সাথে সবচেয়ে ভালোভাবে কাজ করে।
* ভবিষ্যতের Web Development-এর জন্য এটি Standard Version।

## সারসংক্ষেপ

HTML-এর শুরু হয় **HTML 1.0** দিয়ে এবং ধাপে ধাপে উন্নত হতে হতে বর্তমান **HTML5**-এ পৌঁছেছে। প্রতিটি নতুন Version আগের তুলনায় আরও বেশি Feature, উন্নত Structure এবং ভালো Browser Support প্রদান করেছে। বর্তমানে Web Development-এর জন্য **HTML5**-ই সবচেয়ে আধুনিক, শক্তিশালী এবং সর্বাধিক ব্যবহৃত HTML Version।






## 6. HTML File Extension

HTML File Extension হলো একটি HTML ফাইলের **শেষ অংশ (Suffix)**, যা অপারেটিং সিস্টেম এবং Web Browser-কে জানায় যে এটি একটি HTML Document। File Extension দেখে Browser বুঝতে পারে কীভাবে ফাইলটি খুলতে এবং প্রদর্শন করতে হবে।

HTML ফাইলের সবচেয়ে প্রচলিত Extension হলো—

* `.html`
* `.htm`

বর্তমানে **`.html`** ব্যবহার করাই Standard এবং সবচেয়ে বেশি প্রচলিত।

## File Extension কী?

File Extension হলো কোনো ফাইলের নামের শেষে থাকা অংশ, যা একটি ডট (`.`)-এর পরে লেখা হয়।

উদাহরণ—

```text id="3h7f2a"
index.html
about.html
contact.html
style.css
script.js
image.png
```

এখানে—

* `.html` → HTML File
* `.css` → CSS File
* `.js` → JavaScript File
* `.png` → Image File

অর্থাৎ, Extension দেখে বোঝা যায় ফাইলটির ধরন (Type) কী।

## HTML File Extension

HTML-এর জন্য দুটি Extension ব্যবহৃত হয়—

### 1. `.html`

এটি HTML-এর Official এবং সর্বাধিক ব্যবহৃত Extension।

উদাহরণ—

```text id="8k5m1d"
index.html
home.html
about.html
contact.html
login.html
```

বর্তমানে নতুন সব Website এবং Web Project-এ `.html` ব্যবহার করা হয়।

### 2. `.htm`

`.htm` হলো HTML-এর পুরোনো Extension।

এটি মূলত পুরোনো **MS-DOS** এবং **Windows**-এর সেই সময় ব্যবহৃত হতো, যখন File Extension সর্বোচ্চ ৩ অক্ষরের হতে পারত। তাই `.html`-এর পরিবর্তে `.htm` ব্যবহার করা হতো।

উদাহরণ—

```text id="m9q4r8"
index.htm
home.htm
about.htm
```

বর্তমান Browser-গুলো `.htm` এবং `.html`—উভয়ই সমর্থন করে, তবে `.html` ব্যবহার করাই উত্তম।

## `.html` এবং `.htm`-এর মধ্যে পার্থক্য

| `.html`                          | `.htm`                               |
| -------------------------------- | ------------------------------------ |
| বর্তমান Standard Extension       | পুরোনো Extension                     |
| ৫ অক্ষরের Extension              | ৩ অক্ষরের Extension                  |
| বর্তমানে সবচেয়ে বেশি ব্যবহৃত    | বর্তমানে খুব কম ব্যবহৃত              |
| নতুন Project-এর জন্য Recommended | শুধুমাত্র পুরোনো Project-এ দেখা যায় |

কার্যকারিতার দিক থেকে Browser-এর কাছে দুটিই একই; পার্থক্য শুধুমাত্র নামের।

## HTML File কীভাবে তৈরি করবেন?

ধাপ ১: একটি Text Editor খুলুন।

যেমন—

* Visual Studio Code (VS Code)
* Notepad++
* Sublime Text
* Notepad

ধাপ ২: HTML Code লিখুন।

```html id="mx2v7p"
<!DOCTYPE html>
<html>
<head>
    <title>My First Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
</body>
</html>
```

ধাপ ৩: ফাইলটি `.html` Extension দিয়ে সংরক্ষণ করুন।

উদাহরণ—

```text id="0t6w9n"
index.html
```

ধাপ ৪: ফাইলটিতে Double Click করুন অথবা Browser-এ Open করুন।

Browser HTML Code পড়ে Web Page হিসেবে প্রদর্শন করবে।

## HTML File-এর সাধারণ Naming Convention

HTML ফাইলের নাম রাখার সময় কিছু ভালো অভ্যাস অনুসরণ করা উচিত—

* ছোট হাতের অক্ষর (lowercase) ব্যবহার করুন।
* ফাইলের নামে স্পেস ব্যবহার না করাই ভালো।
* একাধিক শব্দ হলে Hyphen (`-`) ব্যবহার করুন।
* নাম অর্থবহ (Meaningful) রাখুন।

ভালো উদাহরণ—

```text id="k8z1s4"
index.html
about.html
contact.html
login.html
user-profile.html
product-list.html
```

এড়িয়ে চলুন—

```text id="e5p2x7"
My Page.HTML
About Us.html
New File (1).html
```

## Website-এ `index.html` কেন গুরুত্বপূর্ণ?

বেশিরভাগ Web Server-এ `index.html` হলো **Default Home Page**।

যখন ব্যবহারকারী শুধুমাত্র একটি Website-এর Domain Address লিখে প্রবেশ করে, তখন Server স্বয়ংক্রিয়ভাবে `index.html` ফাইলটি খুঁজে Browser-এ প্রদর্শন করে।

উদাহরণ—

```text id="n4y8b6"
https://example.com/
```

যদি Root Folder-এ `index.html` থাকে, তাহলে সেটিই Home Page হিসেবে খুলবে।

## HTML File Extension-এর সুবিধা

* Browser সহজেই HTML File চিনতে পারে।
* Web Page হিসেবে সঠিকভাবে Render হয়।
* সকল আধুনিক Browser সমর্থন করে।
* Web Server সহজে Default Page শনাক্ত করতে পারে।
* Web Development-এর Standard অনুসরণ করা যায়।

## সারসংক্ষেপ

HTML File Extension হলো HTML Document-এর পরিচয় বহনকারী অংশ। HTML-এর জন্য `.html` এবং `.htm`—দুটি Extension থাকলেও বর্তমানে **`.html`**-ই Standard এবং সবচেয়ে বেশি ব্যবহৃত। নতুন Web Project তৈরি করার সময় সবসময় `.html` Extension ব্যবহার করা উচিত, কারণ এটি আধুনিক Browser, Web Server এবং Web Development-এর বর্তমান মানদণ্ডের সাথে সম্পূর্ণ সামঞ্জস্যপূর্ণ।






## 7. HTML Editor

HTML Editor হলো এমন একটি **Software** বা **Application**, যার মাধ্যমে HTML Code লেখা, সম্পাদনা (Edit), সংরক্ষণ (Save) এবং পরিচালনা (Manage) করা যায়।

সহজ ভাষায়, HTML Editor হলো এমন একটি টুল যেখানে আপনি HTML, CSS, JavaScript এবং অন্যান্য Web Development-এর Code লিখে Website তৈরি করতে পারেন।

যদিও HTML Code সাধারণ **Text Editor**-এও লেখা যায়, তবে একটি **Code Editor** ব্যবহার করলে কাজ অনেক সহজ, দ্রুত এবং কম ভুল হয়।

## HTML Editor কেন ব্যবহার করা হয়?

HTML Editor ব্যবহার করার প্রধান উদ্দেশ্য হলো সহজে এবং দক্ষতার সাথে Code লেখা ও পরিচালনা করা।

এটি ব্যবহার করে আপনি—

* HTML Code লিখতে পারবেন।
* Code সম্পাদনা (Edit) করতে পারবেন।
* File Save করতে পারবেন।
* Project পরিচালনা করতে পারবেন।
* Code-এর ভুল (Error) সহজে খুঁজে বের করতে পারবেন।
* দ্রুত এবং সুন্দরভাবে Coding করতে পারবেন।

## HTML Editor-এর প্রধান বৈশিষ্ট্য

একটি ভালো HTML Editor-এ সাধারণত নিচের সুবিধাগুলো থাকে—

### 1. Syntax Highlighting

Editor বিভিন্ন ধরনের Code-কে ভিন্ন ভিন্ন রঙে দেখায়।

যেমন—

* HTML Tag
* Attribute
* String
* Comment

এতে Code পড়া ও বোঝা সহজ হয়।

### 2. Auto Completion (IntelliSense)

Code লেখার সময় Editor স্বয়ংক্রিয়ভাবে Tag, Attribute বা Code Suggest করে।

উদাহরণ—

আপনি যদি লিখেন—

```text id="6v8m2p"
<di
```

তাহলে Editor Suggest করবে—

```text id="9q1t4k"
<div>
```

এতে Coding-এর গতি বাড়ে এবং ভুল কম হয়।

### 3. Auto Closing Tag

Opening Tag লিখলে অনেক Editor স্বয়ংক্রিয়ভাবে Closing Tag তৈরি করে।

উদাহরণ—

```html id="h7n3x5"
<p></p>
```

### 4. Error Detection

Editor অনেক সাধারণ ভুল (Syntax Error) আগে থেকেই শনাক্ত করে দেখিয়ে দেয়।

ফলে ভুল দ্রুত ঠিক করা যায়।

### 5. File Explorer

Project-এর সব File এবং Folder এক জায়গা থেকে দেখা ও পরিচালনা করা যায়।

### 6. Search and Replace

একটি শব্দ বা Code একসাথে পুরো Project-এ খুঁজে বের করা এবং প্রয়োজনে পরিবর্তন করা যায়।

### 7. Extensions

অনেক Editor-এ অতিরিক্ত Feature যোগ করার জন্য Extension বা Plugin ব্যবহার করা যায়।

যেমন—

* Live Server
* Prettier
* Auto Rename Tag
* Git Integration

## HTML Editor-এর প্রকারভেদ

### 1. Simple Text Editor

এগুলো শুধুমাত্র সাধারণ Text লেখার জন্য ব্যবহৃত হয়।

উদাহরণ—

* Notepad
* TextEdit

এগুলোতে Auto Completion বা Syntax Highlighting থাকে না।

### 2. Code Editor

এগুলো Programming এবং Web Development-এর জন্য তৈরি।

এতে অনেক আধুনিক সুবিধা থাকে।

উদাহরণ—

* Visual Studio Code (VS Code)
* Cursor
* Notepad++
* Sublime Text
* Vim
* Emacs

### 3. IDE (Integrated Development Environment)

IDE হলো এমন একটি উন্নত সফটওয়্যার, যেখানে Code Editor-এর পাশাপাশি Debugging, Build, Testing, Version Control ইত্যাদি সুবিধাও থাকে।

উদাহরণ—

* Visual Studio
* IntelliJ IDEA
* Eclipse
* NetBeans

HTML লেখা সম্ভব হলেও IDE সাধারণত বড় Software Project-এর জন্য বেশি ব্যবহৃত হয়।

## জনপ্রিয় HTML Editor

| Editor                       | বৈশিষ্ট্য                                                               |
| ---------------------------- | ----------------------------------------------------------------------- |
| Notepad                      | Windows-এর সাধারণ Text Editor                                           |
| Notepad++                    | হালকা, দ্রুত এবং Syntax Highlighting সমর্থন করে                         |
| Visual Studio Code (VS Code) | সবচেয়ে জনপ্রিয় Code Editor, Extension Support এবং IntelliSense রয়েছে |
| Cursor                       | AI-সহায়ক আধুনিক Code Editor                                            |
| Sublime Text                 | দ্রুত, হালকা এবং শক্তিশালী Code Editor                                  |
| Vim                          | Keyboard-ভিত্তিক উন্নত Editor                                           |
| Emacs                        | অত্যন্ত কাস্টমাইজযোগ্য Editor                                           |

## নতুনদের জন্য কোন HTML Editor সবচেয়ে ভালো?

নতুনদের জন্য **Visual Studio Code (VS Code)** সবচেয়ে ভালো পছন্দ।

কারণ—

* সম্পূর্ণ বিনামূল্যে (Free)
* ব্যবহার করা সহজ
* দ্রুত কাজ করে
* HTML, CSS এবং JavaScript-এর জন্য দারুণ Support
* হাজার হাজার Extension রয়েছে
* Auto Completion ও Syntax Highlighting সমর্থন করে
* Windows, Linux এবং macOS-এ চলে

## HTML Editor ব্যবহার করার ধাপ

### ধাপ ১

একটি HTML Editor Install করুন।

### ধাপ ২

একটি নতুন Folder তৈরি করুন।

### ধাপ ৩

`index.html` নামে একটি File তৈরি করুন।

### ধাপ ৪

HTML Code লিখুন।

```html id="d4w8n2"
<!DOCTYPE html>
<html>
<head>
    <title>My First HTML Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
</body>
</html>
```

### ধাপ ৫

File Save করুন।

### ধাপ ৬

Browser-এ File Open করে ফলাফল দেখুন।

## HTML Editor ব্যবহার করার সুবিধা

* দ্রুত Code লেখা যায়।
* ভুল কম হয়।
* Code পড়তে সহজ হয়।
* বড় Project পরিচালনা করা সহজ হয়।
* Debugging সহজ হয়।
* Productivity বৃদ্ধি পায়।
* HTML, CSS এবং JavaScript একসাথে লেখা যায়।

## HTML Editor বনাম Text Editor

| HTML/Code Editor               | সাধারণ Text Editor                          |
| ------------------------------ | ------------------------------------------- |
| Syntax Highlighting থাকে       | থাকে না                                     |
| Auto Completion থাকে           | থাকে না                                     |
| Error Detection থাকে           | থাকে না                                     |
| Extension ব্যবহার করা যায়     | যায় না                                     |
| বড় Project পরিচালনা সহজ       | কঠিন                                        |
| Web Development-এর জন্য উপযোগী | শুধুমাত্র সাধারণ লেখা সম্পাদনার জন্য উপযোগী |

## সারসংক্ষেপ

HTML Editor হলো এমন একটি সফটওয়্যার, যার মাধ্যমে HTML Code লেখা, সম্পাদনা এবং পরিচালনা করা হয়। যদিও সাধারণ Text Editor-এ HTML লেখা সম্ভব, তবে আধুনিক **Code Editor** ব্যবহার করলে Syntax Highlighting, Auto Completion, Error Detection এবং Extension-এর মতো সুবিধার কারণে কাজ অনেক সহজ, দ্রুত এবং নির্ভুল হয়। বর্তমানে Web Development শেখা ও কাজ করার জন্য **Visual Studio Code (VS Code)** সবচেয়ে জনপ্রিয় এবং নতুনদের জন্য সবচেয়ে বেশি সুপারিশকৃত HTML Editor।






## 8. HTML Browser

HTML Browser হলো এমন একটি **Software Application**, যা HTML File পড়ে (Read), বুঝে (Parse) এবং সেটিকে একটি সুন্দর **Web Page** হিসেবে ব্যবহারকারীর সামনে প্রদর্শন (Render) করে।

সহজ ভাষায়, HTML Browser হলো এমন একটি সফটওয়্যার যা HTML Code-কে মানুষের পড়ার উপযোগী Web Page-এ রূপান্তর করে।

Browser HTML Code সরাসরি দেখায় না। বরং HTML-এর Tag, CSS-এর Style এবং JavaScript-এর Code বিশ্লেষণ করে (Interpret) একটি সম্পূর্ণ Web Page তৈরি করে।

## Browser কী?

Browser (Web Browser) হলো একটি সফটওয়্যার, যার মাধ্যমে আমরা Website এবং Web Application ব্যবহার করতে পারি।

Browser-এর প্রধান কাজ হলো—

* HTML File পড়া।
* CSS File প্রয়োগ করা।
* JavaScript চালানো।
* Web Page প্রদর্শন করা।
* ব্যবহারকারীর Input গ্রহণ করা।
* Web Server-এর সাথে যোগাযোগ করা।

## HTML Browser কীভাবে কাজ করে?

যখন আপনি একটি HTML File Open করেন অথবা কোনো Website-এ প্রবেশ করেন, তখন Browser নিচের ধাপগুলো অনুসরণ করে।

### ধাপ ১: HTML File গ্রহণ করা

Browser প্রথমে HTML File পড়ে।

এটি হতে পারে—

* Local Computer থেকে
* Web Server থেকে
* Internet-এর মাধ্যমে

### ধাপ ২: Parsing (HTML বিশ্লেষণ)

Browser HTML Code-এর প্রতিটি Tag পড়ে এবং বুঝে।

যেমন—

```html id="b7k2m8"
<h1>Welcome</h1>
<p>Hello World</p>
```

Browser বুঝে—

* `<h1>` একটি Heading।
* `<p>` একটি Paragraph।

### ধাপ ৩: DOM (Document Object Model) তৈরি করা

HTML Parse করার পরে Browser একটি **DOM Tree** তৈরি করে।

DOM হলো HTML Document-এর একটি Object আকারের কাঠামো, যেখানে প্রতিটি HTML Element একটি Node হিসেবে থাকে।

উদাহরণ—

```text id="t9q4d1"
html
│
├── head
│
└── body
    │
    ├── h1
    │
    └── p
```

JavaScript এই DOM ব্যবহার করে Web Page পরিবর্তন করতে পারে।

### ধাপ ৪: CSS প্রয়োগ করা

যদি HTML-এর সাথে CSS যুক্ত থাকে, তাহলে Browser CSS File পড়ে এবং প্রতিটি Element-এর Style নির্ধারণ করে।

যেমন—

* রং (Color)
* আকার (Size)
* Font
* Margin
* Padding

### ধাপ ৫: Layout তৈরি করা

Browser নির্ধারণ করে—

* কোন Element কোথায় থাকবে।
* কত বড় হবে।
* কত দূরত্ব থাকবে।
* কীভাবে Screen-এ সাজানো হবে।

এটিকে **Layout** বা **Reflow** বলা হয়।

### ধাপ ৬: Rendering (আঁকা)

সবশেষে Browser Screen-এ Web Page আঁকে (Render করে)।

এখন ব্যবহারকারী সম্পূর্ণ Web Page দেখতে পারে।

## Browser Rendering Process

HTML থেকে Web Page প্রদর্শনের পুরো প্রক্রিয়াটি সংক্ষেপে—

```text id="n5v8r2"
HTML File
     │
     ▼
Parsing
     │
     ▼
DOM Tree
     │
     ▼
CSS Apply
     │
     ▼
Layout (Reflow)
     │
     ▼
Painting
     │
     ▼
Web Page Display
```

## জনপ্রিয় HTML Browser

বর্তমানে ব্যবহৃত কিছু জনপ্রিয় Browser—

| Browser         | নির্মাতা       |
| --------------- | -------------- |
| Google Chrome   | Google         |
| Microsoft Edge  | Microsoft      |
| Mozilla Firefox | Mozilla        |
| Safari          | Apple          |
| Opera           | Opera Software |
| Brave           | Brave Software |

সব Browser-ই HTML5, CSS3 এবং JavaScript সমর্থন করে, তবে কিছু Feature-এর বাস্তবায়নে সামান্য পার্থক্য থাকতে পারে।

## Browser-এর প্রধান কাজ

Browser-এর গুরুত্বপূর্ণ কাজগুলো হলো—

1. HTML Parse করা।
2. CSS Apply করা।
3. JavaScript Execute করা।
4. DOM তৈরি করা।
5. Web Page Render করা।
6. User Interaction পরিচালনা করা।
7. Cookie এবং Local Storage পরিচালনা করা।
8. Server-এর সাথে HTTP/HTTPS-এর মাধ্যমে যোগাযোগ করা।

## Browser কি HTML Code দেখায়?

না।

Browser HTML Code সরাসরি দেখায় না।

উদাহরণ—

HTML Code—

```html id="r3x7p1"
<h1>Hello</h1>
```

Browser-এ দেখা যাবে—

```text id="c6m9k4"
Hello
```

অর্থাৎ Browser Tag-গুলো লুকিয়ে রেখে শুধুমাত্র ফলাফল (Output) দেখায়।

## Browser ছাড়া কি HTML দেখা সম্ভব?

HTML File একটি সাধারণ Text File হওয়ায় এটি Notepad-এর মতো Text Editor-এ খোলা যায়। সেখানে HTML Code দেখা যাবে।

কিন্তু সেই Code-এর ফলাফল (Web Page) দেখতে হলে অবশ্যই একটি Browser প্রয়োজন।

## HTML Browser-এর সুবিধা

* HTML File সহজে প্রদর্শন করে।
* CSS এবং JavaScript সমর্থন করে।
* দ্রুত Web Page Render করে।
* নিরাপদ Browsing-এর জন্য বিভিন্ন Security Feature প্রদান করে।
* Audio, Video, Graphics এবং Animation সমর্থন করে।
* আধুনিক Web Application চালাতে সক্ষম।

## Browser বনাম HTML Editor

| HTML Browser                  | HTML Editor                        |
| ----------------------------- | ---------------------------------- |
| Web Page প্রদর্শন করে         | HTML Code লেখা ও সম্পাদনা করা হয়  |
| HTML Parse ও Render করে       | HTML Code তৈরি ও পরিবর্তন করা হয়  |
| Output দেখায়                 | Source Code দেখায়                 |
| উদাহরণ: Chrome, Edge, Firefox | উদাহরণ: VS Code, Cursor, Notepad++ |

## সারসংক্ষেপ

HTML Browser হলো এমন একটি সফটওয়্যার, যা HTML File পড়ে, Parsing করে, DOM তৈরি করে, CSS প্রয়োগ করে এবং JavaScript চালিয়ে একটি সম্পূর্ণ Web Page ব্যবহারকারীর সামনে প্রদর্শন করে। Browser ছাড়া HTML Code-এর প্রকৃত ফলাফল দেখা সম্ভব নয়। তাই Web Development-এ Browser একটি অত্যন্ত গুরুত্বপূর্ণ অংশ এবং এটি HTML, CSS ও JavaScript-এর মধ্যে সংযোগ স্থাপন করে একটি পূর্ণাঙ্গ Website প্রদর্শন করে।






## 9. HTML কীভাবে কাজ করে?

HTML কীভাবে কাজ করে তা বোঝার জন্য প্রথমে জানতে হবে যে **HTML নিজে কোনো Program চালায় না**। HTML-এর কাজ হলো একটি Web Page-এর **Structure (কাঠামো)** তৈরি করা এবং Browser-কে জানানো কোন অংশটি কী ধরনের Content।

যখন একজন ব্যবহারকারী কোনো Website খুলে, তখন Browser এবং Web Server একসাথে কাজ করে HTML File সংগ্রহ করে, সেটিকে বিশ্লেষণ (Parse) করে এবং শেষে একটি সুন্দর Web Page হিসেবে প্রদর্শন (Render) করে।

সহজভাবে বলতে গেলে—

> **HTML File → Browser পড়ে → HTML বিশ্লেষণ করে → CSS প্রয়োগ করে → JavaScript চালায় → Web Page প্রদর্শন করে।**

## HTML কাজ করার সম্পূর্ণ ধাপ

### ধাপ ১: ব্যবহারকারী Website Request করে

প্রথমে ব্যবহারকারী Browser-এর Address Bar-এ একটি Website-এর URL লিখে অথবা কোনো Link-এ Click করে।

উদাহরণ—

```text id="a1k9p3"
https://example.com
```

Browser তখন Website-এর জন্য Request পাঠায়।

### ধাপ ২: Browser Server-এ Request পাঠায়

Browser **HTTP** বা **HTTPS** Protocol ব্যবহার করে Web Server-এর কাছে Request পাঠায়।

উদাহরণ—

```text id="d8m4q2"
GET / HTTP/1.1
```

এটিকে **HTTP Request** বলা হয়।

### ধাপ ৩: Web Server HTML File পাঠায়

Server Request পাওয়ার পরে প্রয়োজনীয় HTML File খুঁজে Browser-এর কাছে পাঠায়।

উদাহরণ—

```text id="g7x5n8"
index.html
```

এই File-এর সাথে CSS, JavaScript, Image এবং অন্যান্য Resource-এর তথ্যও থাকতে পারে।

### ধাপ ৪: Browser HTML Parse করে

Browser HTML File-এর প্রতিটি Tag একে একে পড়ে এবং তার অর্থ বুঝতে চেষ্টা করে।

উদাহরণ—

```html id="u2r8c6"
<h1>Welcome</h1>

<p>Hello World</p>
```

Browser বুঝে—

* `<h1>` → এটি একটি প্রধান শিরোনাম।
* `<p>` → এটি একটি Paragraph।

এই বিশ্লেষণ করার প্রক্রিয়াকে **Parsing** বলা হয়।

### ধাপ ৫: Browser DOM Tree তৈরি করে

Parsing শেষ হলে Browser HTML Document-এর একটি **DOM (Document Object Model)** তৈরি করে।

DOM হলো HTML-এর একটি Tree Structure, যেখানে প্রতিটি HTML Element একটি Node হিসেবে থাকে।

উদাহরণ—

```text id="f4v7b1"
html
│
├── head
│
│   └── title
│
└── body
    │
    ├── h1
    │
    └── p
```

JavaScript এই DOM ব্যবহার করে Web Page পরিবর্তন করতে পারে।

### ধাপ ৬: Browser CSS File পড়ে

যদি HTML-এর সাথে CSS যুক্ত থাকে, তাহলে Browser CSS File Download করে।

উদাহরণ—

```html id="e6w3h9"
<link rel="stylesheet" href="style.css">
```

এরপর CSS Parse করে প্রতিটি Element-এর Style নির্ধারণ করে।

যেমন—

* Color
* Font
* Margin
* Padding
* Width
* Height

### ধাপ ৭: Browser Render Tree তৈরি করে

Browser HTML-এর DOM এবং CSS-এর Style একত্র করে একটি **Render Tree** তৈরি করে।

Render Tree-তে শুধুমাত্র Screen-এ প্রদর্শিত হওয়া Element-গুলো থাকে।

### ধাপ ৮: Layout (Reflow) গণনা করা

Browser নির্ধারণ করে—

* কোন Element কোথায় থাকবে।
* কত বড় হবে।
* কত দূরে থাকবে।
* Screen-এর কত অংশ ব্যবহার করবে।

এটিকে **Layout** বা **Reflow** বলা হয়।

### ধাপ ৯: Painting

Layout সম্পন্ন হলে Browser প্রতিটি Element Screen-এ আঁকে (Paint করে)।

যেমন—

* Text
* Image
* Background
* Border
* Shadow

সবকিছু Screen-এ দৃশ্যমান হয়।

### ধাপ ১০: JavaScript Execute করা

যদি HTML-এর সাথে JavaScript যুক্ত থাকে, Browser সেটি Execute করে।

উদাহরণ—

```html id="z5n2k7"
<script src="script.js"></script>
```

JavaScript ব্যবহার করে—

* Button Click
* Form Validation
* Animation
* API Call
* Dynamic Content

ইত্যাদি কাজ করা যায়।

### ধাপ ১১: সম্পূর্ণ Web Page প্রদর্শন

সবশেষে Browser একটি সম্পূর্ণ Web Page ব্যবহারকারীর সামনে প্রদর্শন করে।

ব্যবহারকারী এখন Page-এর সাথে Interaction করতে পারে।

## HTML কাজ করার সম্পূর্ণ Flow

```text id="m8q4t6"
User
   │
   ▼
Browser
   │
   ▼
HTTP Request
   │
   ▼
Web Server
   │
   ▼
HTML File
   │
   ▼
HTML Parsing
   │
   ▼
DOM Tree
   │
   ├─────────────┐
   ▼             │
CSS Parsing      │
   │             │
   ▼             │
CSSOM Tree       │
   └──────┬──────┘
          ▼
     Render Tree
          │
          ▼
Layout (Reflow)
          │
          ▼
Painting
          │
          ▼
JavaScript Execution
          │
          ▼
Web Page Display
```

## HTML, CSS এবং JavaScript কীভাবে একসাথে কাজ করে?

| প্রযুক্তি  | কাজ                                              |
| ---------- | ------------------------------------------------ |
| HTML       | Web Page-এর Structure তৈরি করে                   |
| CSS        | Web Page-এর Design ও Style নির্ধারণ করে          |
| JavaScript | Web Page-এ Functionality ও Interactivity যোগ করে |

তিনটি প্রযুক্তি একসাথে কাজ করে একটি পূর্ণাঙ্গ Website তৈরি করে।

## বাস্তব উদাহরণ

ধরুন আপনি একটি বাড়ি তৈরি করছেন।

* **HTML** → বাড়ির ভিত্তি, দেয়াল, দরজা ও কক্ষ তৈরি করে।
* **CSS** → বাড়ির রং, টাইলস, সাজসজ্জা ও সৌন্দর্য বৃদ্ধি করে।
* **JavaScript** → দরজা স্বয়ংক্রিয়ভাবে খোলা, লাইট নিয়ন্ত্রণ, নিরাপত্তা ব্যবস্থা ও অন্যান্য স্মার্ট ফিচার পরিচালনা করে।

অর্থাৎ—

* **HTML** → কী থাকবে।
* **CSS** → দেখতে কেমন হবে।
* **JavaScript** → কীভাবে কাজ করবে।

## HTML কী একাই Website তৈরি করতে পারে?

হ্যাঁ, HTML একাই একটি **Static Web Page** তৈরি করতে পারে।

তবে একটি আধুনিক Website তৈরির জন্য সাধারণত নিচের প্রযুক্তিগুলো একসাথে ব্যবহার করা হয়—

* HTML → Structure
* CSS → Design
* JavaScript → Functionality
* Backend Language → Server-side Logic
* Database → Data সংরক্ষণ

## সারসংক্ষেপ

HTML একটি Web Page-এর ভিত্তি তৈরি করে। ব্যবহারকারী যখন কোনো Website খুলে, তখন Browser Server-এর কাছ থেকে HTML File সংগ্রহ করে, সেটিকে Parse করে DOM তৈরি করে, CSS প্রয়োগ করে, Render Tree তৈরি করে, Layout গণনা করে, Page Paint করে এবং JavaScript চালিয়ে একটি সম্পূর্ণ Web Page প্রদর্শন করে। তাই HTML একা কাজ করে না; Browser, CSS, JavaScript এবং Web Server-এর সাথে সমন্বয় করে একটি পূর্ণাঙ্গ Website ব্যবহারকারীর সামনে উপস্থাপন করে।






## 10. Website তৈরিতে HTML এর ভূমিকা

HTML (HyperText Markup Language) হলো প্রতিটি Website-এর **ভিত্তি (Foundation)**। একটি Website তৈরির প্রথম ধাপ হলো HTML ব্যবহার করে তার **Structure (কাঠামো)** তৈরি করা। HTML ছাড়া কোনো Web Page-এর মূল গঠন তৈরি করা সম্ভব নয়।

যেমন একটি বাড়ি নির্মাণের আগে তার ভিত্তি, দেয়াল এবং কক্ষ তৈরি করা হয়, ঠিক তেমনি একটি Website তৈরির আগে HTML দিয়ে তার কাঠামো তৈরি করা হয়। এরপর CSS দিয়ে ডিজাইন এবং JavaScript দিয়ে বিভিন্ন কার্যকারিতা (Functionality) যোগ করা হয়।

সহজ ভাষায়—

* **HTML** → Website-এর কাঠামো (Structure)
* **CSS** → Website-এর ডিজাইন (Design)
* **JavaScript** → Website-এর কার্যকারিতা (Functionality)

## Website তৈরিতে HTML-এর প্রধান ভূমিকা

### ১. Website-এর Structure তৈরি করা

HTML-এর সবচেয়ে গুরুত্বপূর্ণ কাজ হলো একটি Website-এর কাঠামো তৈরি করা।

HTML-এর মাধ্যমে Website-এর বিভিন্ন অংশ নির্ধারণ করা হয়, যেমন—

* Header
* Navigation Menu
* Main Content
* Sidebar
* Footer

এই অংশগুলো HTML Tag ব্যবহার করে তৈরি করা হয়।

### ২. Content প্রদর্শন করা

Website-এর সব ধরনের Content HTML-এর মাধ্যমে Browser-এ প্রদর্শিত হয়।

যেমন—

* Heading
* Paragraph
* Image
* Video
* Audio
* Table
* List
* Button
* Link

HTML Browser-কে জানায় কোন Content কীভাবে প্রদর্শিত হবে।

### ৩. বিভিন্ন Web Page সংযুক্ত করা

HTML-এর `<a>` (Anchor) Tag ব্যবহার করে একটি Page-এর সাথে অন্য Page সংযুক্ত করা যায়।

উদাহরণ—

* Home → About
* About → Contact
* Contact → Services

এই Link-গুলোর মাধ্যমে ব্যবহারকারী সহজে Website-এর বিভিন্ন Page-এ যেতে পারে।

### ৪. Form তৈরি করা

Website-এ ব্যবহারকারীর কাছ থেকে তথ্য নেওয়ার জন্য HTML Form ব্যবহার করা হয়।

যেমন—

* Login Form
* Registration Form
* Contact Form
* Search Form
* Feedback Form

HTML Form-এর মাধ্যমে তথ্য সংগ্রহ করা হয়, আর Backend সেই তথ্য প্রক্রিয়াকরণ করে।

### ৫. Multimedia যুক্ত করা

HTML ব্যবহার করে Website-এ বিভিন্ন Multimedia যোগ করা যায়।

যেমন—

* Image
* Audio
* Video
* SVG Graphics
* Canvas Graphics

এতে Website আরও আকর্ষণীয় এবং ব্যবহারবান্ধব হয়।

### ৬. Semantic Structure তৈরি করা

HTML5-এর Semantic Tag ব্যবহার করে Website-এর প্রতিটি অংশকে অর্থপূর্ণভাবে ভাগ করা যায়।

গুরুত্বপূর্ণ Semantic Tag—

* `<header>`
* `<nav>`
* `<main>`
* `<section>`
* `<article>`
* `<aside>`
* `<footer>`

এতে Browser, Search Engine এবং Developer সহজে Website-এর Structure বুঝতে পারে।

### ৭. SEO (Search Engine Optimization)-এ সাহায্য করা

সঠিক HTML Structure ব্যবহার করলে Search Engine Website-এর Content আরও ভালোভাবে বুঝতে পারে।

উদাহরণ—

* Heading Tag (`<h1>`–`<h6>`)
* Semantic Tag
* Image-এর `alt` Attribute
* Title Tag
* Meta Tag

এসব SEO উন্নত করতে গুরুত্বপূর্ণ ভূমিকা রাখে।

### ৮. Accessibility উন্নত করা

HTML-এর সঠিক Tag ব্যবহার করলে Website প্রতিবন্ধী (Disabled) ব্যবহারকারীদের জন্যও সহজে ব্যবহারযোগ্য হয়।

উদাহরণ—

* `alt` Attribute
* Label Tag
* Semantic Element
* Form Label

এসব Screen Reader-কে Content বুঝতে সাহায্য করে।

### ৯. Responsive Website-এর ভিত্তি তৈরি করা

Responsive Design মূলত CSS-এর মাধ্যমে করা হলেও, একটি সঠিক HTML Structure Responsive Website তৈরির ভিত্তি হিসেবে কাজ করে।

পরিষ্কার ও অর্থবহ HTML Code বিভিন্ন Screen Size-এ Website মানিয়ে নিতে সাহায্য করে।

### ১০. অন্যান্য Web Technology-এর ভিত্তি তৈরি করা

HTML অন্যান্য Web Technology-এর সাথে একসাথে কাজ করে।

| প্রযুক্তি  | HTML-এর ভূমিকা                                          |
| ---------- | ------------------------------------------------------- |
| CSS        | HTML-এর Element-গুলোকে Style করে                        |
| JavaScript | HTML-এর Element-এ Functionality যোগ করে                 |
| Backend    | HTML Form থেকে Data গ্রহণ ও Process করে                 |
| Database   | HTML-এর মাধ্যমে প্রদর্শিত Data সংরক্ষণ ও পুনরুদ্ধার করে |

## একটি Website তৈরির ধাপ

একটি আধুনিক Website সাধারণত নিচের ধাপগুলো অনুসরণ করে তৈরি করা হয়—

```text id="d8q3m7"
পরিকল্পনা (Planning)
        │
        ▼
HTML দিয়ে Structure তৈরি
        │
        ▼
CSS দিয়ে Design
        │
        ▼
JavaScript দিয়ে Functionality
        │
        ▼
Backend Development
        │
        ▼
Database Integration
        │
        ▼
Testing
        │
        ▼
Deployment
        │
        ▼
Live Website
```

## HTML ছাড়া কি Website তৈরি করা সম্ভব?

সাধারণ Web Development-এ **না**।

কারণ Browser Web Page প্রদর্শনের জন্য HTML Structure-এর উপর নির্ভর করে। React, Angular, Vue-এর মতো আধুনিক Framework ব্যবহার করলেও শেষ পর্যন্ত Browser-এ HTML Element-ই Render হয়।

অর্থাৎ, Website যেকোনো প্রযুক্তি দিয়েই তৈরি হোক না কেন, Browser শেষ পর্যন্ত HTML-ই প্রদর্শন করে।

## বাস্তব উদাহরণ

ধরুন, আপনি একটি স্কুল তৈরি করছেন।

* **HTML** → ভবনের কাঠামো, শ্রেণিকক্ষ, দরজা ও জানালা তৈরি করে।
* **CSS** → ভবনের রং, সাজসজ্জা ও সৌন্দর্য বৃদ্ধি করে।
* **JavaScript** → স্বয়ংক্রিয় দরজা, ডিজিটাল ডিসপ্লে, উপস্থিতি ব্যবস্থা এবং অন্যান্য স্মার্ট ফিচার পরিচালনা করে।

অর্থাৎ—

* **HTML** → কী থাকবে।
* **CSS** → দেখতে কেমন হবে।
* **JavaScript** → কীভাবে কাজ করবে।

## Website তৈরিতে HTML-এর গুরুত্ব

* এটি Web Development-এর ভিত্তি।
* Website-এর সম্পূর্ণ কাঠামো তৈরি করে।
* Browser HTML ছাড়া Web Page প্রদর্শন করতে পারে না।
* CSS এবং JavaScript HTML-এর উপর নির্ভর করে কাজ করে।
* SEO এবং Accessibility উন্নত করতে সাহায্য করে।
* Responsive ও আধুনিক Website তৈরির ভিত্তি গড়ে তোলে।
* সব ধরনের Website ও Web Application-এ HTML ব্যবহার করা হয়।

## সারসংক্ষেপ

HTML হলো প্রতিটি Website-এর ভিত্তি। এটি Website-এর Structure তৈরি করে, Content সংগঠিত করে, বিভিন্ন Page-এর মধ্যে সংযোগ স্থাপন করে, Form ও Multimedia যুক্ত করে এবং Browser-কে জানায় কোন অংশ কীভাবে প্রদর্শন করতে হবে। CSS Website-কে সুন্দর করে এবং JavaScript Website-এ কার্যকারিতা যোগ করে, কিন্তু এই দুটিই HTML-এর উপর নির্ভরশীল। তাই Web Development শেখার প্রথম এবং সবচেয়ে গুরুত্বপূর্ণ প্রযুক্তি হলো HTML।






## 11. History of HTML

HTML (HyperText Markup Language)-এর ইতিহাস শুরু হয় **১৯৮৯ সালে**, যখন **Tim Berners-Lee** বিশ্বব্যাপী তথ্য সহজে আদান-প্রদানের জন্য একটি নতুন পদ্ধতির ধারণা দেন। তিনি এমন একটি ব্যবস্থা তৈরি করতে চেয়েছিলেন, যেখানে বিশ্বের যেকোনো স্থান থেকে মানুষ সহজে তথ্য পড়তে, শেয়ার করতে এবং একে অপরের সাথে সংযুক্ত হতে পারে।

এই ধারণা থেকেই **World Wide Web (WWW)** এবং HTML-এর জন্ম হয়। HTML-এর মাধ্যমে বিভিন্ন ডকুমেন্টকে **Hyperlink** ব্যবহার করে একে অপরের সাথে সংযুক্ত করা সম্ভব হয়, যা আজকের আধুনিক Web-এর ভিত্তি।

## HTML তৈরির পেছনের কারণ

১৯৮০-এর দশকের শেষ দিকে বিভিন্ন কম্পিউটারে সংরক্ষিত তথ্য একে অপরের সাথে সহজে সংযুক্ত করা যেত না।

তখন প্রয়োজন ছিল এমন একটি প্রযুক্তির, যা—

* বিভিন্ন কম্পিউটারের তথ্য সংযুক্ত করতে পারবে।
* সহজে পড়া ও শেয়ার করা যাবে।
* Internet-এর মাধ্যমে যেকোনো স্থান থেকে ব্যবহার করা যাবে।
* বিভিন্ন Document-এর মধ্যে Link তৈরি করতে পারবে।

এই সমস্যার সমাধানের জন্য HTML তৈরি করা হয়।

## HTML-এর জন্ম

১৯৮৯ সালে **Tim Berners-Lee** World Wide Web-এর ধারণা প্রকাশ করেন।

পরবর্তীতে **১৯৯০ সালে** তিনি HTML-এর প্রথম সংস্করণ তৈরি করেন এবং একই সাথে আরও কয়েকটি গুরুত্বপূর্ণ প্রযুক্তি তৈরি করেন—

* HTML (HyperText Markup Language)
* HTTP (HyperText Transfer Protocol)
* URL (Uniform Resource Locator)
* প্রথম Web Browser
* প্রথম Web Server

এই প্রযুক্তিগুলোর সমন্বয়েই আধুনিক Web-এর সূচনা হয়।

## প্রথম HTML Document

HTML-এর প্রথম Document ছিল খুবই সাধারণ।

এতে ছিল—

* Heading
* Paragraph
* Hyperlink

এবং কিছু মৌলিক Tag।

তখনকার Web Page-এ কোনো ছবি, ভিডিও, Animation বা আধুনিক ডিজাইন ছিল না।

## HTML-এর বিকাশ

HTML জনপ্রিয় হওয়ার সাথে সাথে নতুন নতুন Feature যুক্ত হতে থাকে।

প্রতিটি নতুন Version-এ আরও উন্নত সুবিধা যোগ করা হয়।

### HTML 1.0 (1993)

* HTML-এর প্রথম প্রকাশিত Version।
* শুধুমাত্র সাধারণ Web Page তৈরি করা যেত।
* খুব অল্প কিছু Tag ছিল।

### HTML 2.0 (1995)

* HTML-এর প্রথম Official Standard।
* Form এবং Input-এর সমর্থন যোগ হয়।
* বিভিন্ন Browser-এর মধ্যে সামঞ্জস্য (Compatibility) বৃদ্ধি পায়।

### HTML 3.2 (1997)

* Table যুক্ত হয়।
* Font Tag যুক্ত হয়।
* আরও উন্নত Layout তৈরি করা সম্ভব হয়।

### HTML 4.01 (1999)

* CSS-এর ব্যবহার আরও গুরুত্বপূর্ণ হয়ে ওঠে।
* JavaScript-এর সমর্থন উন্নত হয়।
* Accessibility এবং Internationalization উন্নত করা হয়।
* Structure এবং Presentation আলাদা করার ধারণা গুরুত্ব পায়।

### XHTML (2000)

HTML-কে XML-এর নিয়ম অনুযায়ী আরও কঠোর (Strict) Syntax-এ ব্যবহার করা শুরু হয়।

যেমন—

* সব Tag Close করতে হতো।
* Lowercase Tag ব্যবহার করতে হতো।
* Attribute-এর মান Quote-এর মধ্যে লিখতে হতো।

### HTML5 (2014)

HTML5 আধুনিক Web Development-এ একটি বড় পরিবর্তন নিয়ে আসে।

HTML5-এ যুক্ত হয়—

* Semantic Tag
* Audio
* Video
* Canvas
* SVG
* Local Storage
* Geolocation
* Drag and Drop
* Offline Support

বর্তমানে HTML5-ই সবচেয়ে বেশি ব্যবহৃত Version।

## HTML-এর বিবর্তনের টাইমলাইন

```text id="h2k7n4"
1989 ── HTML-এর ধারণা
        │
1990 ── HTML তৈরি
        │
1993 ── HTML 1.0
        │
1995 ── HTML 2.0
        │
1997 ── HTML 3.2
        │
1999 ── HTML 4.01
        │
2000 ── XHTML
        │
2014 ── HTML5
        │
বর্তমান ─ Living Standard
```

## HTML5 এবং Living Standard

বর্তমানে HTML একটি **Living Standard**।

এর অর্থ হলো—

HTML আর নির্দিষ্ট সময় পরপর নতুন Version (যেমন HTML6) হিসেবে প্রকাশ করা হয় না। বরং HTML5-কে ভিত্তি করে প্রয়োজন অনুযায়ী নিয়মিত নতুন Feature, উন্নতি এবং সংশোধন যোগ করা হয়।

এ কারণে বর্তমান Web Development-এ **HTML5**-ই Standard হিসেবে ব্যবহৃত হয়।

## HTML ইতিহাসের গুরুত্বপূর্ণ ঘটনা

| বছর     | ঘটনা                                                       |
| ------- | ---------------------------------------------------------- |
| 1989    | Tim Berners-Lee World Wide Web-এর ধারণা দেন।               |
| 1990    | HTML, HTTP, URL, প্রথম Browser এবং প্রথম Server তৈরি করেন। |
| 1993    | HTML 1.0 প্রকাশিত হয়।                                     |
| 1995    | HTML 2.0 Official Standard হয়।                            |
| 1997    | HTML 3.2 প্রকাশিত হয়।                                     |
| 1999    | HTML 4.01 প্রকাশিত হয়।                                    |
| 2000    | XHTML প্রকাশিত হয়।                                        |
| 2014    | HTML5 Official Recommendation হয়।                         |
| বর্তমান | HTML Living Standard হিসেবে নিয়মিত উন্নত হচ্ছে।           |

## HTML-এর ইতিহাস জানা কেন গুরুত্বপূর্ণ?

HTML-এর ইতিহাস জানলে—

* HTML কেন তৈরি হয়েছে তা বোঝা যায়।
* HTML-এর বিবর্তন সম্পর্কে ধারণা পাওয়া যায়।
* পুরোনো এবং নতুন Feature-এর পার্থক্য বোঝা যায়।
* আধুনিক Web Development-এর ভিত্তি সম্পর্কে পরিষ্কার ধারণা তৈরি হয়।
* HTML5 কেন Standard Version তা বোঝা সহজ হয়।

## বাস্তব উদাহরণ

ধরুন, একটি ছোট গ্রামের রাস্তা দিয়ে শুরু হয়েছে একটি যোগাযোগ ব্যবস্থা।

প্রথমে ছিল শুধু সরু পথ। পরে সেই পথ বড় রাস্তা হয়েছে, তারপর মহাসড়ক হয়েছে, এরপর Flyover, Expressway এবং Smart Traffic System যুক্ত হয়েছে।

HTML-এর ইতিহাসও ঠিক এমনই।

* HTML 1.0 → ছোট রাস্তা
* HTML 2.0 → বড় রাস্তা
* HTML 3.2 → আরও উন্নত রাস্তা
* HTML 4.01 → আধুনিক মহাসড়ক
* HTML5 → স্মার্ট, দ্রুত এবং আধুনিক যোগাযোগ ব্যবস্থা

অর্থাৎ, প্রতিটি Version আগের Version-এর তুলনায় আরও উন্নত হয়েছে।

## সারসংক্ষেপ

HTML-এর ইতিহাস শুরু হয় ১৯৮৯ সালে **Tim Berners-Lee**-এর World Wide Web-এর ধারণা থেকে। ১৯৯০ সালে HTML তৈরি হয় এবং এরপর HTML 1.0 থেকে HTML5 পর্যন্ত ধারাবাহিকভাবে উন্নত হয়েছে। বর্তমানে HTML একটি **Living Standard**, যা নিয়মিত উন্নত হচ্ছে এবং আধুনিক Web Development-এর সবচেয়ে গুরুত্বপূর্ণ ভিত্তি হিসেবে ব্যবহৃত হচ্ছে।






## 12. Frontend এর 3টি প্রধান প্রযুক্তি

Frontend Development-এর ৩টি প্রধান প্রযুক্তি হলো—

1. **HTML (HyperText Markup Language)**
2. **CSS (Cascading Style Sheets)**
3. **JavaScript (JS)**

এই তিনটি প্রযুক্তি একসাথে ব্যবহার করে একটি সম্পূর্ণ, সুন্দর এবং ইন্টারেক্টিভ (Interactive) Website তৈরি করা হয়।

সহজভাবে বলতে গেলে—

* **HTML** → Website-এর কাঠামো (Structure) তৈরি করে।
* **CSS** → Website-কে সুন্দর ও আকর্ষণীয় (Design & Styling) করে।
* **JavaScript** → Website-এ কার্যকারিতা (Functionality) ও ইন্টারঅ্যাকশন (Interactivity) যোগ করে।

## Frontend কী?

Frontend হলো Website-এর সেই অংশ, যা ব্যবহারকারী (User) সরাসরি Browser-এ দেখতে এবং ব্যবহার করতে পারে।

উদাহরণ—

* লেখা (Text)
* ছবি (Image)
* Button
* Menu
* Form
* Animation
* Video
* Icon

এসবই Frontend-এর অংশ।

## ১. HTML (HyperText Markup Language)

HTML হলো প্রতিটি Website-এর ভিত্তি (Foundation)।

এটি Website-এর **Structure** তৈরি করে এবং Browser-কে জানায় কোন অংশটি কী ধরনের Content।

HTML-এর মাধ্যমে তৈরি করা যায়—

* Heading
* Paragraph
* Image
* Link
* Table
* List
* Form
* Audio
* Video

উদাহরণ—

```html id="x4m7q9"
<h1>Welcome</h1>
<p>This is my first website.</p>
```

### HTML-এর কাজ

* Website-এর কাঠামো তৈরি করা।
* Content সাজানো।
* বিভিন্ন Page সংযুক্ত করা।
* Form তৈরি করা।
* Multimedia যুক্ত করা।

## ২. CSS (Cascading Style Sheets)

CSS-এর কাজ হলো HTML দিয়ে তৈরি Website-কে সুন্দরভাবে সাজানো (Styling)।

CSS ব্যবহার করে পরিবর্তন করা যায়—

* Text-এর রং
* Font
* Background
* Width
* Height
* Margin
* Padding
* Border
* Layout
* Animation

উদাহরণ—

```css id="r8k2w5"
h1 {
    color: blue;
    font-size: 40px;
}
```

### CSS-এর কাজ

* Design তৈরি করা।
* Responsive Layout তৈরি করা।
* Animation যোগ করা।
* Website-কে Professional দেখানো।

## ৩. JavaScript (JS)

JavaScript হলো Website-এর **Programming Language**।

এটি Website-এ Logic, Functionality এবং Interactivity যোগ করে।

JavaScript ব্যবহার করে—

* Button Click
* Form Validation
* Image Slider
* Calculator
* Game
* Dynamic Content
* API Call
* Popup

ইত্যাদি তৈরি করা যায়।

উদাহরণ—

```javascript id="p6n3h8"
alert("Hello World");
```

### JavaScript-এর কাজ

* User Interaction পরিচালনা করা।
* HTML পরিবর্তন করা।
* CSS পরিবর্তন করা।
* Dynamic Website তৈরি করা।
* Server-এর সাথে Data আদান-প্রদান করা।

## HTML, CSS এবং JavaScript কীভাবে একসাথে কাজ করে?

ধরুন একটি Website-এ একটি Button আছে।

### HTML

Button তৈরি করবে।

```html id="v1t5c7"
<button>Click Me</button>
```

### CSS

Button-এর রং, আকার এবং ডিজাইন নির্ধারণ করবে।

```css id="y9d4m2"
button {
    background: blue;
    color: white;
}
```

### JavaScript

Button-এ Click করলে কী হবে তা নির্ধারণ করবে।

```javascript id="k7b8q1"
button.onclick = function () {
    alert("Button Clicked!");
};
```

অর্থাৎ—

* HTML → Button তৈরি করেছে।
* CSS → Button সুন্দর করেছে।
* JavaScript → Button-কে কাজ করার ক্ষমতা দিয়েছে।

## তিনটি প্রযুক্তির তুলনা

| প্রযুক্তি  | প্রধান কাজ                            | এটি ছাড়া কী হবে?                                                   |
| ---------- | ------------------------------------- | ------------------------------------------------------------------- |
| HTML       | Structure তৈরি করে                    | Website-এর কাঠামো থাকবে না।                                         |
| CSS        | Design ও Styling করে                  | Website থাকবে, কিন্তু দেখতে সাধারণ ও অগোছালো হবে।                   |
| JavaScript | Functionality ও Interactivity যোগ করে | Website দেখা যাবে, কিন্তু ব্যবহারকারীর সাথে গতিশীলভাবে কাজ করবে না। |

## বাস্তব উদাহরণ

ধরুন, আপনি একটি গাড়ি তৈরি করছেন।

* **HTML** → গাড়ির বডি, দরজা, চাকা এবং আসনের কাঠামো তৈরি করে।
* **CSS** → গাড়ির রং, ডিজাইন এবং সৌন্দর্য বৃদ্ধি করে।
* **JavaScript** → ইঞ্জিন, ব্রেক, স্টিয়ারিং, লাইট এবং অন্যান্য কার্যকরী ব্যবস্থা পরিচালনা করে।

অর্থাৎ—

* **HTML** → কী থাকবে।
* **CSS** → দেখতে কেমন হবে।
* **JavaScript** → কীভাবে কাজ করবে।

## Frontend Development-এর Workflow

```text id="m5x9r4"
Planning
    │
    ▼
HTML (Structure)
    │
    ▼
CSS (Design)
    │
    ▼
JavaScript (Functionality)
    │
    ▼
Responsive Design
    │
    ▼
Testing
    │
    ▼
Final Website
```

## আধুনিক Frontend Development

বর্তমানে HTML, CSS এবং JavaScript-এর উপর ভিত্তি করে বিভিন্ন Framework ও Library তৈরি হয়েছে।

কিছু জনপ্রিয় উদাহরণ—

* React
* Angular
* Vue
* Svelte

তবে এসব শেখার আগে HTML, CSS এবং JavaScript ভালোভাবে শেখা অত্যন্ত গুরুত্বপূর্ণ।

## কেন এই তিনটি প্রযুক্তি আগে শিখতে হবে?

কারণ—

* সব Frontend Framework এই তিনটি প্রযুক্তির উপর ভিত্তি করে তৈরি।
* এগুলো ছাড়া আধুনিক Web Development বোঝা কঠিন।
* Website-এর Structure, Design এবং Functionality—সবকিছুর ভিত্তি এই তিনটি প্রযুক্তি।

## সারসংক্ষেপ

Frontend Development-এর তিনটি প্রধান প্রযুক্তি হলো **HTML**, **CSS** এবং **JavaScript**। HTML Website-এর কাঠামো তৈরি করে, CSS সেই কাঠামোকে সুন্দরভাবে সাজায় এবং JavaScript Website-এ কার্যকারিতা ও ইন্টারঅ্যাকশন যোগ করে। এই তিনটি প্রযুক্তি একসাথে কাজ করে একটি আধুনিক, আকর্ষণীয় এবং ব্যবহারবান্ধব Website তৈরি করে। তাই Web Development শেখার প্রথম ধাপ হলো এই তিনটি প্রযুক্তি ভালোভাবে আয়ত্ত করা।






## 13. HTML শেখার আগে যা জানা দরকার

HTML শেখা শুরু করার আগে কিছু মৌলিক বিষয় সম্পর্কে ধারণা থাকলে শেখার গতি বাড়ে এবং Web Development সহজে বোঝা যায়। তবে একটি গুরুত্বপূর্ণ বিষয় হলো—**HTML শেখার জন্য আগে Programming Language জানা বাধ্যতামূলক নয়।** HTML একেবারে শুরু থেকে শেখা যায়।

এই অধ্যায়ে এমন কিছু বিষয় আলোচনা করা হয়েছে, যা HTML শেখাকে আরও সহজ ও কার্যকর করে তুলবে।

## HTML শেখার জন্য কী কী জানা দরকার?

### ১. কম্পিউটারের মৌলিক ধারণা

প্রথমে কম্পিউটার সম্পর্কে কিছু সাধারণ ধারণা থাকা উচিত।

যেমন—

* Computer কী?
* Hardware ও Software কী?
* File ও Folder কী?
* Operating System কী?
* Keyboard ও Mouse ব্যবহার
* File Create, Rename, Copy, Move এবং Delete করা

এসব জানা থাকলে HTML File পরিচালনা করা সহজ হবে।

### ২. File Extension সম্পর্কে ধারণা

প্রতিটি ফাইলের একটি নির্দিষ্ট Extension থাকে।

উদাহরণ—

```text id="k2n8p5"
index.html
style.css
script.js
image.png
document.pdf
```

HTML File-এর Extension হলো `.html`।

### ৩. Text Editor বা Code Editor ব্যবহার

HTML Code লেখার জন্য একটি Editor ব্যবহার করতে হয়।

জনপ্রিয় Editor—

* Visual Studio Code (VS Code)
* Cursor
* Notepad++
* Sublime Text

একটি Editor-এ নতুন File তৈরি, Save করা এবং Folder খুলতে পারা জানা থাকলে সুবিধা হবে।

### ৪. Web Browser ব্যবহার

HTML File-এর ফলাফল (Output) দেখার জন্য Browser ব্যবহার করা হয়।

জনপ্রিয় Browser—

* Google Chrome
* Microsoft Edge
* Mozilla Firefox
* Safari
* Opera

Browser কীভাবে File Open করতে হয়, তা জানা থাকলে HTML শেখা সহজ হয়।

### ৫. Internet সম্পর্কে প্রাথমিক ধারণা

নিচের বিষয়গুলো সম্পর্কে সাধারণ ধারণা থাকলে ভালো হয়—

* Website কী?
* Web Page কী?
* URL কী?
* Domain কী?
* Web Browser কী?
* Search Engine কী?

এসব বিষয় HTML কোথায় এবং কীভাবে ব্যবহৃত হয়, তা বুঝতে সাহায্য করে।

### ৬. ইংরেজির মৌলিক জ্ঞান

HTML-এর Tag, Attribute এবং বেশিরভাগ Keyword ইংরেজিতে লেখা হয়।

উদাহরণ—

* `head`
* `body`
* `title`
* `button`
* `image`
* `table`

তাই সাধারণ ইংরেজি শব্দের অর্থ জানলে শেখা সহজ হয়।

### ৭. Typing দক্ষতা

HTML শেখার সময় অনেক Code লিখতে হয়।

তাই—

* Keyboard ব্যবহার
* দ্রুত Typing
* Special Character টাইপ করা

জানা থাকলে কাজের গতি বাড়ে।

### ৮. Folder Structure সম্পর্কে ধারণা

একটি Website-এ বিভিন্ন ধরনের File থাকে।

উদাহরণ—

```text id="v7m4d9"
My Website/
│
├── index.html
├── about.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── images/
    └── logo.png
```

Folder সংগঠিত করার অভ্যাস ভবিষ্যতে বড় Project পরিচালনা করতে সাহায্য করে।

### ৯. HTML Programming Language নয়—এটি বোঝা

অনেক নতুন শিক্ষার্থী মনে করেন HTML একটি Programming Language।

আসলে—

* HTML → Markup Language
* CSS → Style Sheet Language
* JavaScript → Programming Language

এই পার্থক্যটি শুরুতেই জানা গুরুত্বপূর্ণ।

### ১০. শেখার মানসিক প্রস্তুতি

HTML শেখার সময়—

* নিয়মিত অনুশীলন করুন।
* শুধু পড়বেন না, নিজে Code লিখুন।
* ভুল করতে ভয় পাবেন না।
* ছোট ছোট Project তৈরি করুন।
* প্রতিদিন কিছু সময় অনুশীলন করুন।

Web Development শেখার সবচেয়ে কার্যকর উপায় হলো **Practice**।

## HTML শেখার জন্য যা লাগবে

| প্রয়োজন                | কেন লাগবে?                                     |
| ----------------------- | ---------------------------------------------- |
| একটি Computer বা Laptop | HTML Code লেখা ও চালানোর জন্য                  |
| একটি Code Editor        | HTML File তৈরি ও সম্পাদনা করার জন্য            |
| একটি Web Browser        | Output দেখার জন্য                              |
| Keyboard                | Code টাইপ করার জন্য                            |
| Internet (ঐচ্ছিক)       | শেখার উপকরণ, Documentation ও উদাহরণ দেখার জন্য |

> **নোট:** HTML শেখার জন্য সবসময় Internet প্রয়োজন হয় না। HTML File Computer-এ Offline অবস্থায়ও তৈরি, সম্পাদনা এবং Browser-এ চালানো যায়।

## HTML শেখার আগে যা জানা বাধ্যতামূলক নয়

নিচের বিষয়গুলো না জানলেও HTML শেখা শুরু করা যায়—

* Programming Language
* JavaScript
* CSS
* Database
* Backend Development
* Data Structure
* Algorithm

এসব বিষয় HTML শেখার পরে ধীরে ধীরে শেখা যায়।

## HTML শেখার সঠিক ধাপ

```text id="r5q1x8"
Computer Basics
        │
        ▼
File & Folder
        │
        ▼
Code Editor
        │
        ▼
Web Browser
        │
        ▼
HTML Basics
        │
        ▼
HTML Elements
        │
        ▼
HTML Forms
        │
        ▼
CSS
        │
        ▼
JavaScript
        │
        ▼
Frontend Development
```

## নতুনদের জন্য কিছু পরামর্শ

* HTML-এর প্রতিটি Tag নিজে লিখে অনুশীলন করুন।
* Code Copy-Paste করার পরিবর্তে নিজে টাইপ করুন।
* প্রতিটি নতুন Topic-এর পরে একটি ছোট Project তৈরি করুন।
* Code লেখার সময় Indentation বজায় রাখুন।
* ভুল হলে Error Message পড়ে সমস্যার কারণ বোঝার চেষ্টা করুন।
* প্রতিদিন অন্তত ৩০–৬০ মিনিট অনুশীলন করুন।

## সারসংক্ষেপ

HTML শেখার আগে Programming জানা জরুরি নয়। তবে Computer-এর মৌলিক ব্যবহার, File ও Folder পরিচালনা, একটি Code Editor এবং একটি Web Browser ব্যবহার করতে জানা থাকলে শেখা অনেক সহজ হয়। পাশাপাশি নিয়মিত অনুশীলন, ধৈর্য এবং কৌতূহল HTML শেখার সবচেয়ে গুরুত্বপূর্ণ উপাদান। HTML ভালোভাবে আয়ত্ত করার পর CSS, JavaScript এবং অন্যান্য Web Development প্রযুক্তি শেখা অনেক সহজ হয়ে যায়।






## 14. Static vs Dynamic Website

Website-কে সাধারণত দুটি প্রধান ভাগে ভাগ করা হয়—

1. **Static Website**
2. **Dynamic Website**

দুই ধরনের Website-ই Browser-এ HTML হিসেবে প্রদর্শিত হয়, তবে **Content কীভাবে তৈরি হয় এবং পরিবর্তন হয়**—সেখানেই তাদের মূল পার্থক্য।

সহজভাবে বলতে গেলে—

* **Static Website** → সবার জন্য একই Content দেখায়।
* **Dynamic Website** → ব্যবহারকারী, সময় বা তথ্য অনুযায়ী Content পরিবর্তন হতে পারে।

## Static Website কী?

Static Website হলো এমন একটি Website, যেখানে প্রতিটি Web Page-এর Content আগে থেকেই HTML File-এ লেখা থাকে। ব্যবহারকারী যখন Website-টি খোলে, তখন Server সেই HTML File সরাসরি Browser-এ পাঠিয়ে দেয়।

অর্থাৎ, ব্যবহারকারী যতবারই Website খুলুক না কেন, একই Page-এর একই Content দেখতে পাবে (যদি Developer File পরিবর্তন না করেন)।

### Static Website-এর কাজ করার ধাপ

```text id="j8n4m2"
User
   │
   ▼
Browser
   │
   ▼
Web Server
   │
   ▼
HTML File
   │
   ▼
Browser
   │
   ▼
Web Page Display
```

### Static Website-এর বৈশিষ্ট্য

* Content স্থির (Fixed) থাকে।
* Database-এর প্রয়োজন হয় না।
* Server-side Programming সাধারণত লাগে না।
* দ্রুত Load হয়।
* তৈরি করা সহজ।
* রক্ষণাবেক্ষণ সহজ (ছোট Website-এর ক্ষেত্রে)।

### Static Website-এর উদাহরণ

* Portfolio Website
* Personal Resume Website
* Company Profile Website
* Landing Page
* Documentation Website
* Event Website

### Static Website-এর সুবিধা

* দ্রুত Load হয়।
* নিরাপত্তা (Security) তুলনামূলক ভালো।
* Hosting খরচ কম।
* তৈরি করা সহজ।
* ছোট Project-এর জন্য উপযুক্ত।

### Static Website-এর অসুবিধা

* Content পরিবর্তন করতে HTML File Edit করতে হয়।
* User অনুযায়ী আলাদা Content দেখানো যায় না।
* Login System তৈরি করা যায় না।
* Database ব্যবহার করা যায় না।
* বড় Website পরিচালনা কঠিন।

---

## Dynamic Website কী?

Dynamic Website হলো এমন একটি Website, যেখানে Page-এর Content প্রয়োজন অনুযায়ী পরিবর্তিত হয়।

Content তৈরি হতে পারে—

* ব্যবহারকারীর তথ্য অনুযায়ী।
* Database থেকে।
* সময় অনুযায়ী।
* Server-এর Response অনুযায়ী।
* API থেকে প্রাপ্ত তথ্য অনুযায়ী।

অর্থাৎ, একই Page ভিন্ন ভিন্ন ব্যবহারকারীর জন্য ভিন্ন তথ্য প্রদর্শন করতে পারে।

### Dynamic Website-এর কাজ করার ধাপ

```text id="v5k7p1"
User
   │
   ▼
Browser
   │
   ▼
Web Server
   │
   ▼
Backend Program
   │
   ▼
Database
   │
   ▼
HTML তৈরি
   │
   ▼
Browser
   │
   ▼
Web Page Display
```

### Dynamic Website-এর বৈশিষ্ট্য

* Content পরিবর্তনশীল (Dynamic)।
* Database ব্যবহার করা হয়।
* Server-side Programming থাকে।
* User অনুযায়ী আলাদা তথ্য দেখানো যায়।
* Login System তৈরি করা যায়।
* Data Create, Read, Update এবং Delete (CRUD) করা যায়।

### Dynamic Website-এর উদাহরণ

* Facebook
* YouTube
* Amazon
* Gmail
* Online Banking
* E-commerce Website
* Social Media Website
* News Portal
* Learning Management System (LMS)

### Dynamic Website-এর সুবিধা

* Content সহজে Update করা যায়।
* Database ব্যবহার করা যায়।
* User Account তৈরি করা যায়।
* Login ও Registration করা যায়।
* বড় Project সহজে পরিচালনা করা যায়।
* API-এর মাধ্যমে Data আদান-প্রদান করা যায়।

### Dynamic Website-এর অসুবিধা

* তৈরি করা তুলনামূলক জটিল।
* Backend Development প্রয়োজন।
* Database পরিচালনা করতে হয়।
* Hosting খরচ বেশি হতে পারে।
* Security-এর দিকে বেশি গুরুত্ব দিতে হয়।

---

## Static ও Dynamic Website-এর তুলনা

| বিষয়          | Static Website          | Dynamic Website                       |
| -------------- | ----------------------- | ------------------------------------- |
| Content        | স্থির (Fixed)           | পরিবর্তনশীল (Dynamic)                 |
| HTML           | আগে থেকেই তৈরি          | প্রয়োজনে তৈরি হতে পারে               |
| Database       | প্রয়োজন নেই            | প্রয়োজন হয়                          |
| Backend        | সাধারণত লাগে না         | প্রয়োজন হয়                          |
| Login System   | সাধারণত থাকে না         | থাকে                                  |
| Content Update | HTML File Edit করতে হয় | Admin Panel বা Database থেকে করা যায় |
| গতি (Speed)    | সাধারণত দ্রুত           | তুলনামূলক ধীর হতে পারে                |
| Development    | সহজ                     | জটিল                                  |
| ব্যবহার        | ছোট Website             | বড় Website ও Web Application         |

## বাস্তব উদাহরণ

ধরুন, একটি **Restaurant Menu** আছে।

### Static Website

মেনুটি কাগজে ছাপানো।

সব গ্রাহক একই Menu দেখবে।

Menu পরিবর্তন করতে হলে নতুন করে ছাপাতে হবে।

### Dynamic Website

Menu একটি Digital Screen-এ দেখানো হচ্ছে।

Restaurant চাইলে—

* নতুন Item যোগ করতে পারে।
* দাম পরিবর্তন করতে পারে।
* Special Offer দেখাতে পারে।
* সময় অনুযায়ী Breakfast বা Dinner Menu দেখাতে পারে।

অর্থাৎ Content স্বয়ংক্রিয়ভাবে পরিবর্তন করা যায়।

## Static Website-এ ব্যবহৃত প্রযুক্তি

* HTML
* CSS
* JavaScript (Client-side)

## Dynamic Website-এ ব্যবহৃত প্রযুক্তি

Frontend—

* HTML
* CSS
* JavaScript

Backend—

* Node.js
* PHP
* Python
* Java
* C#
* Ruby

Database—

* MySQL
* PostgreSQL
* MongoDB
* SQLite

## কোন Website কখন ব্যবহার করা উচিত?

### Static Website ব্যবহার করুন যখন—

* ছোট Website তৈরি করবেন।
* Content খুব কম পরিবর্তন হবে।
* দ্রুত Website দরকার।
* Portfolio বা Resume Website বানাবেন।
* Landing Page তৈরি করবেন।

### Dynamic Website ব্যবহার করুন যখন—

* User Login দরকার।
* Database লাগবে।
* Online Shopping Website বানাবেন।
* Blog বা News Website বানাবেন।
* Social Media বা Web Application তৈরি করবেন।

## গুরুত্বপূর্ণ বিষয়

অনেক আধুনিক Framework (যেমন React, Next.js, Astro) ব্যবহার করে এমন Website তৈরি করা যায় যেখানে কিছু Page Static এবং কিছু Page Dynamic হতে পারে। তাই বাস্তবে অনেক Website এই দুই পদ্ধতির সমন্বয় ব্যবহার করে।

## সারসংক্ষেপ

Static Website হলো এমন Website যেখানে Content আগে থেকেই HTML File-এ নির্ধারিত থাকে এবং সবার জন্য একই থাকে। Dynamic Website হলো এমন Website যেখানে Content ব্যবহারকারী, Database বা Server-এর তথ্য অনুযায়ী পরিবর্তিত হতে পারে। ছোট ও সাধারণ Website-এর জন্য Static Website উপযুক্ত, আর বড়, ইন্টারঅ্যাকটিভ এবং Data-নির্ভর Website-এর জন্য Dynamic Website সবচেয়ে উপযোগী।






## 15. HTML, CSS & JavaScript Relationship

HTML, CSS এবং JavaScript হলো Web Development-এর তিনটি মৌলিক প্রযুক্তি। এই তিনটি প্রযুক্তি একসাথে কাজ করে একটি সম্পূর্ণ, সুন্দর এবং ইন্টারেক্টিভ (Interactive) Website তৈরি করে।

প্রতিটি প্রযুক্তির আলাদা দায়িত্ব (Responsibility) রয়েছে, কিন্তু তারা একে অপরের পরিপূরক (Complementary)। একটি প্রযুক্তি একা একটি আধুনিক Website তৈরি করতে পারে না।

সহজভাবে বলতে গেলে—

* **HTML** → Website-এর কাঠামো (Structure) তৈরি করে।
* **CSS** → Website-এর ডিজাইন ও সৌন্দর্য (Style & Design) নির্ধারণ করে।
* **JavaScript** → Website-এ কার্যকারিতা (Functionality) ও ইন্টারঅ্যাকশন (Interactivity) যোগ করে।

## তিনটি প্রযুক্তির সম্পর্ক

```text id="k9m4p7"
              Website
                 │
     ┌───────────┼───────────┐
     │           │           │
     ▼           ▼           ▼
   HTML         CSS     JavaScript
Structure      Design   Functionality
```

অর্থাৎ, একটি Website তৈরিতে তিনটি প্রযুক্তিই একসাথে কাজ করে।

## HTML-এর ভূমিকা

HTML (HyperText Markup Language) Website-এর ভিত্তি।

এটি নির্ধারণ করে—

* কী কী Content থাকবে।
* কোনটি Heading হবে।
* কোনটি Paragraph হবে।
* কোথায় Image থাকবে।
* কোথায় Button থাকবে।
* কোথায় Form থাকবে।

উদাহরণ—

```html id="h7d2q5"
<h1>Welcome</h1>

<button>Click Me</button>
```

এখানে HTML শুধুমাত্র Element তৈরি করেছে।

## CSS-এর ভূমিকা

CSS (Cascading Style Sheets) HTML-এর Element-গুলোকে সুন্দরভাবে সাজায়।

CSS নির্ধারণ করে—

* Color
* Font
* Background
* Border
* Width
* Height
* Margin
* Padding
* Layout
* Animation

উদাহরণ—

```css id="n4x8r1"
h1 {
    color: blue;
}

button {
    background-color: green;
    color: white;
}
```

এখানে CSS HTML-এর Element-গুলোর চেহারা পরিবর্তন করেছে।

## JavaScript-এর ভূমিকা

JavaScript Website-এ Logic এবং Functionality যোগ করে।

JavaScript ব্যবহার করে—

* Button Click
* Form Validation
* Calculator
* Image Slider
* Animation Control
* API Call
* Dynamic Content
* User Interaction

ইত্যাদি করা যায়।

উদাহরণ—

```javascript id="w3p6k9"
document.querySelector("button").onclick = function () {
    alert("Welcome!");
};
```

এখানে Button-এ Click করলে একটি Message দেখানো হবে।

## তিনটি প্রযুক্তি একসাথে কীভাবে কাজ করে?

ধরুন, আপনি একটি Button তৈরি করতে চান।

### ধাপ ১: HTML

HTML Button তৈরি করবে।

```html id="c2v7m4"
<button id="btn">Click Me</button>
```

### ধাপ ২: CSS

CSS Button-টিকে সুন্দর করবে।

```css id="f8q1d6"
#btn {
    background-color: blue;
    color: white;
    padding: 10px 20px;
}
```

### ধাপ ৩: JavaScript

JavaScript Button-টিকে কাজ করার ক্ষমতা দেবে।

```javascript id="t5k9r2"
document.getElementById("btn").onclick = function () {
    alert("Button Clicked!");
};
```

ফলাফল—

* HTML → Button তৈরি করেছে।
* CSS → Button সুন্দর করেছে।
* JavaScript → Button-এ Click করার পর কাজ করিয়েছে।

## Browser-এ কী ঘটে?

যখন Browser একটি Website খোলে, তখন সাধারণত নিচের ধাপগুলো অনুসরণ করে—

```text id="m6b2x8"
HTML Load
     │
     ▼
DOM তৈরি
     │
     ▼
CSS Load
     │
     ▼
Style প্রয়োগ
     │
     ▼
JavaScript Execute
     │
     ▼
Interactive Web Page
```

এভাবে তিনটি প্রযুক্তি একসাথে Browser-এ কাজ করে।

## তিনটি প্রযুক্তির তুলনা

| প্রযুক্তি  | প্রধান কাজ            | উদাহরণ                       |
| ---------- | --------------------- | ---------------------------- |
| HTML       | Structure তৈরি করে    | Heading, Paragraph, Button   |
| CSS        | Design ও Styling করে  | Color, Font, Layout          |
| JavaScript | Functionality যোগ করে | Click Event, Form Validation |

## বাস্তব উদাহরণ

ধরুন, আপনি একটি **মানবদেহ** কল্পনা করছেন।

* **HTML** → মানুষের কঙ্কাল (Skeleton), যা পুরো শরীরের কাঠামো তৈরি করে।
* **CSS** → মানুষের ত্বক, পোশাক ও বাহ্যিক সৌন্দর্য, যা দেখতে আকর্ষণীয় করে।
* **JavaScript** → মানুষের মস্তিষ্ক ও স্নায়ুতন্ত্র, যা চিন্তা, সিদ্ধান্ত এবং শরীরের কার্যকলাপ নিয়ন্ত্রণ করে।

অর্থাৎ—

* কঙ্কাল ছাড়া শরীর দাঁড়াতে পারে না।
* ত্বক ও বাহ্যিক গঠন ছাড়া শরীর আকর্ষণীয় দেখায় না।
* মস্তিষ্ক ছাড়া শরীর সচলভাবে কাজ করতে পারে না।

ঠিক একইভাবে—

* HTML ছাড়া Website-এর কাঠামো নেই।
* CSS ছাড়া Website সুন্দর নয়।
* JavaScript ছাড়া Website ইন্টারঅ্যাকটিভ নয়।

## HTML, CSS এবং JavaScript কি আলাদা File-এ রাখা যায়?

হ্যাঁ। সাধারণত Professional Project-এ তিনটি আলাদা File ব্যবহার করা হয়।

```text id="p4w7n3"
project/
│
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── images/
```

এতে Code পরিচালনা, Debugging এবং Maintenance সহজ হয়।

## কেন এই তিনটি প্রযুক্তির সম্পর্ক বোঝা গুরুত্বপূর্ণ?

কারণ—

* আধুনিক Web Development-এর ভিত্তি এই তিনটি প্রযুক্তি।
* সব Frontend Framework (React, Angular, Vue ইত্যাদি) এই তিনটির উপর ভিত্তি করে তৈরি।
* Website-এর Structure, Design এবং Functionality আলাদা করে পরিচালনা করা যায়।
* Team Development-এ কাজ ভাগ করা সহজ হয়।
* Code আরও পরিষ্কার (Clean) এবং পুনঃব্যবহারযোগ্য (Reusable) হয়।

## সারসংক্ষেপ

HTML, CSS এবং JavaScript একে অপরের পরিপূরক প্রযুক্তি। HTML Website-এর কাঠামো তৈরি করে, CSS সেই কাঠামোকে সুন্দরভাবে উপস্থাপন করে এবং JavaScript Website-এ কার্যকারিতা ও ইন্টারঅ্যাকশন যোগ করে। Browser প্রথমে HTML পড়ে, তারপর CSS প্রয়োগ করে এবং শেষে JavaScript চালিয়ে একটি সম্পূর্ণ, সুন্দর ও ইন্টারঅ্যাকটিভ Website ব্যবহারকারীর সামনে প্রদর্শন করে। তাই আধুনিক Web Development-এ এই তিনটি প্রযুক্তিকে একসাথে শেখা এবং তাদের পারস্পরিক সম্পর্ক বোঝা অত্যন্ত গুরুত্বপূর্ণ।






## 16. Frontend vs Backend

Web Development মূলত দুটি প্রধান অংশে বিভক্ত—

1. **Frontend Development**
2. **Backend Development**

এই দুটি অংশ একসাথে কাজ করে একটি সম্পূর্ণ Website বা Web Application তৈরি করে।

সহজ ভাষায়—

* **Frontend** → ব্যবহারকারী যা **দেখে এবং ব্যবহার করে**।
* **Backend** → পর্দার আড়ালে (Behind the Scenes) যা **কাজ করে**।

উদাহরণ হিসেবে, আপনি যখন একটি Website-এ Login করেন—

* Login Form, Button এবং Page-এর Design হলো **Frontend**।
* Username ও Password যাচাই করা, Database থেকে তথ্য আনা এবং Login সফল করা হলো **Backend**।

## Frontend কী?

Frontend হলো Website-এর সেই অংশ, যা ব্যবহারকারী সরাসরি Browser-এ দেখতে এবং ব্যবহার করতে পারে।

এটি **Client-Side** নামেও পরিচিত, কারণ এর বেশিরভাগ কাজ ব্যবহারকারীর Browser-এ সম্পন্ন হয়।

### Frontend-এর কাজ

Frontend-এর মাধ্যমে তৈরি করা হয়—

* Web Page-এর Layout
* Navigation Menu
* Button
* Form
* Image
* Video
* Animation
* Responsive Design
* User Interface (UI)

অর্থাৎ, ব্যবহারকারী Website-এ যা কিছু দেখে বা Click করে, সবই Frontend-এর অংশ।

### Frontend-এর প্রধান প্রযুক্তি

| প্রযুক্তি  | কাজ                             |
| ---------- | ------------------------------- |
| HTML       | Website-এর Structure তৈরি করে   |
| CSS        | Website-এর Design ও Styling করে |
| JavaScript | Website-এ Functionality যোগ করে |

### Frontend Framework ও Library

HTML, CSS এবং JavaScript-এর উপর ভিত্তি করে তৈরি কিছু জনপ্রিয় Framework ও Library—

* React
* Angular
* Vue
* Svelte
* Next.js
* Nuxt

## Backend কী?

Backend হলো Website-এর সেই অংশ, যা ব্যবহারকারী সরাসরি দেখতে পায় না।

এটি **Server-Side** নামেও পরিচিত, কারণ এর কাজ Web Server-এ সম্পন্ন হয়।

Backend-এর প্রধান কাজ হলো—

* Business Logic পরিচালনা করা।
* Database-এর সাথে যোগাযোগ করা।
* User Authentication করা।
* Data Process করা।
* API তৈরি করা।
* Security নিশ্চিত করা।

### Backend-এর কাজ

Backend ব্যবহার করে—

* Login System
* Registration System
* Online Payment
* Order Processing
* Email পাঠানো
* File Upload
* Data সংরক্ষণ
* Report তৈরি

ইত্যাদি করা হয়।

### Backend-এর জনপ্রিয় Programming Language

* JavaScript (Node.js)
* Python
* PHP
* Java
* C#
* Go
* Ruby

### Backend Framework

| Language   | জনপ্রিয় Framework     |
| ---------- | ---------------------- |
| JavaScript | Express.js, NestJS     |
| Python     | Django, Flask, FastAPI |
| PHP        | Laravel                |
| Java       | Spring Boot            |
| C#         | ASP.NET Core           |
| Ruby       | Ruby on Rails          |

## Database-এর ভূমিকা

Backend সাধারণত Database-এর সাথে কাজ করে।

Database ব্যবহার করা হয়—

* User Information সংরক্ষণ করতে।
* Product Information রাখতে।
* Order সংরক্ষণ করতে।
* Message সংরক্ষণ করতে।
* Website-এর Data পরিচালনা করতে।

জনপ্রিয় Database—

* MySQL
* PostgreSQL
* MongoDB
* SQLite
* MariaDB

## Frontend এবং Backend কীভাবে একসাথে কাজ করে?

ধরুন, একজন ব্যবহারকারী একটি Login Form পূরণ করে।

### ধাপ ১

ব্যবহারকারী Browser-এ Username এবং Password লিখে Login Button-এ Click করে।

এটি Frontend-এর কাজ।

### ধাপ ২

Frontend Login-এর তথ্য Backend Server-এ পাঠায়।

### ধাপ ৩

Backend Database-এ গিয়ে Username এবং Password যাচাই করে।

### ধাপ ৪

যদি তথ্য সঠিক হয়—

* Backend সফল (Success) Response পাঠায়।

যদি ভুল হয়—

* Backend Error Response পাঠায়।

### ধাপ ৫

Frontend সেই Response অনুযায়ী ব্যবহারকারীকে ফলাফল দেখায়।

যেমন—

* Login Successful
* Invalid Password

## Frontend এবং Backend-এর Workflow

```text id="x7m3k5"
User
   │
   ▼
Frontend (Browser)
   │
   ▼
HTTP Request
   │
   ▼
Backend (Server)
   │
   ▼
Database
   │
   ▼
HTTP Response
   │
   ▼
Frontend
   │
   ▼
User
```

## Frontend বনাম Backend

| বিষয়                   | Frontend              | Backend                  |
| ----------------------- | --------------------- | ------------------------ |
| কোথায় চলে?             | Browser-এ             | Server-এ                 |
| ব্যবহারকারী দেখতে পায়? | হ্যাঁ                 | না                       |
| প্রধান কাজ              | UI ও User Interaction | Logic ও Data Processing  |
| Database ব্যবহার        | সরাসরি না             | হ্যাঁ                    |
| HTML ব্যবহার            | হ্যাঁ                 | HTML তৈরি বা পাঠাতে পারে |
| CSS ব্যবহার             | হ্যাঁ                 | না                       |
| JavaScript              | Browser-এ             | Node.js হলে Server-এও    |
| নিরাপত্তা               | সীমিত                 | খুব গুরুত্বপূর্ণ         |

## বাস্তব উদাহরণ

ধরুন, আপনি একটি Restaurant-এ খাবার অর্ডার করছেন।

### Frontend

* Menu Card
* টেবিল
* Waiter
* খাবারের ছবি

যা আপনি সরাসরি দেখতে পান।

### Backend

* Kitchen
* Chef
* খাবার রান্না
* Stock Management
* Bill তৈরি

যা আপনি দেখতে পান না, কিন্তু আপনার অর্ডার সম্পন্ন করার জন্য অত্যন্ত গুরুত্বপূর্ণ।

অর্থাৎ—

* Frontend → গ্রাহকের সামনে থাকা অংশ।
* Backend → ভেতরে কাজ করা অংশ।

## Frontend এবং Backend-এর সম্পর্ক

Frontend এবং Backend একে অপরের উপর নির্ভরশীল।

* Frontend User-এর কাছ থেকে তথ্য গ্রহণ করে।
* Backend সেই তথ্য Process করে।
* Backend ফলাফল Frontend-এ পাঠায়।
* Frontend ব্যবহারকারীকে ফলাফল দেখায়।

এই যোগাযোগ সাধারণত **HTTP/HTTPS** এবং **API (Application Programming Interface)**-এর মাধ্যমে হয়।

## Full Stack Development কী?

যে Developer Frontend এবং Backend—দুই অংশেই কাজ করতে পারেন, তাকে **Full Stack Developer** বলা হয়।

একজন Full Stack Developer সাধারণত জানেন—

* HTML
* CSS
* JavaScript
* Frontend Framework
* Backend Language
* Backend Framework
* Database
* API
* Git
* Deployment

## কোনটি আগে শেখা উচিত?

নতুনদের জন্য শেখার একটি ভালো ক্রম হলো—

```text id="n4p8q2"
Computer Basics
      │
      ▼
HTML
      │
      ▼
CSS
      │
      ▼
JavaScript
      │
      ▼
Frontend Development
      │
      ▼
Backend Development
      │
      ▼
Database
      │
      ▼
Full Stack Development
```

এই ক্রম অনুসরণ করলে প্রতিটি ধাপের ভিত্তি ভালোভাবে তৈরি হয়।

## সারসংক্ষেপ

Frontend হলো Website-এর দৃশ্যমান অংশ, যা ব্যবহারকারী Browser-এ দেখে এবং ব্যবহার করে। Backend হলো সেই অংশ, যা Server-এ থেকে Business Logic, Database, Authentication এবং Data Processing পরিচালনা করে। একটি আধুনিক Website বা Web Application তৈরি করতে Frontend এবং Backend একসাথে কাজ করে। Frontend ব্যবহারকারীর সাথে যোগাযোগ করে, আর Backend সেই অনুরোধ প্রক্রিয়াকরণ করে সঠিক ফলাফল ফিরিয়ে দেয়।






## 17. Server & Database

Server এবং Database হলো আধুনিক Web Development-এর দুটি অত্যন্ত গুরুত্বপূর্ণ অংশ। একটি Website বা Web Application শুধু HTML, CSS এবং JavaScript দিয়ে সম্পূর্ণ হয় না। ব্যবহারকারীর তথ্য সংরক্ষণ, Login System, Online Shopping, Payment, Message এবং অন্যান্য Dynamic Feature পরিচালনা করার জন্য Server এবং Database প্রয়োজন।

সহজ ভাষায়—

* **Server** → Website-এর কাজ পরিচালনা করে এবং Browser-এর অনুরোধ (Request) প্রক্রিয়া করে।
* **Database** → Website-এর তথ্য (Data) সংরক্ষণ করে।

এই দুটি একসাথে কাজ করে একটি Dynamic Website বা Web Application পরিচালনা করে।

## Server কী?

Server হলো একটি **Computer** অথবা **Software**, যা অন্যান্য Computer (Client)-এর অনুরোধ (Request) গ্রহণ করে এবং তার উত্তর (Response) প্রদান করে।

Web Development-এ Server-এর প্রধান কাজ হলো—

* Website Host করা।
* Browser-এর Request গ্রহণ করা।
* Backend Program চালানো।
* Database-এর সাথে যোগাযোগ করা।
* প্রয়োজনীয় Data Browser-এ পাঠানো।

সহজভাবে বলতে গেলে, Server হলো Website-এর **নিয়ন্ত্রণ কেন্দ্র (Control Center)**।

## Server কীভাবে কাজ করে?

যখন একজন ব্যবহারকারী Browser-এ একটি Website খুলে—

1. Browser Server-এ Request পাঠায়।
2. Server Request গ্রহণ করে।
3. প্রয়োজন হলে Database থেকে Data সংগ্রহ করে।
4. HTML, CSS, JavaScript বা JSON আকারে Response পাঠায়।
5. Browser সেই Response ব্যবহার করে Website প্রদর্শন করে।

## Server-এর কাজ করার ধাপ

```text id="s8m4k2"
User
   │
   ▼
Browser
   │
HTTP Request
   │
   ▼
Server
   │
   ▼
Backend Program
   │
   ▼
Database
   │
   ▼
HTTP Response
   │
   ▼
Browser
```

## Server-এর প্রধান কাজ

* Website Host করা।
* HTTP/HTTPS Request গ্রহণ করা।
* Backend Logic চালানো।
* Database থেকে Data আনা।
* File সংরক্ষণ ও পাঠানো।
* User Authentication করা।
* API পরিচালনা করা।
* Security নিশ্চিত করা।

## Server-এর উদাহরণ

জনপ্রিয় Web Server Software—

* Apache HTTP Server
* Nginx
* Microsoft IIS
* LiteSpeed

Cloud Server Provider—

* Amazon Web Services (AWS)
* Google Cloud
* Microsoft Azure
* DigitalOcean

## Database কী?

Database হলো এমন একটি সংগঠিত ব্যবস্থা (Organized System), যেখানে তথ্য নিরাপদভাবে সংরক্ষণ, পরিবর্তন এবং প্রয়োজন অনুযায়ী পুনরুদ্ধার (Retrieve) করা যায়।

Website-এর বিভিন্ন ধরনের তথ্য Database-এ সংরক্ষণ করা হয়।

যেমন—

* User Information
* Login Information
* Product Information
* Order History
* Message
* Payment Information
* Blog Post
* Comment

## Database কীভাবে কাজ করে?

ধরুন একজন ব্যবহারকারী Login করছে।

Backend—

1. Database-এ Username খুঁজে।
2. Password যাচাই করে।
3. ফলাফল Server-এ পাঠায়।
4. Server Browser-এ Response পাঠায়।

এভাবে Database তথ্য সংরক্ষণ এবং সরবরাহ করে।

## Database-এর প্রধান কাজ

* Data সংরক্ষণ করা।
* Data খুঁজে বের করা।
* Data পরিবর্তন করা।
* Data মুছে ফেলা।
* Data নিরাপদ রাখা।
* বড় পরিমাণ তথ্য পরিচালনা করা।

## Database-এর ধরন

### Relational Database (SQL)

এই ধরনের Database Table ব্যবহার করে Data সংরক্ষণ করে।

জনপ্রিয় উদাহরণ—

* MySQL
* PostgreSQL
* MariaDB
* SQLite
* Microsoft SQL Server

### Non-Relational Database (NoSQL)

এই ধরনের Database Document, Key-Value বা অন্যান্য Format-এ Data সংরক্ষণ করে।

জনপ্রিয় উদাহরণ—

* MongoDB
* Redis
* Cassandra
* Firebase Firestore

## Server এবং Database কীভাবে একসাথে কাজ করে?

ধরুন একজন ব্যবহারকারী একটি Online Shopping Website-এ Product Search করছে।

### ধাপ ১

ব্যবহারকারী Search Box-এ Product-এর নাম লিখে Search করে।

### ধাপ ২

Browser Search Request Server-এ পাঠায়।

### ধাপ ৩

Server Backend Program চালায়।

### ধাপ ৪

Backend Database-এ Product খুঁজে।

### ধাপ ৫

Database Product-এর তথ্য Server-এ পাঠায়।

### ধাপ ৬

Server Browser-এ Response পাঠায়।

### ধাপ ৭

Browser Search Result প্রদর্শন করে।

## Server ও Database-এর Workflow

```text id="f5x9n7"
User
   │
   ▼
Browser
   │
HTTP Request
   │
   ▼
Server
   │
   ▼
Backend Application
   │
   ▼
Database
   │
   ▼
Data
   │
   ▼
Server
   │
HTTP Response
   │
   ▼
Browser
```

## Server বনাম Database

| বিষয়                 | Server               | Database         |
| --------------------- | -------------------- | ---------------- |
| প্রধান কাজ            | Request Process করা  | Data সংরক্ষণ করা |
| Data সংরক্ষণ          | সাধারণত না           | হ্যাঁ            |
| Logic চালানো          | হ্যাঁ                | না               |
| User-এর Request গ্রহণ | হ্যাঁ                | না               |
| Data খুঁজে বের করা    | Database-এর সাহায্যে | হ্যাঁ            |
| Response পাঠানো       | হ্যাঁ                | না               |

## বাস্তব উদাহরণ

ধরুন, একটি **Library** কল্পনা করুন।

* **User** → বই পড়তে আসা ব্যক্তি।
* **Browser** → Library-এর Reception Desk।
* **Server** → Librarian।
* **Database** → Library-এর Book Shelf।

যখন একজন পাঠক একটি বই চায়—

1. Reception Librarian-কে জানায়।
2. Librarian Book Shelf থেকে বই খুঁজে বের করে।
3. বইটি পাঠকের হাতে দেয়।

এখানে—

* Librarian = Server
* Book Shelf = Database

Server Database-এর সাহায্যে তথ্য এনে ব্যবহারকারীর কাছে পৌঁছে দেয়।

## Server ও Database কি সব Website-এ লাগে?

**Static Website**

সাধারণত প্রয়োজন হয় না।

উদাহরণ—

* Portfolio Website
* Landing Page
* Resume Website

**Dynamic Website**

অবশ্যই প্রয়োজন হয়।

উদাহরণ—

* Facebook
* YouTube
* E-commerce Website
* Online Banking
* School Management System

## Web Development-এ Server ও Database-এর গুরুত্ব

* User Data সংরক্ষণ করা।
* Login System তৈরি করা।
* Online Payment পরিচালনা করা।
* বড় Website পরিচালনা করা।
* API তৈরি করা।
* Data নিরাপদ রাখা।
* Dynamic Content প্রদর্শন করা।
* Web Application পরিচালনা করা।

## HTML, Server এবং Database-এর সম্পর্ক

```text id="t2k6m8"
User
   │
   ▼
Browser
   │
   ▼
HTML + CSS + JavaScript
   │
HTTP Request
   │
   ▼
Server
   │
   ▼
Backend
   │
   ▼
Database
   │
   ▼
Response
   │
   ▼
Browser
```

এখানে—

* **HTML** → ব্যবহারকারীর সামনে Interface তৈরি করে।
* **Server** → অনুরোধ (Request) প্রক্রিয়াকরণ করে।
* **Database** → তথ্য সংরক্ষণ ও সরবরাহ করে।

## সারসংক্ষেপ

Server হলো এমন একটি ব্যবস্থা, যা Browser-এর Request গ্রহণ করে, Backend Logic চালায় এবং প্রয়োজনে Database থেকে তথ্য এনে Response পাঠায়। Database হলো এমন একটি সংগঠিত তথ্যভান্ডার, যেখানে Website-এর সব গুরুত্বপূর্ণ Data সংরক্ষিত থাকে। আধুনিক Dynamic Website এবং Web Application-এ Server ও Database একসাথে কাজ করে ব্যবহারকারীর জন্য দ্রুত, নিরাপদ এবং কার্যকর সেবা প্রদান করে।






## 18. Next Learning Steps

HTML Basics সম্পন্ন করার পর পরবর্তী ধাপ হলো HTML-এর ব্যবহারিক (Practical) বিষয়গুলো শেখা। এখন পর্যন্ত আপনি HTML কী, কেন ব্যবহার করা হয়, কীভাবে কাজ করে এবং Web Development-এ এর ভূমিকা সম্পর্কে জেনেছেন। এবার HTML দিয়ে বাস্তবে Web Page তৈরি করার জন্য প্রয়োজনীয় বিষয়গুলো শেখার সময়।

## কেন Next Learning Steps গুরুত্বপূর্ণ?

HTML Basics আপনাকে তাত্ত্বিক (Theory) ভিত্তি দিয়েছে। কিন্তু একজন Web Developer হওয়ার জন্য শুধু তত্ত্ব জানলেই হবে না, HTML-এর Tag, Element, Attribute এবং অন্যান্য Feature ব্যবহার করে বাস্তবে Web Page তৈরি করতে জানতে হবে।

এই অধ্যায়ে HTML শেখার পরবর্তী ধাপগুলো একটি সঠিক ক্রমে (Learning Roadmap) দেওয়া হয়েছে।

## HTML শেখার পরবর্তী ধাপ

```text id="m7q4k2"
HTML Basics
      │
      ▼
HTML Document Structure
      │
      ▼
HTML Elements
      │
      ▼
HTML Tags
      │
      ▼
HTML Attributes
      │
      ▼
HTML Headings
      │
      ▼
HTML Paragraphs
      │
      ▼
HTML Text Formatting
      │
      ▼
HTML Links
      │
      ▼
HTML Images
      │
      ▼
HTML Lists
      │
      ▼
HTML Tables
      │
      ▼
HTML Forms
      │
      ▼
HTML Semantic Elements
      │
      ▼
HTML Multimedia
      │
      ▼
HTML APIs
      │
      ▼
Mini Projects
      │
      ▼
CSS
      │
      ▼
JavaScript
      │
      ▼
Frontend Framework
```

## ধাপ ১: HTML Document Structure

প্রথমে একটি HTML Document-এর সম্পূর্ণ গঠন শিখতে হবে।

যেমন—

* `<!DOCTYPE html>`
* `<html>`
* `<head>`
* `<title>`
* `<body>`

এটি HTML-এর সবচেয়ে গুরুত্বপূর্ণ ভিত্তি।

## ধাপ ২: HTML Elements

HTML Element কী, কীভাবে তৈরি হয় এবং কীভাবে কাজ করে—এসব শিখতে হবে।

এছাড়াও জানতে হবে—

* Container Element
* Empty Element
* Nested Element

## ধাপ ৩: HTML Tags

HTML-এর বিভিন্ন Tag সম্পর্কে বিস্তারিত জানতে হবে।

যেমন—

* Heading Tag
* Paragraph Tag
* Link Tag
* Image Tag
* List Tag
* Table Tag
* Form Tag

## ধাপ ৪: HTML Attributes

Tag-এর অতিরিক্ত তথ্য কীভাবে দেওয়া হয়, তা শিখতে হবে।

গুরুত্বপূর্ণ Attribute—

* `id`
* `class`
* `href`
* `src`
* `alt`
* `title`
* `style`

## ধাপ ৫: Text Content

এরপর Text সম্পর্কিত বিষয়গুলো শিখুন।

* Headings
* Paragraphs
* Line Break
* Horizontal Rule
* Comments
* Text Formatting

## ধাপ ৬: Links ও Navigation

শিখুন—

* Hyperlink
* Relative Link
* Absolute Link
* Bookmark Link
* Email Link
* Telephone Link

## ধাপ ৭: Images

শিখুন—

* Image যোগ করা
* Image Path
* `alt` Attribute
* Width ও Height
* Responsive Image

## ধাপ ৮: Lists

তিন ধরনের List শিখুন—

* Ordered List (`<ol>`)
* Unordered List (`<ul>`)
* Description List (`<dl>`)

## ধাপ ৯: Tables

Table তৈরি করা শিখুন।

যেমন—

* Row
* Column
* Header
* Cell
* `rowspan`
* `colspan`

## ধাপ ১০: Forms

HTML-এর অন্যতম গুরুত্বপূর্ণ বিষয়।

শিখুন—

* Form
* Input
* Label
* Button
* Select
* Textarea
* Checkbox
* Radio Button
* Validation

## ধাপ ১১: Semantic HTML

HTML5-এর Semantic Tag শিখুন।

যেমন—

* `<header>`
* `<nav>`
* `<main>`
* `<section>`
* `<article>`
* `<aside>`
* `<footer>`

## ধাপ ১২: Multimedia

শিখুন—

* Audio
* Video
* Iframe
* SVG
* Canvas

## ধাপ ১৩: HTML APIs

প্রাথমিকভাবে পরিচিত হোন—

* Geolocation API
* Drag and Drop API
* Web Storage
* Web Workers

## ধাপ ১৪: Mini Projects

শুধু Theory নয়, Project তৈরি করুন।

উদাহরণ—

* Personal Portfolio
* Resume Website
* Restaurant Menu
* Registration Form
* Login Form
* Product Card
* Landing Page

## HTML শেষ করার পর কী শিখবেন?

HTML ভালোভাবে শেষ করার পরে নিচের ক্রম অনুসরণ করা উচিত—

```text id="x8n5p3"
HTML
   │
   ▼
CSS
   │
   ▼
Responsive Web Design
   │
   ▼
JavaScript
   │
   ▼
DOM Manipulation
   │
   ▼
Git & GitHub
   │
   ▼
React
   │
   ▼
Backend Development
   │
   ▼
Database
   │
   ▼
Full Stack Development
```

## শেখার সময় যে অভ্যাসগুলো গড়ে তুলবেন

* প্রতিটি নতুন Tag নিজে লিখে অনুশীলন করুন।
* Code Copy-Paste করার পরিবর্তে নিজে টাইপ করুন।
* প্রতিদিন অন্তত একটি ছোট HTML Page তৈরি করুন।
* প্রতিটি Topic শেষ করে একটি Mini Project করুন।
* Code পরিষ্কার (Clean) এবং সঠিকভাবে Indent করুন।
* Browser-এর **Developer Tools (Inspect)** ব্যবহার করে HTML Structure দেখার অভ্যাস করুন।
* HTML-এর **Official Documentation** পড়ার অভ্যাস গড়ে তুলুন।

## HTML শেখার লক্ষ্য

HTML শেখার শেষে আপনার সক্ষম হওয়া উচিত—

* সম্পূর্ণ HTML Document তৈরি করা।
* বিভিন্ন HTML Tag সঠিকভাবে ব্যবহার করা।
* Table ও Form তৈরি করা।
* Semantic HTML ব্যবহার করা।
* একাধিক Page নিয়ে একটি Static Website তৈরি করা।
* CSS এবং JavaScript শেখার জন্য প্রস্তুত হওয়া।

## সারসংক্ষেপ

HTML Basics শেষ করার পর HTML-এর ব্যবহারিক বিষয়গুলো ধাপে ধাপে শেখা উচিত। প্রথমে Document Structure, তারপর Elements, Tags, Attributes, Text, Links, Images, Lists, Tables, Forms, Semantic HTML এবং Multimedia শিখে নিয়মিত Project তৈরি করলে HTML-এর উপর শক্ত ভিত্তি তৈরি হবে। এরপর CSS, JavaScript এবং Frontend Development শেখা অনেক সহজ হয়ে যাবে।

---

## References

- [MDN — HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [MDN — What is HTML?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content)
- [MDN — Basic HTML Syntax](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax)
- [WHATWG — HTML Standard](https://html.spec.whatwg.org/multipage/)
