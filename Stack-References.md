This page is for compiling important resources/references for developing on Questable's tech stack!

---
## Tech Stack
### Javascript/Typescript
> Our stack language!
* [Typescript Documentation](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
* [TS in 100 seconds](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=video&cd=&cad=rja&uact=8&ved=2ahUKEwjN3cqGuY79AhWKE1kFHYtdAlkQtwJ6BAgJEAI&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DzQnBQ4tB3ZA&usg=AOvVaw1iy4LRy3OK_iN9zbe6MJKl)
### React
> Our frontend JS framework!
* [Beta documentation](https://beta.reactjs.org) is most helpful
* React documentation on [composition](https://reactjs.org/docs/composition-vs-inheritance.html)
### Firebase
#### Cloud Firestore
> Our database
* [Cloud Firestore documentation](https://firebase.google.com/docs/firestore)
#### Firebase Authentication
> Our user authentication manager
* [Firebase Authentication documentation](https://firebase.google.com/docs/auth)
### MUI
> Our frontend component library
* [MUI Documentation](https://mui.com/material-ui/getting-started/overview/) 
	* Make sure you're on v5 docs and not v4 docs!
	* Generally the condensed code snippets in the documentation are enough for understanding the components, but you can click `<>` to view detailed source code in Typescript and/or Javascript
* MUI [guide](https://mui.com/material-ui/customization/how-to-customize/) to creating reusable components and utilizing app-wide theming
### Other important packages
#### React Query v3
> Hooks for fetching and managing 3rd party data (Firebase, APIs)
* [React Query v3 documentation](https://react-query-v3.tanstack.com) (We are using v3, not v4!)
* [`react-query-firebase` documentation](https://react-query-firebase.invertase.dev)
	* `react-query` v3 hooks for working with Firebase (Firebase auth, Firestore database)
#### Spritesheet animations
##### `react-responsive-spritesheet`
> Questable's current spritesheet navigation/animation package. This is pretty old and so it does not work well with modern React state
* [`react-responsive-spritesheet` documentation](https://github.com/danilosetra/react-responsive-spritesheet)
##### ReactPixi
> Future spritesheet naviation/animation package that will integrate well with React state and provide better animations
* [ReactPixi documentation](https://reactpixi.org)
#### React Router
> Client side page routing in React
* [React Router](https://reactrouter.com/en/main) documentation
## API Integrations
* [What is a REST API?](https://www.easeout.co/blog/2021-11-09-an-introduction-to-rest-apis/)
### Google Classroom API
* [GCR API documentation](https://developers.google.com/classroom/guides/get-started)
### Canvas API
* [Canvas API documentation](https://canvas.instructure.com/doc/api/index.html)
### Schoology API
* [Schoology API documentation](https://developers.schoology.com/api)
## Future Stack Options
### Next.js
> An industry-grade "extension" of React with several optimizations for more performant webapps
* [Documentation](https://nextjs.org)
### Alternate component frameworks
* Potentially [Chakra UI](https://chakra-ui.com) or [Mantine](https://mantine.dev) or even [Tailwind UI](https://tailwindui.com/components) with [Tailwind CSS](https://tailwindcss.com)