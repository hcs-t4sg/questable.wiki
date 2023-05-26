- [Current State of Questable (May 2023)](#current-state-of-questable-may-2023)
  - [SWE](#swe)
  - [Strategy/outreach/deployment](#strategyoutreachdeployment)
- [Future Considerations](#future-considerations)
  - [SWE](#swe-1)
    - [Large functionality additions](#large-functionality-additions)
    - [Small functionality improvements/bugfixes](#small-functionality-improvementsbugfixes)
  - [Product](#product)
  - [Strategy/outreach/deployment](#strategyoutreachdeployment-1)

This page contains information about the current state of Questable as of May 2023 and potential considerations for future development. Any T4SG members interested in leading a Questable-related project (semester of SWE development, semester of Product development, etc) should consult this page for ideas and update this page with additional ideas after the project.

---

## Current State of Questable (May 2023)

### SWE

After two semesters of development as a T4SG semester project (Fall 2022 and Spring 2023), Questable has reached a functional MVP1 stage with several different functionalities. You can find a video demonstration and explanation in the project `.README`.

### Strategy/outreach/deployment

## Future Considerations

### SWE

There is still significant room for improvement and addition to Questable's features. The codebase has been extensively documented with several recommendations for refactoring and streamlining code, searchable under the `TODO` keyword. Additional ideas for functionality are documented in the Github Issues or the Backlog section of the Questable [Project Board](https://github.com/orgs/hcs-t4sg/projects/1). Finally, below is a (non-exhaustive) list of technical improvements to be made.

#### Large functionality additions

- Improving Questable's performance by utilizing new React server components or migrating React to a SSR (server-side rendering)-capable framework like Next.js
- Writing [Firebase security rules](https://firebase.google.com/docs/rules) to enhance data security in Questable; right now, a savvy user could access and edit any data in the database. Alternatively, data security could be improved by a dedicated backend as described below:
- Developing a centralized version of Questable with a dedicated backend server, which would simplify repeatable refresh logic (by allowing repeatables to be refreshed routinely on server) and also significantly improve data security in Questable. Notably, although data security issues could potentially be solved with Firebase security rules, sensitive variables like API keys and secrets are sent to the user as part of the client bundle (since querying Google Classroom and Firebase occurs on the client), and therefore these variables can be accessed in console.
- Additional gamification elements:
  - Player stats and corresponding mechanics: Health points (HP), Magic points (MP), attack, defense, weapons/armor, boss fights, etc. These mechanics aren't strictly necessary for the app's functionality, but can increase its fun factor a lot (which will in turn increase our impact!)
  - A simple level/combat system, details of which can be found in Questable's [original project proposal](https://docs.google.com/document/d/1zEYQ_8ralRbhlfwCbdIvLIlCnB7eBjLtU0hESD7DCA8/edit?usp=sharing)
  - Using a wider set of sprites to represent tasks/quests (i.e. enemies to defeat, treasure chests to find, materials to gather) with accompanying gamified flavortext for tasks corresponding to the sprite (e.g. "Protect the villagers and slay the goblin king" for a task represented by a goblin sprite)
- Shop page expansion:
  - Adding more purchaseables: Custom UI themes, backgrounds/settings for player avatars, player pets to be displayed alongside the avatar, a wider range of avatar outfits and accessories
- A user notifications section that aggregates updates (such as task confirmations, task completions, messages, forum posts, etc) across all classrooms
- Functionality to export print-outs of character profiles, task lists, and maybe a "class picture" of all players in the classroom, which would enable teachers to run Questable in an "analog" manner for students without access to internet devices
- Additional API integrations with other educational LMSs (Canvas, Schoology, etc) to provide similar functionality as the GCR integration
- Finishing the mobile layout optimization

#### Small functionality improvements/bugfixes

- Rewriting database mutations in the `mutations/` folder to use Firebase **transactions** where necessary, which would help avoid race conditions
- Expanding the repeatable refreshing functionality to:
  - Correct a bug that fails to account for timezone changes (see codebase annotation in `repeatables.ts`)
  - Allow teachers to specify the repeatable refresh period
  - Allow teachers to set the master timezone of a classroom to standardize repeatable refresh times
- Streamlining/rewriting the Google login flow so that both user login to Questable and connection to the Google Classroom API follow the same workflow. This may be done using the [OAuth token](https://firebase.google.com/docs/auth/web/google-signin) obtained from Firebase login.
- Adding functionality which denies GCR-associated tasks if there is no corresponding submission in GCR
- Expanding streaks functionality. At the moment, streaks are only the total number of repeatable completions. Like Snapchat streaks, streaks should reset if the student doesn't complete a repeatable for some amount of time.
- Additional API functionality: Ability to submit assignments to LMS directly through Questable, or ability to auto-complete on Questable upon submission in LMS
- Standardizing the positioning of the page background to fix a weird zooming effect that happens due to the appearance of the page scrollbar; this may be done by using a custom scrollbar package to have the scrollbar be superimposed instead
- Editing the page routing logic to fix bugs that prevent the browser back button from working correctly in some places (like going back from the Classroom page to the Questable homepage, or going back from a certain post category in the Forum page to a previous post category)
- Simplifying classroom join codes to be 5 or 6-character alphanumerics instead of long Firestore document IDs. This can be done using a hash table of some sort. This will also prevent exposure of document IDs which can be problematic
- Functionality for teachers to give assignments to subsets of students, or removing the deprecated `assigned` array from the database structure and mutation logic since would otherwise not be needed
- Adding sprite animations for avatars and other rendered sprites. This would require improving our sprite rendering logic so that rendered sprites are dynamic and state responsive, or switching to a more robust sprite animation package like `react-pixi`
- Simple operational improvements like allowing students to leave classrooms or delete their accounts

### Product

Where can questable ui be improved?
Initial thoughts from Matthew

- The language we use to represent tasks/repeatables to students versus teachers. Are we making the language clear enough for teachers to operate, and is there enough gamification on the student end? (For example, we should probably refer to tasks as "quests" a lot more on the student end to make it feel more fun)
- Where we keep certain pieces of functionality in the webapp so that they're intuitive to access (ex: editing profile section should probably be an option for the large profile card itself and not tucked away in settings)
- The organization of some of our UIs. Examples:
  - as we add more items to shop we will probably need to rethink the ui
  - We made some hasty decisions on separating different tables (e.g. 3 tables for task requests, repeatable requests, and custom shop purchases in teacher's Requests page) that are probably worth revisiting
- Optimizing mobile layout

### Strategy/outreach/deployment
