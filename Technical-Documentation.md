- [Overview of system components](#overview-of-system-components)
  - [Google account](#google-account)
  - [Github repository](#github-repository)
  - [Firebase projects (User authentication, database)](#firebase-projects-user-authentication-database)
  - [Vercel project](#vercel-project)
  - [Github account](#github-account)
  - [Google Cloud project](#google-cloud-project)

This page provides critical operational information for team leads overseeing the technical development of Questable. Although this information is primarily technical, both the project manager and senior software engineer should read this page.

For references related to Questable's tech stack, see the **Stack References** page. The rest of this page assumes you have a general understanding of the different stack components and how they fit together.

The **Technical Onboarding** page provides instructions for SWEs working Questable to set up their development environment and familiarize themselves with the codebase. Questable's technical lead should direct SWEs to that page and also consult that page themselves.

---

## Overview of system components

Questable utilizes a diverse set of platforms in its operation, development, and maintenance. Team leads on Questable-related T4SG projects will need access to all of these accounts; please email matthewsu@college.harvard.edu for access. Below is important information regarding each of these components and how to utilize them in the development process.

### Google account

Questable has a central Google (@gmail) account that links to all other resources. Please contact T4SG DOEs for the login and be **extremely careful** to keep it secure.

The Google account also has access to the Questable Google Drive folder, which contains all other documentation, important files, and Questable-related resources. Access to the folder is restricted, but T4SG DOEs should share the folder with any T4SG members working on Questable.

Finally, the gmail account should be checked regularly as it receives all alerts related to the stack components below. If adding new components to Questable's system, direct any important alerts/notifications to this account.

### Github repository

The `main` branch is the primary **development** branch, and the `prod` branch is for the **production deployment** at [questable.vercel.app](https://questable.vercel.app). Pushes to the `prod` branch will automatically trigger redeployments to the live website, so be careful when updating this branch!

Before updating `prod`, features should be all merged into `main` and tested extensively. This includes running a test build with `npm run build` and `npm run serve` to simulate the production build and ensure no external connections (ex: API connections) break. After extensive testing, `prod` can be updated by merging from `main` and pushing. Finally, the production database should be updated with any critical changes made to the development database (more information below).

During development, store sensitive data (such as API keys and secrets) as environment variables (such as in `.env.local` or `.env.production.local`, Google "Vite environment variables" for more info) and avoid pushing any sensitive information directly to the Github repo. This should be emphasized to any SWEs working with any of these data.

As of May 2023, the code files are thoroughly documented via comments/annotations in individual files; please update and contribute to this documentation as you expand Questable's codebase.

### Firebase projects (User authentication, database)

Questable uses Firebase for its user authentication and database (Firestore database). The projects can be accessed at the [Firebase console](https://console.firebase.google.com).

Firestore databases do not have enforced schemas, so Questable maintains a database diagram on [Lucid](https://lucid.app/lucidchart/invitations/accept/inv_266a2ab9-176a-48f3-a437-fe2826087282), which can be edited by logging in with the Questable Google account. Since there is no enforcement of a database schema in Firestore, it is **critical** to update and strictly follow the database diagram as development progresses.

Questable has two separate Firebase projects: A `questable-dev` project strictly for development and a `questable-prod` project utilized by the live production deployment. The `.env.local` file contains environment variables connecting to `questable-dev` and should be downloaded from Google Drive and placed in the project folder per instructions in **Technical Onboarding**. The Production Variables file in the same folder **should not be utilized in development** and is only for manually updating the environment variables in Vercel if needed (see below).

When updating the `prod` branch to push a new update to the live deployment, it is important to also update `questable-prod` with any changes that were made to `questable-dev`. Notably, this includes creating on `questable-prod` any [Firestore indexes](https://firebase.google.com/docs/firestore/query-data/indexing) that were created on `questable-dev`.

As of May 2023, the live deployment of Questable is not actively being used by classrooms, so it is permissible to erase the database in `questable-prod` if a change in database structure is needed. But once Questable reaches commercial/real-world deployment, any differences between old and new database structure in `questable-prod` should be accounted for in the code, and any changes to the database must be done **without losing user data**.

### Vercel project

Questable has a Vercel account for managing its live deployment ([questable.vercel.app](https://questable.vercel.app)). Any pushes to `prod` will automatically trigger a new deployment. If an update to `prod` includes additions/modifications to environment variables, make sure to **update the deployment's environment variables accordingly in Vercel**. The Production Environment Variables document in Google Drive contains the environment variables for the production deployment. Please update this document if any modifications or additions are made.

### Github account

Questable's Github account has access to the codebase but is mainly just a placeholder account to enable Vercel to read from Questable's git repository for the production deployment.

### Google Cloud project

Questable utilizes Google Cloud API services to connect to the Google Classroom API as part of its functionality. The Google Cloud project is accessible at [cloud.google.com](https://cloud.google.com) by logging in with the Google account. The project handles the "Sign In with Google" button in the app settings and the Google Classroom-related functionality (creation and mass processing of Google Classroom-linked tasks). As of May 2023, both development and production versions of Questable connect to this project for the aforementioned functionality.

Note that the aforementioned functionality (in-app Google Sign-In button, GCR integration) controlled by the Google Cloud project is **different** from the functionality for users to **sign in to Questable with a Google account**. That functionality is part of the Firebase authentication workflow and is configured in the two Firebase projects (see above). Future development of Questable could involve consolidating its separate Google connections into one system.
