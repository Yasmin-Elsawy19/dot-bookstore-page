# Dot Bookstore: Website Overhaul Proposal

Author: Yasmin Elsawy · Group 1 · 1 January 2027

## 1. Today’s site

Dot Bookstore’s old website is a set of hand-edited pages. The book list is out of date, the site is slow on phones, and customers cannot order or ask to be notified when a book is back.

Three problems from my audit of the current GitHub Pages version:

1. Total Blocking Time is 210 ms, so the page may respond late to a tap while it loads.
2. Back/forward cache restoration failed because of memory pressure (reported as not actionable), so returning to the page may be slower.
3. Lighthouse found 6 long main-thread tasks, which can delay the page’s response on a phone.

## 2. Lighthouse audit

Mobile audit of `https://yasmin-elsawy19.github.io/dot-bookstore-page/`

| Category | Score | Top finding (element or file) | Fix |
|---|---|---|---|
| Performance | 96 | 210 ms Total Blocking Time and 6 long main-thread tasks on `/dot-bookstore-page/` | Re-test with other apps closed, then trace the tasks in the Performance panel and shorten any caused by the page |
| Accessibility | 100 | No failed automated checks | Keep labels and contrast, and test by keyboard |
| Best Practices | 96 | One check did not pass on `/dot-bookstore-page/` | Open the failed check in the saved report, fix it and run Lighthouse again |
| SEO | 100 | No failed automated checks | Keep the title and meta description |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- **Speed:** Lighthouse Mobile Performance of 90 or higher, with Largest Contentful Paint of 2.5 s or less on the home and catalogue pages.
- **Accessibility:** a score of 95 or higher, every book cover with alt text, and normal text contrast of at least 4.5:1.
- **Notify me:** at least 95% of valid test submissions are saved in the database and confirmed on screen.

## 4. Proposed site

- **Home and About (static):** the content rarely changes, so plain HTML and CSS are enough.
- **Searchable catalogue (full-stack):** books and stock change often, so the front end reads them from an API backed by a database.
- **Notify me form (full-stack):** each request must be validated and stored so the shop can contact the customer later.
- **Staff page (full-stack, protected by login):** staff update books and stock without editing HTML.

Online ordering is a later step, after the catalogue data is reliable.

## 5. Tools

- **Front end:** HTML, CSS and JavaScript, with a responsive mobile-first layout
- **Back end:** Node.js with Express (REST API)
- **Database:** PostgreSQL
- **Hosting:** GitHub Pages for the front end; a separate server host for the API and database
- **Quality and teamwork:** Lighthouse, Git and GitHub

## 6. Plan

1. **Phase 1, fast and accessible pages:** Home and About, compressed images, readable colours, alt text, meta description and HTTPS.
2. **Phase 2, catalogue:** database, API, search and the staff page.
3. **Phase 3, Notify me:** connect the form to the API, store requests and show success and error messages.

## 7. How we work

- `main` always holds the working version, and nobody pushes to it directly.
- Each task has its own short branch, such as `feature/catalogue-search` or `fix/image-alt`.
- Every change goes through a pull request with at least one review from another developer.
- The author fixes the review comments on the same branch.
- The author merges after approval, then everyone pulls the latest `main`.

## 8. Risks

- **Out-of-date or wrong book data:** clean the current list before importing it, and give one staff member responsibility for updates.
- **Misuse of customer emails or spam requests:** collect only what is needed, validate input on the server and limit repeated submissions.

## Part A answers

### 1. Static site or full-stack app?

A static site sends ready-made files to the browser, while a full-stack app adds an API and a database that can store and change data. The About page should be static because its content rarely changes. The catalogue should be full-stack so that search results and stock come from one up-to-date source. The Notify me form also needs a back end, because GitHub Pages cannot run server code or store submissions in a database.

### 2. The three most important problems

First, the 7.8 s Largest Contentful Paint hurts phone users, especially on slow connections, so I would resize the 2.4 MB hero photo, convert it to WebP and serve smaller versions to smaller screens. Second, light grey text and missing alt text hurt people with low vision and screen reader users, so I would raise the contrast to at least 4.5:1 and describe each book cover. Third, loading over `http://` exposes visitors to their traffic being read or changed, so I would enable HTTPS and redirect all HTTP requests to it.

### 3. Plan and teamwork

The team should first build fast, accessible and secure pages, because these problems affect every visitor today. The catalogue comes second, since it fixes the out-of-date list and creates the book data that other features need. Notify me comes third because each request must be linked to a book in that catalogue. Developers work on separate branches and merge into `main` only through reviewed pull requests, pulling often and resolving conflicts without overwriting each other’s work.
