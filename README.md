# 🎓 Mongoose Virtual & Method Mini Demo

Minimal teaching project to show two core Mongoose schema features:

1. A **virtual property** `url` (computed, not stored in MongoDB)
2. An **instance method** `getSummary(maxLength)` (logic with parameters)

The UI is intentionally tiny:

- `index.ejs` lists posts (title + truncated summary via method)
- `post.ejs` shows full body (and the virtual URL)
- Common markup via partials: `partials/header.ejs` & `partials/footer.ejs`
- Database seeded by `populate.mjs` (no manual create form, no demo route)

CSS comes from an adapted version of the GitHub project: `dupontdenis/useAPIBLOGSIMPLE` and lives in `public/css/style.css`.

---

## 📚 Contents

1. [Concepts](#concepts)
2. [Quick Start](#quick-start)
3. [Model Features](#model-features)
4. [Routes & Views](#routes--views)
5. [Code Snippets](#code-snippets)
6. [Virtual vs Method](#virtual-vs-method)
7. [Try / Modify Ideas](#try--modify-ideas)
8. [Resources](#resources)

---

## 🧠 Concepts

| Feature                        | Purpose                     | Stored in MongoDB?     | How you use it        |
| ------------------------------ | --------------------------- | ---------------------- | --------------------- |
| Virtual property (`url`)       | Derived value (post link)   | ❌ No                  | `post.url`            |
| Instance method (`getSummary`) | Reusable logic w/ parameter | ❌ No (only data used) | `post.getSummary(50)` |

Virtuals are cheap computed properties. Instance methods encapsulate logic and can take parameters.

---

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# (Optional) ensure MongoDB is running locally on default port
# Seed two educational posts
npm run populate

# Start the server
npm run server
```

Open: `http://localhost:3000/`

Click a title to view full content at its virtual URL `/blog/post/:id`.

---

## 🧩 Model Features

File: `models/blogspot.mjs`

Fields: `title` (String), `body` (String)

Virtual:

```javascript
BlogPostSchema.virtual("url").get(function () {
  return `/blog/post/${this._id}`;
});
```

Instance Method:

```javascript
BlogPostSchema.methods.getSummary = function (maxLength = 100) {
  if (!this.body) return "No content available";
  return this.body.length <= maxLength
    ? this.body
    : this.body.substring(0, maxLength) + "...";
};
```

Virtual inclusion:

```javascript
BlogPostSchema.set("toJSON", { virtuals: true });
BlogPostSchema.set("toObject", { virtuals: true });
```

Seed data: `populate.mjs` creates two posts explaining virtuals and methods.

---

## 🖥️ Routes & Views

| Route            | Purpose                                            |
| ---------------- | -------------------------------------------------- |
| `/`              | List all posts (title + `getSummary(50)`)          |
| `/blog/post/:id` | Full post detail (shows full body + `url` virtual) |

Controller (`controllers/postController.mjs`) prepares `postsWithExtras` by calling the method and accessing the virtual.

Views use partials:

```
views/
  index.ejs
  post.ejs
  partials/
    header.ejs
    footer.ejs
```

`index.ejs` snippet:

```ejs
<% posts.forEach(post => { %>
  <li>
    <h3><a href="<%= post.url %>"><%= post.title %></a></h3>
    <p class="muted"><%= post.summary %></p>
  </li>
<% }) %>
```

`post.ejs` snippet:

```ejs
<h1><%= post.title %></h1>
<div class="post-content"><%= post.body %></div>
<div class="info-box"><strong>URL:</strong> <code><%= post.url %></code></div>
```

---

## 🧪 Code Snippets

Model (compact):

```javascript
import mongoose from "mongoose";
const { Schema } = mongoose;

const BlogPostSchema = new Schema({ title: String, body: String });

BlogPostSchema.virtual("url").get(function () {
  return `/blog/post/${this._id}`;
});

BlogPostSchema.methods.getSummary = function (maxLength = 100) {
  if (!this.body) return "No content available";
  return this.body.length <= maxLength
    ? this.body
    : this.body.substring(0, maxLength) + "...";
};

BlogPostSchema.set("toJSON", { virtuals: true });
BlogPostSchema.set("toObject", { virtuals: true });

export default mongoose.model("BlogPost", BlogPostSchema);
```

Controller extraction:

```javascript
const posts = await BlogPost.find();
const postsWithExtras = posts.map((post) => ({
  id: post._id,
  title: post.title,
  url: post.url, // virtual
  summary: post.getSummary(50), // instance method
}));
res.render("index", { posts: postsWithExtras });
```

Populate script highlight (`populate.mjs`):

```javascript
await BlogPost.deleteMany({});
await BlogPost.insertMany([
  { title: "Virtual Properties", body: "Explains virtuals: not stored..." },
  { title: "Instance Methods", body: "Explains methods: reusable logic..." },
]);
```

---

## 🆚 Virtual vs Method

| Aspect     | Virtual `url` | Method `getSummary()`        |
| ---------- | ------------- | ---------------------------- |
| Persisted  | ❌            | ❌ (only data fields stored) |
| Usage      | `post.url`    | `post.getSummary(50)`        |
| Parameters | No            | Yes (length)                 |
| Purpose    | Derived value | Logic / transformation       |
| In UI      | Link href     | Preview paragraph            |

**Mental model:** Virtuals feel like computed fields. Methods feel like utilities attached to each document.

---

## 🔧 Try / Modify Ideas

1. Add a `wordCount` virtual.
2. Add a `readingTime` virtual (words / 200).
3. Add a method `contains(keyword)` returning boolean.
4. Add a static `findLongPosts()` (length > 500).
5. Add a virtual setter `slug` that normalizes title.

---

## 🎨 Styling

Global styles in `public/css/style.css` adapted from: `dupontdenis/useAPIBLOGSIMPLE`.
Results:

- Consistent typography
- Minimal card-like list
- Reusable utility classes (`muted`, badges, etc.)

---

## 📚 Resources

- https://mongoosejs.com/docs/guide.html#virtuals
- https://mongoosejs.com/docs/guide.html#methods
- https://mongoosejs.com/docs/guide.html#statics (for further exploration)

---

## ✅ Summary

| You learned              | Example                                                |
| ------------------------ | ------------------------------------------------------ |
| Define a virtual         | `BlogPostSchema.virtual('url').get(...)`               |
| Define a method          | `BlogPostSchema.methods.getSummary = function(...) {}` |
| Use method in controller | `post.getSummary(50)`                                  |
| Use virtual in view      | `<%= post.url %>`                                      |
| Seed data quickly        | `npm run populate`                                     |

**Next:** Extend the model with one new virtual and one new method. Observe zero DB migrations needed—only code.

---

Happy learning! 🚀

## 🔍 What Are Virtuals?

### Definition

**Virtuals** are document properties that **do NOT get persisted to MongoDB**. They are computed on-the-fly when you access them.

### Why Use Virtuals?

- **Save Database Space**: No storage needed for derived data
- **Avoid Data Duplication**: Compute values instead of storing them
- **Always Up-to-Date**: Values are calculated in real-time
- **Clean Code**: Separate computed logic from stored data

### How Virtuals Work

```javascript
// Define a virtual
BlogPostSchema.virtual("url").get(function () {
  return `/blog/post/${this._id}`;
});

// Access the virtual (NOT stored in database!)
const post = await BlogPost.findById(id);
console.log(post.url); // "/blog/post/673e5f..."
```

### Important: The virtual `url` field is NEVER in MongoDB!

```javascript
// What's in MongoDB:
{
  "_id": "673e5f...",
  "title": "My Post",
  "body": "Content here"
  // No "url" field!
}

// What you get when accessing the document:
{
  "_id": "673e5f...",
  "title": "My Post",
  "body": "Content here",
  "url": "/blog/post/673e5f..."  // ✨ Computed automatically!
}
```

### Virtual Property Syntax

```javascript
// Getter (read-only)
SchemaName.virtual("propertyName").get(function () {
  // Use regular function (not arrow) to access 'this'
  return /* computed value */;
});

// Getter + Setter (read-write)
SchemaName.virtual("propertyName")
  .get(function () {
    return this.firstName + " " + this.lastName;
  })
  .set(function (fullName) {
    const parts = fullName.split(" ");
    this.firstName = parts[0];
    this.lastName = parts[1];
  });
```

### Enable Virtuals in JSON/Objects

By default, virtuals are NOT included when converting to JSON:

```javascript
// Required configuration!
BlogPostSchema.set("toJSON", { virtuals: true });
BlogPostSchema.set("toObject", { virtuals: true });
```

---

## 🔧 What Are Instance Methods?

### Definition

**Instance methods** are custom functions you can call on individual document instances. They have full access to the document's data via `this`.

### Why Use Instance Methods?

- **Encapsulate Logic**: Keep document operations close to the model
- **Reusability**: Use the same method across your entire app
- **Clean Controllers**: Move document logic out of controllers
- **Type Safety**: Methods are part of the schema definition

### How Instance Methods Work

```javascript
// Define an instance method
BlogPostSchema.methods.getSummary = function (maxLength = 100) {
  if (!this.body) return "No content available";

  if (this.body.length <= maxLength) {
    return this.body;
  }

  return this.body.substring(0, maxLength) + "...";
};

// Use the method on a document instance
const post = await BlogPost.findById(id);
console.log(post.getSummary(50)); // First 50 chars + "..."
console.log(post.getSummary(100)); // First 100 chars + "..."
```

### Instance Method Syntax

```javascript
// Simple method (no parameters)
SchemaName.methods.methodName = function () {
  return /* result using this.fieldName */;
};

// Method with parameters
SchemaName.methods.methodName = function (param1, param2 = defaultValue) {
  // Use 'this' to access document fields
  return /* computed result */;
};

// ⚠️ Important: Use regular functions, NOT arrow functions!
// Arrow functions don't bind 'this' correctly
```

### Example: Multiple Instance Methods

```javascript
const BlogPostSchema = new Schema({
  title: String,
  body: String,
});

// Method 1: Get a summary
BlogPostSchema.methods.getSummary = function (maxLength = 100) {
  if (!this.body) return "No content available";
  if (this.body.length <= maxLength) return this.body;
  return this.body.substring(0, maxLength) + "...";
};

// Method 2: Check if long post
BlogPostSchema.methods.isLongPost = function () {
  return this.body && this.body.length > 500;
};

// Method 3: Count words
BlogPostSchema.methods.getWordCount = function () {
  if (!this.body) return 0;
  return this.body.split(/\s+/).length;
};

// Usage
const post = await BlogPost.findById(id);
console.log(post.getSummary(50)); // "This is a short..."
console.log(post.isLongPost()); // true/false
console.log(post.getWordCount()); // 247
```

---

## ⚖️ Key Differences

| Aspect              | **Virtuals**           | **Instance Methods**                      |
| ------------------- | ---------------------- | ----------------------------------------- |
| **Definition**      | Computed properties    | Custom functions                          |
| **Storage**         | NOT stored in DB       | NOT stored in DB (just the function code) |
| **Access Pattern**  | `post.virtualName`     | `post.methodName()`                       |
| **Parameters**      | No parameters          | Can accept parameters                     |
| **Return Value**    | Always returns a value | Returns any value or void                 |
| **Use 'this'**      | ✅ Yes                 | ✅ Yes                                    |
| **Arrow Functions** | ❌ No (breaks 'this')  | ❌ No (breaks 'this')                     |
| **Best For**        | Simple derived values  | Complex operations with logic             |
| **Examples**        | URLs, full names, age  | Formatting, validation, calculations      |

### When to Use What?

**Use Virtuals when:**

- You need a simple computed value
- The value is derived from existing fields
- No parameters needed
- Examples: `fullName`, `url`, `age`, `isAdult`

**Use Instance Methods when:**

- You need to pass parameters
- Complex logic or multiple steps
- Need to return different values based on input
- Examples: `getSummary(length)`, `hasTag(tagName)`, `formatDate(format)`

---

## 🚀 Project Setup

### Installation

```bash
# Install dependencies
npm install

# Start MongoDB (if not running)
# Make sure MongoDB is on localhost:27017
# Or set MONGODB_URI in .env file

# Run the server
npm run server
```

### Available Routes

| URL                                   | Description                               |
| ------------------------------------- | ----------------------------------------- |
| `http://localhost:3000/`              | List all posts (shows virtuals & methods) |
| `http://localhost:3000/demo`          | Interactive educational demo              |
| `http://localhost:3000/blog/post/:id` | View single post (using virtual URL)      |

---

## 🏗️ MVC Architecture

This project follows a clean **Model-View-Controller** pattern:

```
mongoose-virtual/
├── models/
│   └── blogspot.mjs           # Model: Schema with virtuals & methods
├── views/
│   ├── index.ejs              # View: List all posts
│   ├── post.ejs               # View: Single post
│   └── demo.ejs               # View: Educational demo
├── controllers/
│   └── postController.mjs     # Controller: Business logic
├── routes/
│   └── postRoutes.mjs         # Routes: URL mapping
├── public/
│   └── css/
│       └── style.css          # Styles (extracted from views)
├── db.mjs                     # Database connection
├── server.mjs                 # Express app setup
└── package.json
```

### Architecture Explanation

**Model** (`models/blogspot.mjs`)

- Defines the schema structure
- Contains virtuals and instance methods
- No business logic, just data definition

**View** (`views/*.ejs`)

- Presentation layer only
- Receives data from controller
- No CSS inline - uses external stylesheet

**Controller** (`controllers/postController.mjs`)

- Handles requests
- Calls model methods
- Prepares data for views

**Routes** (`routes/postRoutes.mjs`)

- Maps URLs to controller actions
- Keeps server.mjs clean

---

## 💻 Code Examples

### Complete Model Example

```javascript
import mongoose from "mongoose";

const { Schema } = mongoose;

// Schema definition
const BlogPostSchema = new Schema({
  title: String,
  body: String,
});

// ============================================
// VIRTUAL PROPERTY - url
// ============================================
// Computed property, NOT stored in database
BlogPostSchema.virtual("url").get(function () {
  return `/blog/post/${this._id}`;
});

// ============================================
// INSTANCE METHOD - getSummary()
// ============================================
// Function to get truncated text
BlogPostSchema.methods.getSummary = function (maxLength = 100) {
  if (!this.body) return "No content available";

  if (this.body.length <= maxLength) {
    return this.body;
  }

  return this.body.substring(0, maxLength) + "...";
};

// Enable virtuals in JSON output
BlogPostSchema.set("toJSON", { virtuals: true });
BlogPostSchema.set("toObject", { virtuals: true });

const BlogPost = mongoose.model("BlogPost", BlogPostSchema);

export default BlogPost;
```

### Using in Controllers

```javascript
// In controllers/postController.mjs
import BlogPost from "../models/blogspot.mjs";

export const getAllPosts = async (req, res) => {
  const posts = await BlogPost.find();

  // Access virtuals and methods
  const postsWithExtras = posts.map((post) => ({
    id: post._id,
    title: post.title,
    url: post.url, // ✨ Virtual property
    summary: post.getSummary(50), // 🔧 Instance method
  }));

  res.render("index", { posts: postsWithExtras });
};
```

---

## 🎯 Learning Exercises

### Beginner Level

1. **Add a `wordCount` virtual**

   ```javascript
   BlogPostSchema.virtual("wordCount").get(function () {
     if (!this.body) return 0;
     return this.body.split(/\s+/).length;
   });
   ```

2. **Add a `toUpperCase()` method**
   ```javascript
   BlogPostSchema.methods.toUpperCase = function() {
     return this.title.toUpperCase();
   });
   ```

### Intermediate Level

3. **Add a `readingTime` virtual** (estimate based on 200 words/min)

   ```javascript
   BlogPostSchema.virtual("readingTime").get(function () {
     const words = this.body ? this.body.split(/\s+/).length : 0;
     const minutes = Math.ceil(words / 200);
     return `${minutes} min read`;
   });
   ```

4. **Add a `containsKeyword(keyword)` method**
   ```javascript
   BlogPostSchema.methods.containsKeyword = function(keyword) {
     const regex = new RegExp(keyword, 'i');
     return regex.test(this.body);
   });
   ```

### Advanced Level

5. **Add a virtual setter for `fullName`**

   ```javascript
   // Add fields: firstName, lastName
   BlogPostSchema.virtual("fullName")
     .get(function () {
       return `${this.firstName} ${this.lastName}`;
     })
     .set(function (name) {
       const parts = name.split(" ");
       this.firstName = parts[0];
       this.lastName = parts.slice(1).join(" ");
     });
   ```

6. **Add a static method** (different from instance methods!)

   ```javascript
   BlogPostSchema.statics.findByKeyword = function (keyword) {
     return this.find({
       body: new RegExp(keyword, "i"),
     });
   };

   // Usage:
   const posts = await BlogPost.findByKeyword("mongoose");
   ```

---

## 📖 Additional Resources

- [Mongoose Virtuals Documentation](https://mongoosejs.com/docs/guide.html#virtuals)
- [Mongoose Instance Methods](https://mongoosejs.com/docs/guide.html#methods)
- [Mongoose Static Methods](https://mongoosejs.com/docs/guide.html#statics)
- [MVC Pattern in Express](https://developer.mozilla.org/en-US/docs/Glossary/MVC)

---

## 🎓 Summary

### Virtuals

- ✅ Computed properties
- ✅ NOT stored in database
- ✅ No parameters
- ✅ Access like: `post.url`
- ✅ Use for derived data

### Instance Methods

- ✅ Custom functions
- ✅ Can accept parameters
- ✅ Call like: `post.getSummary(50)`
- ✅ Use for operations with logic

### Both

- ✅ Use regular functions (not arrow functions)
- ✅ Have access to `this` (the document)
- ✅ Keep your code DRY (Don't Repeat Yourself)
- ✅ Make models smarter and controllers cleaner

---

**Happy Learning! 🚀**
