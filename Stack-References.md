- [Core Stack Components](#core-stack-components)
  - [Javascript/Typescript](#javascripttypescript)
  - [React](#react)
  - [Firebase](#firebase)
    - [Cloud Firestore](#cloud-firestore)
    - [Firebase Authentication](#firebase-authentication)
  - [Google Classroom API](#google-classroom-api)
  - [MUI](#mui)
- [Other important packages](#other-important-packages)
  - [React Query v3](#react-query-v3)
  - [Spritesheet animations](#spritesheet-animations)
    - [`react-responsive-spritesheet`](#react-responsive-spritesheet)
    - [ReactPixi](#reactpixi)
  - [React Router](#react-router)
  - [React Quill](#react-quill)
  - [Fuse.js](#fusejs)
- [Future Stack Options](#future-stack-options)
  - [Next.js](#nextjs)
  - [Alternate component frameworks](#alternate-component-frameworks)
- [Development Tools](#development-tools)
  - [Linting and formatting tools](#linting-and-formatting-tools)
  - [Misc. tools](#misc-tools)

This page is for compiling important resources, references, and information for Questable's tech stack! The list of technologies below is not exhaustive, and additional project dependencies can be found in the `package.json` in the repository.

A Senior SWE leading a Questable-related project should read this page carefully and familiarize themselves deeply with the different stack components. Any technical questions can be directed to matthewsu@college.harvard.edu.

---

## Core Stack Components

### Javascript/Typescript

> Our stack language!

- [Typescript Documentation](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
- [TS in 100 seconds](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=video&cd=&cad=rja&uact=8&ved=2ahUKEwjN3cqGuY79AhWKE1kFHYtdAlkQtwJ6BAgJEAI&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DzQnBQ4tB3ZA&usg=AOvVaw1iy4LRy3OK_iN9zbe6MJKl)

### React

> Our frontend JS framework!

- [Beta documentation](https://beta.reactjs.org) is most helpful
- React documentation on [composition](https://reactjs.org/docs/composition-vs-inheritance.html)

### Firebase

#### Cloud Firestore

> Our database

- [Cloud Firestore documentation](https://firebase.google.com/docs/firestore)

#### Firebase Authentication

> Our user authentication manager

- [Firebase Authentication documentation](https://firebase.google.com/docs/auth)

### Google Classroom API

- [GCR API documentation](https://developers.google.com/classroom/guides/get-started)
- [Guide](https://developers.google.com/identity/oauth2/web/guides/overview) to webapp authorization using Google Identity Services
  - As of May 2023, our authorization flow is handled using [google-oauth-gsi](https://www.npmjs.com/package/google-oauth-gsi)
- [Guide](https://developers.google.com/identity/protocols/oauth2/web-server#httprest_3) to accessing Google API using OAuth 2.0

### MUI

> Our frontend component library

- [MUI Documentation](https://mui.com/material-ui/getting-started/overview/)
  - Make sure you're on v5 docs and not v4 docs!
  - Generally the condensed code snippets in the documentation are enough for understanding the components, but you can click `<>` to view detailed source code in Typescript and/or Javascript
- MUI [guide](https://mui.com/material-ui/customization/how-to-customize/) to creating reusable components and utilizing app-wide theming

---

## Other important packages

### React Query v3

> Hooks for fetching and managing 3rd party data (Firebase, APIs)

- [React Query v3 documentation](https://react-query-v3.tanstack.com) (We are using v3, not v4!)
- [`react-query-firebase` documentation](https://react-query-firebase.invertase.dev)
  - `react-query` v3 hooks for working with Firebase (Firebase auth, Firestore database)

### Spritesheet animations

#### `react-responsive-spritesheet`

> Questable's current spritesheet navigation/animation package. This is pretty old and so it does not work well with modern React state

- [`react-responsive-spritesheet` documentation](https://github.com/danilosetra/react-responsive-spritesheet)

#### ReactPixi

> Future spritesheet naviation/animation package that will integrate well with React state and provide better animations

- [ReactPixi documentation](https://reactpixi.org)

### React Router

> Client side page routing in React

- [React Router](https://reactrouter.com/en/main) documentation

### React Quill

> Rich text editor used in Questable

- [`react-quill`](https://github.com/zenoamaro/react-quill) documentation
- Original [Quill.js](https://quilljs.com) documentation

### Fuse.js

> Fuzzy search engine used in Questable

- [Fuse.js](https://fusejs.io) documentation

---

## Future Stack Options

### Next.js

> An industry-grade "extension" of React with several optimizations for more performant webapps

- [Documentation](https://nextjs.org)

### Alternate component frameworks

- Potentially [Chakra UI](https://chakra-ui.com) or [Mantine](https://mantine.dev) or even [Tailwind UI](https://tailwindui.com/components) with [Tailwind CSS](https://tailwindcss.com)

---

## Development Tools

### Linting and formatting tools

- **ESLint:** Our Javascript linter. Statically analyzes our code to detect issues in formatting/consistency
- **Prettier:** Our automatic code formatter. Better formatting capabilities than ESLint but doesn't handle quality issues
- **EditorConfig:** Helps VSCode conform to our formatting settings as we code.
- **Husky:** Git hooks that auto-lint and format our code when we make a `git commit`

### Misc. tools

- **Better Comments:** Allows you to add different types of comments like `// TODO` (todo), `// !` (error), `// ?` (question), etc.
- **Git Blame:** Shows who made the last commit to the current line of code in VS Code's bottom status bar
- **VS Code Liveshare:** Allows you to share your codespace with a teammate for working on the same files
