- [Pinned Resources](#pinned-resources)
- [Setup](#setup)
  - [Clone repository](#clone-repository)
  - [Package installation and initial testing](#package-installation-and-initial-testing)
- [Available Scripts](#available-scripts)
  - [`npm start`](#npm-start)
  - [`npm run build`](#npm-run-build)
- [Tech and Development Stack Overview + Resources](#tech-and-development-stack-overview--resources)
- [Starter Project](#starter-project)
  - [Questable-related Reading (15 min)](#questable-related-reading-15-min)
  - [Technical Reading (30 min)](#technical-reading-30-min)
  - [Exercise (1 hour 15 min)](#exercise-1-hour-15-min)
- [How to Debug](#how-to-debug)

This page is for providing onboarding guidance to developers who want to work on Questable! This is particularly geared toward SWEs in Harvard Tech for Social Good (T4SG), but may still be helpful to outside developers.

---

## Pinned Resources

- [Database diagram](https://lucid.app/lucidchart/84a5f8af-49fd-4dac-8bdf-e5359f23e7cd/edit?viewport_loc=1704%2C37%2C1192%2C625%2C0_0&invitationId=inv_266a2ab9-176a-48f3-a437-fe2826087282)
  - Contains the schema for the Firebase backend.
- [Figma](https://www.figma.com/files/project/69509974/Questable?fuid=893746170428728405)
  - Contains lo-fi and hi-fi designs for reference when implementing features
- [Project specification](https://docs.google.com/document/d/1zEYQ_8ralRbhlfwCbdIvLIlCnB7eBjLtU0hESD7DCA8/edit?usp=sharing)
  - High-level description of Questable's base features

---

## Setup

### Clone repository

`cd` into a desired destination folder, then clone the repo (preferably using SSH):

```shell
git clone git@github.com:hcs-t4sg/questable.git
```

### Package installation and initial testing

1. Open the project folder in VSCode.

2. You should see a popup in the bottom right prompting you to install recommended extensions. Please install these, they'll be helpful for code formatting and developing the webapp. You can also view the recommended extensions in the extensions sidebar (`cmd + shift + X`.) You will also get a prompt to use the workspace's Typescript version; accept it.

3. Open a terminal in the project folder by dragging up from the bottom of the code window or by going to `Terminal > New Terminal` in the menu bar.

4. Run: `npm install` (`npm i` for short)

   - You might get some sort of `ERESOLVE... dependency conflict` error. That's fine, just run `npm install -force` (`npm i -f` for short).
   - If you get something like "command not found", you might not have `npm` installed.

   - If successful you should see something like:

   ```bash
   added 1588 packages, and audited 1589 packages in 28s

   241 packages are looking for funding
     run `npm fund` for details

   6 high severity vulnerabilities

   To address all issues (including breaking changes), run:
     npm audit fix --force

   Run `npm audit` for details.
   ```

   - You don't have to do anything else with the output. Ignore the security vulnerabilities, they're not severe and usually just caused by poor maintenance by package developers.

5. **Set environment variables.** You should have access to the [Questable Google Drive folder](https://drive.google.com/drive/folders/1VqzpnTNm28n6Yh3GrTMrTjT2eB-QkyHS?usp=share_link). (If not, reach out to a team lead or to the DOEs.) Navigate to the **Environment Variables** folder, download ONLY the `.env.local` file, and place it in the root project folder (usually `questable/`).

   - Make sure to keep the **leading period** in the filename (`.env.local`, not `env.local`)! If you need to rename the file, you should be able to do so in the VSCode editor.
   - Note that this file contains **sensitive API keys that should not be published anywhere**, hence it is in the `.gitignore` and will not be committed to the Git repo whenever you push.

6. Run `npm start` to start the webapp. You should be able to open and view the app in `localhost` without any bugs.

---

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

---

## Tech and Development Stack Overview + Resources

See the **Stack References** page in our Wiki for more info on the stack and resources.

---

## Starter Project

The purpose of this starter project is to help you get familiarized with Questable's codebase and figure out ways we can make it more streamlined.

### Questable-related Reading (15 min)

- Read through the README in the Github repo and spend some time navigating the [live deployment](https://questable.vercel.app) of the webapp.
- Read the [Guide for SWEs](https://t4sg-wiki.notion.site/Guide-for-SWEs-7701c0ae139b49cfa65f84156c329021) here!

### Technical Reading (30 min)

This reading contains info on the React/MUI functionality that will be extremely useful in streamlining our code.

- Read [Managing State](https://beta.reactjs.org/learn/reacting-to-input-with-state) in the React beta documentation, from "Reacting to Input with State" to "Scaling Up with Reducer and Context"
- Read about [custom hooks](https://beta.reactjs.org/learn/reusing-logic-with-custom-hooks) in the React beta documentation
- Read about [composition](https://reactjs.org/docs/composition-vs-inheritance.html) in React using the `children` prop
- Read about how [reusable custom components](https://mui.com/material-ui/customization/how-to-customize/#2-reusable-component) can be created in MUI

### Exercise (1 hour 15 min)

- Scan through the codebase of Questable starting from `app.tsx` and sketch out a "**file/component tree**" outlining parent-child relationships between components.
  - Ex: `App()` has 4 major children specified by the `Route` components: `Home()`, `Settings()`, `ClassroomPage()`, and `SignInScreen`.
- For each component in the tree, make quick annotations for:
  - What is the purpose of the component?
  - What `props` are being received from the parent, and what are passed down to children?
  - What `state` variables are maintained in the component and for what purpose?
  - What data is being requested/sent to the database, if any? Is it a one-time query like `getDoc` or a subscription like `onSnapshot`?
- Now considering your constructed component tree and reading through the codebase, you might also want to think deeply about the following and write down your thoughts:
  - Are there any `props` passed down deep into the component tree that we could lift into global `context` and `reducers`?
  - Is data being queried repetitively from the Firestore database in many components, when it could instead be queried once in a common parent and passed down to children through `props` or `context`?
  - Can some data fetching processes be simplified by writing a custom `hook`?
  - Do any components have similar interfaces/MUI components that we could factor out using composition (`children`) into reusable components?

Hopefully this helps you get familiar with the present code and also put some thinking into programmatic design and writing maintainable code. Let me know if you have any questions!

---

## How to Debug

Bugs in our code can come from several places:

- **ESlint:** You have some formatting/quality issues. Reading the error message can help you figure out
- **Typescript (ts):** You have some issues with incompatible or unspecified data types somewhere. These can often be super informative.
  - For instance, are you depending on a value that could possibly be `null`? Are you not passing in all `props` required to a component?
  - The type interfaces are specified in `types.ts`. These help enforce the kind of data we pass around the app and to/from the database, so use them extensively!
  - **Unless absolutely necessary, do not just escape typing errors by using the `any` type!** Typescript errors almost always expose some sort of bug that can arise in production. Avoiding typescript bugs by just using `any` significantly decreases the maintainability of the codebase and will lead to much more challenging bugs in the future.
- **Firebase/React:** These bugs pretty much cover everything else, and the error will typically show up in your browser console. Visit your browser console periodically through DevTools to check for bugs, and you can use `console.log` to log values and view them in console.
