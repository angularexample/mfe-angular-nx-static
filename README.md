# mfe-angular-nx-static

MFE Example App in Angular with Static Remotes, using Nx.
The purpose is to compare s Static MFE to a Dynamic MFE.

All code is provided in the GitHub repo:

https://github.com/angularexample/mfe-angular-nx-static

It includes step-by-step instructions for creating the project.

## Compare This Code to the Dynamic MFE Code

The Dynamic MFE code is in the `mfe-angular-react-nx-dynamic` repo:

https://github.com/angularexample/mfe-angular-react-nx-dynamic

### Use Your IDE to Compare the Two Projects

You can use your IDE to compare the two projects. Do a diff or compare of the `apps` directory of each project.

## Static vs Dynamic MFE

### Static MFE

The Static MFE is the simplest form of MFE.

The connection to the remote application is established at build time.

The remote application name and URL are hardcoded in the host application.

If you change the remote application name or URL, or add a new remote, you will need to edit, rebuild, and redeploy the host application.

### Dynamic MFE

The Dynamic MFE is a more complex form of MFE.

The connection to the remote application is established at runtime.

If you change the remote application name or URL, or add a new remote, you will NOT need to edit, rebuild, and redeploy the host application. You will only need to update the host application manifest file and deploy that file.

## See the Article on Medium

You can read the article on Medium for this project:

TODO: Add link to Medium article

## If You Want to Use the Code

You can clone the repo and use the code as you see fit. Or you can follow the instructions in this article to create your own project.

In return, Please:

### Click the Star Button, and Follow the Author

* Go to the Repository https://github.com/angularexample/mfe-angular-nx-static and click the **Star** button at the top right.
* Go to my GitHub page https://github.com/angularexample and click the **Follow** button on the left side.

This will promote the repo and help others to find this solution.

## Date Published

August 22, 2025

## Versions Used

At the time of this writing, we used the latest versions provided by Nx

* Angular 20.1.0
* Nx 21.4.1

## About The Author

`JC Lango` is a UI Architect and Developer for many large-scale web applications at several well-known Fortune 500 companies.

He is an expert in **Angular** and **React** and maintains these sites at GitHub:

* **AngularExample** [https://github.com/angularexample](https://github.com/angularexample)
* **ReactJSExample** [https://github.com/reactjsexample](https://github.com/reactjsexample)

JC may be available to work remotely and can be contacted at these links:

* LinkedIn: [https://linkedin.com/in/jclango](https://linkedin.com/in/jclango)
* Email: [jobs@jclango.com](mailto:jobs@jclango.com)

## Table of Contents

* [Create the Nx Workspace](#create-the-nx-workspace)
  * [Open the Workspace in Your IDE](#open-the-workspace-in-your-ide)
  * [Create a Git Repository](#create-a-git-repository)
  * [Add the error.log Directory to the .gitignore File](#add-the-errorlog-directory-to-the-gitignore-file)
* [Add Nx Packages](#add-nx-packages)
  * [Add the Nx Package for Angular](#add-the-nx-package-for-angular)
  * [Fix the Nx Package Bugs](#fix-the-nx-package-bugs)
    * [Fix the NPM Install Error Bug](#fix-the-npm-install-error-bug)
    * [Fix the Nx Build Error Bug](#fix-the-nx-build-error-bug)
* [Generate the Angular Host App and Two Remotes](#generate-the-angular-host-app-and-two-remotes)
  * [Commit and Push the Changes for the Angular Host App](#commit-and-push-the-changes-for-the-angular-host-app)
* [Build and Run the Host Application](#build-and-run-the-host-application)
  * [Browser View of the Host Application](#browser-view-of-the-host-application)
  * [Use the Menu to Access the Remote Applications](#use-the-menu-to-access-the-remote-applications)
  * [Verify the Remote View is Provided by MFE](#verify-the-remote-view-is-provided-by-mfe)
* [Next Steps](#next-steps)

## Create the Nx Workspace

You will need to create a new empty Nx workspace, with no app or framework.

Open a terminal window, go to the base directory where you want the new workspace and run the following command:

```
npx create-nx-workspace mfe-angular-react-nx --preset=apps
```

This will create a new Nx workspace in the directory `mfe-angular-react-nx`.

* The name of the project or workspace in this case is `mfe-angular-react-nx`.
* The option `--preset=apps` will create an empty workspace with no app or framework.

When prompted, select the following options.

```
 ? Which CI provider would you like to use?
 GitHub Actions
```

### Open the Workspace in Your IDE

Using your IDE, open the workspace.

The rest of the instructions will be done in your IDE.

In your IDE, Open a terminal window and ensure the location is the root of the workspace.

Use the IDE terminal to run all the commands in this project.

### Create a Git Repository

If you use the option for `GitHub Actions` when creating the workspace,
a local Git repository will automatically be created in the workspace directory.
In that case, you can skip this step to create a Git repository.

Use your IDE to create a Git repository.

Note: Alternatively, share the project on GitHub. This will create a new repository in your GitHub account.

### Add the error.log Directory to the .gitignore File

Use your IDE to add the `error.log` directory to the .gitignore file.

## Add Nx Packages

You need the Nx package for Angular.

### Add the Nx Package for Angular

**NOTE:** The old package: `@nrwl/angular` is deprecated.

```
nx add @nx/angular
```

### Fix the Nx Package Bugs

At this time, there are two bugs in the Nx packages.
You will need to change a few things in the `package.json` file to fix them.

These bugs should be fixed in the next release of Nx.
So you should first try to run the NPM Install and Nx Build commands before making these changes.

#### Fix the NPM Install Error Bug

If you get an error when you run `npm install` in the terminal window,
you will need to change the `package.json` file, to lower the version of **jest**.

Here is the Nx Issue:

https://github.com/nrwl/nx/issues/32530

In the `package.json` file, change the following lines to this:

```
"@types/jest": "^29.5.0",

"jest": "^29.5.0",
"jest-environment-jsdom": "^29.5.0",
"jest-preset-angular": "~14.6.1",
"jest-util": "^29.5.0",
```

#### Fix the Nx Build Error Bug

If you get an error when you try to build or serve the project,
you will need to change the `package.json` file, to add a package.

Here is the Nx Issue:

https://github.com/nrwl/nx/issues/32542

Add this line to the `package.json` file, under the `devDependencies` section::

```
"@rspack/core": "1.4.11",
```

Delete the `node_modules` directory and the `package-lock.json` file.

Run `npm install` again.

Commit and push the changes.


## Generate the Angular Host App and Two Remotes

Use the Nx Angular Generator in `@nx/angular` to create the Angular host app and two remotes with this command:

```
nx g @nx/angular:host apps/host --remotes=remote1,remote2 --style=scss --e2eTestRunner=playwright --unitTestRunner=jest
```

See the Nx documentation for more information on the [Angular Host App Generator Options](https://nx.dev/technologies/angular/api/generators/host#options)

We are using the following command line options.

* `--remotes=remote1,remote2`
* `--style=scss`
* `--e2eTestRunner=playwright`
* `--unitTestRunner=jest`

The `--dynamic` option is NOT used in this case.
This means the host will have a static connection to the remote applications.

**NOTE:** The --remotes option is a comma-separated list of remote applications.
When using the Angular host generator, the remote applications will always be Angular applications.

### Commit and Push the Changes for the Angular Host App

After you create the Angular host application, commit and push the changes.

**NOTE: You may get format errors** or warnings regarding HTML or the Nx Welcome page component.
Ignore those errors until after you have completed all the steps to create the remote MFE apps.

Then test the host application by running it.

## Build and Run the Host Application

Build and run the host application and test it in the browser.

You can use the Nx Console to run the host application.

Or you can use a command in the terminal window.

```
nx run host:serve:development
```

In this example, `host` is the name of the host application.

In the Run console output, it should include the browser address.

```
 ** Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/ **
```

After you click on the link, you should see the host application running in the browser.

### Browser View of the Host Application

The browser view should have a menu with the host and remotes.

You should see the Nx Welcome page.

It will have a menu in the upper left corner.

In this case, if you have generated a host and two remotes,
the menu will have three items:

* Home
* Remote1
* Remote2

### Use the Menu to Access the Remote Applications

Try clicking on the `Remote1` or `Remote2` menu items.

You will see that each remote is accessed with routing.

The host application will be the root.
Each remote will be a child of the host application.

The remote app name will be in the URL path.
For example, the `Remote1` application URL will be:

```
http://localhost:4200/remote1
```

When you click on the `Remote1` menu item, you should see the remote application running in the browser.

When you click on the `Remote2` menu item, you should see the remote application running in the browser.

### Verify the Remote View is Provided by MFE

To verify that the remote view is provided by MFE,
open the browser Developer Tools and go to the `Network` tab.

Refresh the browser.

For each remote page that you visit, you should see a request for each of the remote applications.

For example, for the view at
`http://localhost:4200/remote1/`
the request is:

`http://localhost:4201/default-apps_remote1_src_app_remote-entry_entry_ts.js`

Webpack bundles the remote app as a single JavaScript file, and the remote application is served from its own server address.
The remote app is accessed as a script request by the host application.

The request URL for the second remote application is:

`http://localhost:4202/default-apps_remote2_src_app_remote-entry_entry_ts.js`

* In this case, **4202** is the port address for the second remote application.

Each remote application will be served from its own server address.

## Next Steps

We don't recommend using this project as a starting point for your own MFE project.

Static MFEs will defeat the primary advantage of MFEs.

You should always use dynamic MFEs for your own MFE project.
