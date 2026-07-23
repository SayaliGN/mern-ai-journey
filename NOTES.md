1. What is Vite, and why did you choose it over create-react-app?
ans: vite is a tool that runs react and other frameworks too. To use it at the place to basic create react app is that it is easy and done automation of verious steps to create react project.
Vite is also much faster (uses modern browser features to avoid rebuilding your whole app on every change)
and is now the current industry standard, while create-react-app is considered outdated/deprecated.

2. What does npm install actually do?
ans: npm is node package manager, installs multiple tools, frameworks and dipendences that will be required to develope and run react project. it reads the list of needed packages from package.json and downloads them into node_modules.

3.What's the difference between dependencies and devDependencies in package.json?
ans: dependencies = packages your app needs to actually run, even after it's deployed/live (e.g., react, react-dom)
devDependencies = packages only needed while you're developing — like the linter (ESLint) or Vite itself — not needed once the app is built and running for real users.

4.What's the difference between Git and GitHub?
ans: Github: is the website on which our git repositeries are present or hosted.
git: is a tool using which we can keep the trac of our code history, which is hosted on github.

5. Walk me through your typical Git workflow" (add → commit → push)
ans: add: is the staging our chages to git.
commit: staged changes are confirmed with proper message or title of what chages have been made in code.
push: saving the new changes at the git repo on git hub which can be tracked anytime.

6. What is .gitignore and why do you need it?
ans: .gitignore is something that has files which we don't want to push to github e.g npm modules as it is too big and can be install anytime and it no need to be tracked.

7. What is localhost? What is a port?
ans: localhost is our local computer or local machine that that act as a hosting machine and vite has default port to run on 5173. and a port = a specific 'door number' on that computer a program listens on — Vite happens to default to 5173.

8. What's HMR, and why does it matter for developer productivity?
ans:  HMR is hot module replacement, it shows changes you made as the output without reloading whole page but on with the part where changes have been made.


