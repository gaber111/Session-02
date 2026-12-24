# Session 02 – Images, Links and Tables

**A second page built from the tags the lecture introduced: pictures, a set of links, and a table with merged cells.**

![HTML5](https://img.shields.io/badge/HTML5-1f2937?style=flat-square)

🔗 **Live demo:** [https://gaber111.github.io/Session-02/](https://gaber111.github.io/Session-02/)

## 📖 1. Project Overview

Session 02 added the tags that make a page useful: images, links to other pages and to the outside world, and a table.

The main page repeats the six headings from the first session, then adds two images with a fixed width, a column of links, and a student table. The links cover the four kinds the lecture asked for: a relative link to a second page in the same folder, absolute links to LinkedIn, WhatsApp, Telegram and Messenger, an email link and a phone link. The table has a caption, a header row, and a last-name cell merged down two rows with `rowspan`. `02-about.html` exists so the relative link has somewhere to go.

## 📁 2. Project Structure

```text
📦 Session-02
 ┗ 📂 Session 02/
   ┣ 📜 01-index.html
   ┣ 📜 02-about.html
   ┣ 📜 Final Result Website.png
   ┣ 📜 Summary Session.pdf
   ┗ 📂 img/
     ┣ 📜 001 (1).jpg
     ┣ 📜 002.png
     ┗ 📜 003.jpg
```

### File Description

| File / Folder | Description |
| --- | --- |
| `01-index.html` | The main page: headings, images, links and the table. |
| `02-about.html` | The second page, reached from the "About Page" link. |
| `Final Result Website.png` | Screenshot of the finished page. |
| `Summary Session.pdf` | Written summary of the session. |
| `img/` | The images the page loads. |

## 🛠️ 3. Concepts Used

### 3.1 Images

| Attribute | What it does here |
| --- | --- |
| `src` | The path to the file. A relative path such as `img/001 (1).jpg` keeps the page working when the folder is moved. |
| `width` | Sizes the picture without a stylesheet. |

```html
<img src="img/001 (1).jpg" width="450" />
<img src="img/002.png" width="450" />
```

### 3.2 Links

| Kind of link | Example from the page |
| --- | --- |
| Relative | `href="about.html"` opens the second page in the same folder. |
| Absolute | `href="https://www.linkedin.com/..."` leaves the site. |
| Email | `href="mailto:..."` opens the mail app with the address filled in. |
| Phone | `href="tel:+201147024388"` starts a call on a phone. |

`target="_blank"` sends the outside links to a new tab, so the page stays open behind them.

### 3.3 Tables

| Tag / Attribute | What it does here |
| --- | --- |
| `caption` | Titles the table. |
| `thead` / `tbody` | Separate the header row from the data. |
| `th` / `td` | Header cell and data cell. |
| `rowspan="2"` | Lets one cell cover two rows — the shared last name in the table. |

```html
<tr>
  <td>Ahmed</td>
  <td rowspan="2">Gaber</td>
  <td>Blue</td>
</tr>
```

## 🖼️ 4. Output

![Final result](Session%2002/Final%20Result%20Website.png)

## ▶️ 5. How to Run

Open `Session 02/01-index.html` in a browser. Keep the `img` folder next to it, otherwise the pictures and the link to `02-about.html` break.

## 📝 6. What I Learned

- The difference between a relative path and an absolute URL: one is resolved from the folder the file sits in, the other points at a full address.
- `mailto:` and `tel:` are links that hand off to another app instead of loading a page.
- `rowspan` merges cells downwards, which is how a value that belongs to two rows is written once.
