# SimpTasks

## Description

SimpTasks is the Angular frontend for my LearningTaskProject API. The project started as a C# console task list. By the time I began the frontend, the API already handled users, tasks, and JWT authentication. I started with an app icon, a home page, and an authentication service whose first API call was for account registration. [LearningTaskProject backend](https://github.com/bdaluz/LearningTaskProject)

The app has forms for account registration, login, and password reset by email. The protected dashboard lets users create, edit, and delete their own tasks and mark them as complete or pending. The profile page is still a placeholder.

This project was also my introduction to several Angular concepts, including parent-child component communication, dependency injection, Observables, and the separation of responsibilities between components and services.

## Instructions

### Set up the API

Follow the backend setup instructions to configure SQL Server, apply the database migrations, and run the API with the `https` launch profile. The frontend expects the API at `https://localhost:7202/api`. The backend allows requests with credentials from `https://localhost:4200`. [Backend setup instructions](https://github.com/bdaluz/LearningTaskProject#instructions)

Open [Swagger UI](https://localhost:7202/swagger) in the same browser you will use for the frontend and verify that the browser trusts the API certificate. On Windows or macOS, use `dotnet dev-certs https --trust` if needed. On Linux with .NET 8, follow the certificate trust steps for your distribution and browser. [ASP.NET Core HTTPS setup](https://learn.microsoft.com/en-us/aspnet/core/security/enforcing-ssl?view=aspnetcore-8.0)

To try password reset by email, configure SMTP in the backend and set `ClientSettings:WebAppUrl` to `https://localhost:4200`.

### Run the frontend

Use Node.js 18.20.x with npm for compatibility with Angular 16.2. Node.js 18 has reached end of official support. [Angular version compatibility](https://angular.dev/reference/versions) · [Node.js release status](https://nodejs.org/en/about/previous-releases)

Install `mkcert` for your operating system. The `mkcert -install` command creates a local certificate authority if needed and adds its certificate to your system’s trust store so your browser can trust the certificates it issues. The Angular dev server expects a certificate and key at the paths below. Both files are generated locally and ignored by Git. [mkcert installation](https://github.com/FiloSottile/mkcert#installation)

From the frontend repository root, run the following commands.

```sh
npm ci
mkdir certssl
mkcert -install
mkcert -cert-file certssl/localhost+2.pem -key-file certssl/localhost+2-key.pem localhost
npm start
```

Open [SimpTasks](https://localhost:4200/), create an account, and log in to open the dashboard.

Use `npm run build` to generate the frontend bundle in `dist/learning-task-project-frontend/`. The API URL is currently set to `localhost` in `src/environments/environment.development.ts`, which both API services import directly.

## Decisions

**I kept session handling in the authentication service and interceptor.** On login, the frontend stores the access token in `sessionStorage` and fetches the user's profile. The API sends the refresh token in an `HttpOnly` cookie. Angular route guards decide whether the user can open pages such as `/dashboard`. I found guards especially useful because they gave navigation rules a clear place in the app. A later change moved session restoration into `APP_INITIALIZER` so the initial profile check could finish before the app made navigation decisions. [Angular route guards](https://angular.dev/guide/routing/route-guards)

**I fixed a logout bug in the token refresh flow.** I tested sessions with short-lived access tokens. When the API returned `401`, the interceptor tried to refresh the token and repeat the original request. I remember getting logged out in some cases even though the refresh had succeeded, and I had trouble tracking down the cause. The fix moved `catchError` before `switchMap`. That way, a refresh failure reaches the logout handler, while an error from the retried request, such as a validation error, goes back to the component. [Commit `bb78b03`](https://github.com/bdaluz/LearningTaskProjectFrontend/commit/bb78b0396d3a3d933fb91e91789ba5424261238d) · [RxJS `catchError`](https://rxjs.dev/api/operators/catchError)

**I added automatic saving to task cards.** I remember an earlier version with a button to apply edits. The first committed dashboard already saved changes when a field lost focus or after two seconds without typing. I later moved that interaction into the task card, which emits events to the dashboard. The dashboard calls the API and displays the result. A later change kept the text in the new-task card until the API confirmed that the task had been created.

**I based the design on sticky notes.** I pictured each task as a reminder stuck to a fridge. That idea shaped the task cards and the home page. I made the home page image by placing the app's own task interface on a picture of a fridge.

## Resources

- [Angular HTTP interceptors](https://angular.dev/guide/http/interceptors)
- [Angular reactive forms](https://angular.dev/guide/forms/reactive-forms)
- [RxJS `switchMap`](https://rxjs.dev/api/operators/switchMap)
- [JWT bearer authentication in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication?view=aspnetcore-8.0)
