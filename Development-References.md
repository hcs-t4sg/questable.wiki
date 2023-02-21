This page contains general tips and resources for working in Questable's development environment!

---
## Development Tools
### Linting and formatting tools
* **ESLint:** Our Javascript linter. Statically analyzes our code to detect issues in formatting/consistency
* **Prettier:** Our automatic code formatter. Better formatting capabilities than ESLint but doesn't handle quality issues
* **EditorConfig:** Helps VSCode conform to our formatting settings as we code. 
* **Husky:** Git hooks that auto-lint and format our code when we make a `git commit`
### Misc. tools
* **Better Comments:** Allows you to add different types of comments like `// TODO` (todo), `// !` (error), `// ?` (question), etc.
* **Git Blame:** Shows who made the last commit to the current line of code in VS Code's bottom status bar
* **VS Code Liveshare:** Allows you to share your codespace with a teammate for working on the same files

## How to Debug
Bugs in our code can come from several places:
* **ESlint:** You have some formatting/quality issues. Reading the error message can help you figure out what to do.
* **Typescript (ts):** You have some issues with incompatible or unspecified data types somewhere. These can often be super informative. 
	* For instance, are you depending on a value that could possibly be `null`? Are you not passing in all `props` required to a component?
	* The type interfaces are specified in `types.ts`. These help enforce the kind of data we pass around the app and to/from the database, so use them extensively!
	* **Unless absolutely necessary, do not just escape typing errors by using the `any` type!**
		* Typescript errors almost always expose some sort of bug that can arise in production. Avoiding typescript bugs by just using `any` significantly decreases the maintainability of the codebase and will lead to much more challenging bugs in the future.
* **Firebase/React:** These bugs pretty much cover everything else, and the error will typically show up in your browser console. Visit your browser console periodically through DevTools to check for bugs, and you can use `console.log` to log values and view them in console.
