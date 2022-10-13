To get started working on the Omni server, `cd` into a directory where you keep your project folders, then clone this repository:

```
git clone https://github.com/ApexDevelopment/Omni
cd Omni
```

Install the NPM dependencies:
```
npm install
```

If you are working on a small fix or change, you may work directly on the `main` branch. If you are making significant changes, like adding a feature, changing the API, or doing a large refactoring, create a new branch:
```
git checkout -b my-branch-name
```

The recommended editor for working on Omni is VS Code. Start VS Code in the current directory using this command:
```
code .
```

Once you are done making your changes, switch back to the `main` branch and merge them:
```
git checkout main
git merge my-branch-name
``` 

You can also do all of these steps using VS Code's very good built-in source control. See [this article from Microsoft](https://code.visualstudio.com/docs/sourcecontrol/overview), which includes details about how to resolve merge conflicts.