# Git guideline

## git branch

The name of the branch succinctly describes its purpose. Certain rules must be followed:

- The name must start with the ticket number it resolve, followed by a backslash and the purpose of the branch
- The name must be less than 50 characters
- The name must respect the kebab-case convention (the words must be in lower case and linked by hyphens “-“);

example:

`PRES-113/update-homepage-banner-title`

## pull request

The only way to merge in the following branchs: `main` `pprod` `dev` is by creating a pull request and ask for a review from another team member.

You can link Jira tickets directly in the comment of the pull request, see [Jira-and-Github-integration](./Jira-and-Github-integration)

## Commit

### The perfect commit

A good commit message should let you know what changed and why. The how, does not have to be explained. Reading the code and highlighting the changes via a diff is self-explanatory.

We are using the following format for our commit, based on the angular standard:

```git
[type](<scope>): <subject>

<description>

<footer>
```

### Type of commit

`build`: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)

`chore`: Updating grunt tasks etc; no production code change

`ci`: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)

`wip`: Work in progress

`feat`: A new feature

`fix`: A bug fix

`perf`: A code change that improves performance

`refactor`: A code change that neither fixes a bug nor adds a feature

`style`: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)

`docs`: Documentation only changes

`test`: Adding missing tests or correcting existing tests

`revert`: Revert of previous change


### Scope

A scope may be provided to a commit's type, to provide additional contextual information and is contained within parenthesis, e.g., "feat(parser): add ability to parse arrays".

### VScode

You can use the plugin Commit Message Editor

and add the following to your `setting.json` file:

```
 //commit-message-editor
  "commit-message-editor.staticTemplate": [
    "[feat]: Short description",
    "",
    "Message body",
    "",
    "Message footer"
  ],
  "commit-message-editor.dynamicTemplate": [
    "{type}{scope}: {description}",
    "",
    "{body}",
    "",
    "{breaking_change}{footer}"
  ],
  "commit-message-editor.tokens": [
    {
      "label": "Type",
      "name": "type",
      "type": "enum",
      "description": "Type of changes",
      "options": [
        {
          "label": "---",
          "value": ""
        },
        {
          "label": "build",
          "description": "Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)"
        },
        {
          "label": "chore",
          "description": "Updating grunt tasks etc; no production code change"
        },
        {
          "label": "ci",
          "description": "Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)"
        },
        {
          "label": "docs",
          "description": "Documentation only changes"
        },
        {
          "label": "feat",
          "description": "A new feature"
        },
        {
          "label": "fix",
          "description": "A bug fix"
        },
        {
          "label": "perf",
          "description": "A code change that improves performance"
        },
        {
          "label": "refactor",
          "description": "A code change that neither fixes a bug nor adds a feature"
        },
        {
          "label": "revert"
        },
        {
          "label": "style",
          "description": "Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)"
        },
        {
          "label": "test",
          "description": "Adding missing tests or correcting existing tests"
        }
      ]
    },
    {
      "label": "Scope",
      "name": "scope",
      "description": "A scope may be provided to a commit’s type, to provide additional contextual information and is contained within parenthesis, e.g., \"feat(parser): add ability to parse arrays\".",
      "type": "text",
      "multiline": false,
      "prefix": "(",
      "suffix": ")"
    },
    {
      "label": "Short description",
      "name": "description",
      "description": "Short description in the subject line.",
      "type": "text",
      "multiline": false
    },
    {
      "label": "Body",
      "name": "body",
      "description": "Optional body",
      "type": "text",
      "multiline": true,
      "lines": 5,
      "maxLines": 10
    },
    {
      "label": "Breaking change",
      "name": "breaking_change",
      "type": "boolean",
      "value": "BREAKING CHANGE: ",
      "default": false
    },
    {
      "label": "Footer",
      "name": "footer",
      "description": "Optional footer",
      "type": "text",
      "multiline": true
    }
  ],
  "sync.gist": "cd5eabaac0499790f1cc79dee56cf976",
  "javascript.updateImportsOnFileMove.enabled": "always",
  "typescript.updateImportsOnFileMove.enabled": "always",
  "[json]": {
    "editor.defaultFormatter": "vscode.json-language-features"
  },
  "diffEditor.ignoreTrimWhitespace": false,
  "remote.SSH.remotePlatform": {
    "10.64.84.45": "linux",
    "10.64.19.220": "linux",
    "10.64.4.133": "linux",
    "pprod": "linux",
    "prodwp": "linux",
    "servicemachine": "linux"
  },
  "security.workspace.trust.untrustedFiles": "open",
  "[html]": {
    "editor.defaultFormatter": "vscode.html-language-features"
  },
  "editor.experimental.stickyScroll.enabled": true
  //Commit-message-editor
```

to help you with the commit norm.