---
title: "Analyzing an Organizing System: MDN Web Docs"
date: 2026-11-29
tags:
  - organizing-systems
  - analysis
---

# Analyzing an Organizing System: MDN Web Docs

> **Site:** [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web)
> **Audience:** web developers, from beginners learning HTML to professionals checking browser support

---

## 1. Primary Resources

The main resources are **documentation pages**. Each one describes a single part of a web technology. Several kinds of resources are organized together:

- **Reference pages** for one specific item, such as the JavaScript method `Array.prototype.map()` or a CSS property
- **Guides and tutorials** that explain a concept, such as the CSS box model
- **Glossary entries** that define one term each, such as *CORS*, *Cookie*, or *Closure*
- **Learning modules** in the *Learn web development* curriculum

The pages also carry **metadata** that works like its own resource: a "Baseline" support badge, a specification table, browser compatibility data, and a "last modified" date.

---

## 2. Primary Interactions

| Interaction | Example on MDN |
|---|---|
| **Looking up / fact-checking** | Checking the parameters and return value of `map()` |
| **Browsing** | Moving through the sidebar list of every `Array` method |
| **Learning** | Following the *Learn* modules in order |
| **Checking compatibility** | Reading the Baseline badge ("Widely available") before using a feature |
| **Contributing** | "View this page on GitHub" or "Report a problem with this content" |

---

## 3. Classification System

MDN mainly uses a **hierarchical** classification, with a **faceted** layer on top of it.

### Hierarchy

The breadcrumb on the `map()` page shows the tree clearly:

```
Web > JavaScript > Reference > Standard built-in objects > Array > map()
```

The levels go from technology, to documentation type, to category, to object, to member.

### Facets

Each core technology is also split by **type of documentation**: *Reference*, *Guides*, and *How-to/cookbook*. So a resource is classified by **what technology** it covers and by **what kind of help** it gives. Inside the sidebar, `Array` members are further grouped by facet: *Constructor*, *Static methods*, *Instance methods*, and *Instance properties*.

### Is It Effective?

For its audience, **mostly yes**. Developers already think in terms of "JavaScript → Array → method," so the hierarchy matches how they think about the code. Every reference page uses the same template (*Syntax, Examples, Specifications, Browser compatibility, See also*), so experienced users know exactly where to look.

The weakness is for **beginners**. To find `map()` by browsing, you already have to know it's an instance method of a "standard built-in object." Beginners depend on search or the separate *Learn* section, which means the hierarchy really serves people who already know the vocabulary.

---

## 4. Representing Relationships

MDN represents relationships in several ways:

- **Breadcrumbs** show *parent–child* relationships (whole–part).
- **The sidebar** shows *sibling* relationships: `map()` is listed next to `filter()`, `forEach()`, and the other methods.
- **"See also" sections** show *associative* relationships. The `map()` page links to `forEach()`, `Array.from()`, `TypedArray.prototype.map()`, and the *Indexed collections* guide.
- **Inline hyperlinks and glossary links** connect jargon to definitions, so a reader can jump to a term like *Closure* without losing their place.
- **Disambiguation** in the Glossary separates meanings, for example *Block (CSS)* vs. *Block (scripting)*.

Together, these let a user move **up** (to the category), **sideways** (to similar methods), or **out** (to concepts and definitions). This makes MDN work as a connected web of knowledge, not a list of separate pages.

---

## Conclusion

MDN uses a strict, consistent hierarchy with facets by documentation type, plus layered links between pages. That design makes it very effective for quick lookup by working developers. Its main trade-off is that beginners need search and the *Learn* section to find their way in.

## How This Shaped My Own Knowledge Base

Studying MDN changed how I organized this site. Like MDN, every category here has an index page that works like a breadcrumb parent, and pages link sideways to related topics. Back to [[planning-and-ideas/index|Planning & Ideas]].
