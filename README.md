# Session 1: Angular, Single-Page Apps and Project Setup

## Goals

By the end of this session we will:

- Explain what Angular is and what problems it solves
- Describe how a single-page app differs from a multi-page site
- Read a mockup as screens, components and data
- Create, run and change an Angular project, and push it to GitHub

## Tools you need

| Tool | Version | Check it |
|---|---|---|
| [Node.js](https://nodejs.org) | 22.22.3+, 24.15+ or 26 | `node -v` |
| npm | Comes with Node | `npm -v` |
| [Git](https://git-scm.com) | Any recent version | `git --version` |
| [VS Code](https://code.visualstudio.com) | Latest | |
| Angular Language Service | VS Code extension | [Setup](https://angular.dev/tools/language-service) |

---

### 1. What is Angular?

Angular is a framework for building web applications, maintained by a team at Google. You write it in **TypeScript**, which is JavaScript with types added.

Angular also includes tools you would otherwise choose and combine yourself:

| Need | Angular provides | You will use it for |
|---|---|---|
| Reusable pieces of UI | Components | Stat cards, tables, the sidebar |
| Moving between screens | Router | Dashboard, Products, Categories |
| User input | Forms | Add Product, Add Category |
| Talking to a server | HTTP client | Loading and saving products |
| Sharing logic and data | Services and dependency injection | The product store |
| Tooling | Angular CLI | Creating, running, testing, building |

**How it compares.** React is mainly a UI library, and teams pick routing and forms tools to go with it. Vue sits between the two. Angular gives you an agreed set of tools, which helps teams work consistently.

**Older tutorials.** Angular has changed a lot. If you find examples using `NgModule`, `*ngIf` or `*ngFor`, they show an older style. This course uses the current one: standalone components, signals and built-in control flow.

### 2. Multi-page sites and single-page apps

In a **multi-page application (MPA)**, each click asks the server for a whole new HTML document.

```
Click "Products"  →  request /products  →  server sends a new page  →  browser reloads
```

In a **single-page application (SPA)**, the browser loads one HTML document. JavaScript then changes what you see, and fetches only the data it needs.

```
First visit       →  server sends index.html + JavaScript + CSS
Click "Products"  →  JavaScript swaps the view  →  (maybe) request only product data
```

"Single page" means one HTML document. The app can still have many screens, each with its own URL.

| | MPA | SPA |
|---|---|---|
| First load | Usually fast | Has to download the app |
| Moving between screens | Full reload | Fast, no reload |
| Keeping state (filters, typed text) | Needs extra work | Easier |
| Good fit | Content sites, blogs | Dashboards, tools like ours |

### 3. Where is the page built?

- **Client-side rendering (CSR):** the server sends a nearly empty HTML file. The browser runs JavaScript, which builds the page.
- **Server-side rendering (SSR):** the server builds the HTML first, so content appears sooner. JavaScript then makes it interactive, which is called **hydration**.

Our app is a tool that people sign in to, so we use **client-side rendering**. Angular also supports SSR if a project needs it.

This is roughly what the browser receives first:

```html
<body>
  <app-root></app-root>
</body>
```

`<app-root>` is an empty placeholder. Angular fills it in.

---

### Step 1: Install the Angular CLI

```bash
npm install -g @angular/cli
```

### Step 2: Create the project

```bash
ng new inventory-app
cd inventory-app
```

### Step 3: Run it

```bash
npm start
```

Open <http://localhost:4200>. Leave this command running: the page updates each time you save. Press `Ctrl+C` to stop it.

### Step 5: Look around

## What’s in this Angular project?


```text
src/
  app/
  index.html
  main.ts
  main.server.ts
  server.ts
  styles.css
public/
angular.json
package.json
README.md
tsconfig.json
```

### src — The application code

Most of the code you write will go here.

- index.html is the starting HTML page.
- main.ts starts the application in the browser.
- styles.css contains styles shared by the whole app.
- `app/` contains the actual page components and settings.

### app — Components and configuration

- app.ts describes the main component.
- app.html contains the main component’s HTML.
- `app.css` contains styles for the main component.
- app.spec.ts checks that the component works correctly.
- app.routes.ts defines the URLs available in the app.
- app.config.ts tells Angular how the browser application should work.
- app.config.server.ts adds settings for server rendering.
- app.routes.server.ts tells Angular whether routes should be prerendered.

Currently, the app has no custom routes and displays the default Angular welcome page.

### public — Files served directly

Put public files here when they do not need to be processed by Angular.

For example:

- `favicon.ico` is the small icon shown in the browser tab

### main.ts — Starts the app in the browser

This file tells Angular:

1. Which root component to use
2. Which browser settings to use
3. How to start the application

The application starts with the `App` component.

### server.ts — Runs the server

This file creates an Express web server.

It serves the app and also allows the app to be rendered on the server before it reaches the browser.

It normally runs on port `4000`, but you can set a different port using the `PORT` environment variable.

### main.server.ts — Starts the server version

The browser and server use slightly different startup settings. This file handles the server version.

## Configuration files

### angular.json

Angular’s main project settings.

It tells Angular:

- Where the source files are
- Which file starts the app
- Where to find styles and static assets
- How to build and test the project
- How to configure server-side rendering

### package.json

Lists the project’s npm dependencies and useful commands:

| Command | What it does |
|---|---|
| `npm start` | Starts the app locally |
| `npm run build` | Creates a production version |
| `npm run watch` | Rebuilds while files change |
| `npm test` | Runs unit tests |

### tsconfig.json

Controls how TypeScript works.

It contains general settings such as strict checking and modern JavaScript support.

### tsconfig.app.json

Controls TypeScript settings for application code.

### tsconfig.spec.json

Controls TypeScript settings for test code.

### README.md

Contains instructions for running and building the project.

### .editorconfig

Defines basic editor formatting rules:

- Two-space indentation
- Single quotes in TypeScript
- No extra whitespace
- A final newline in files

### .prettierrc

Controls how Prettier formats code.

### .gitignore

Tells Git which files to ignore, such as:

- node_modules
- `dist/`
- Generated Angular cache files
- Test coverage files

## VS Code folder

.vscode contains settings for using this project in VS Code:

- Recommended Angular extension
- Debug configurations
- Start and test tasks

You usually do not need to change these files to build the app.

## Installed and generated folders

### node_modules

Contains the packages downloaded by npm.

Do not edit this folder. npm manages it automatically.

### .angular

Contains temporary Angular build information.

Do not edit this folder.

### .git

Contains the project’s Git history and settings.

Do not edit this folder directly.

## How Angular starts this app

1. The browser loads index.html.
2. Angular finds `<app-root>` in that file.
3. main.ts starts the `App` component.
4. `App` loads app.html as its HTML and app.css as its styles.
5. Angular Router reads the routes from app.routes.ts.
6. The application appears in the browser.

The server can also render the app using server.ts and main.server.ts before sending it to the browser.


## Read more

- [What is Angular?](https://angular.dev/overview)
- [Installation](https://angular.dev/installation)
- [Set up your local environment](https://angular.dev/tools/cli/setup-local)
- [Essentials](https://angular.dev/essentials)

