This page is for documenting notable bugs and solutions encountered during Questable's development process!

---
## `console.log(stateVariable)` not displaying correct value
You might be logging in the wrong spot. Logging the value of a state variable inside the `useEffect()` hook will log the state variable value in the current render, before the state variable is updated and the component rerenders! Log outside the hook instead before the return statement. See more info [here](https://jsramblings.com/are-you-logging-the-state-immediately-after-updating-it-heres-why-that-doesnt-work/)