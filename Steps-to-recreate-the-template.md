Step through the following to recreate the template.
1. Prerequisites - install the following.
    1. [NodeJs](https://nodejs.org)
    2. [Yarn](https://yarnpkg.com/lang/en/)
    3. [VSCode](https://code.visualstudio.com/)
        1. Install following VSCode extensions:
        ```
        {
          "recommendations": [
            "dbaeumer.vscode-eslint",
            "orta.vscode-jest",
            "msjsdiag.debugger-for-chrome",
            "jpoissonnier.vscode-styled-components"
          ]
        }
        ```

1. Bootstrap a react project with [create-react-app](https://create-react-app.dev/docs/adding-typescript/) using the following command. It will create the project with TypeScript support. 

    `yarn create react-app my-app --template typescript`

1. Install libraries.

    `yarn add axios redux react-redux react-router-dom @types/react-router-dom styled-components @types/styled-components react-router @types/react-router redux-thunk connected-react-router history`

1. Install Typescript type information for the libraries installed.

    `yarn add @types/react-router-dom @types/styled-components`

1. Add support for end-to-end testing using [Cypress](https://www.cypress.io/).

    1. Install Cypress

        `yarn add -D cypress`
    1. In the `scripts:{...}` section of `package.json`, add following.

        `"cypress:open": "cypress open"`
    1. Run following command which upon first run will create a folder named 'cypress' in the root project folder.

        `yarn run cypress:open`
    1. Delete all the files/folders inside folder `cypress/integration`.
    1. Copy `cypress/tsconfig.json` from this template project to your project.

1. Create-react-app comes with ESLint support. Extend the lint rules with [eslint-config-airbnb](https://www.npmjs.com/package/eslint-config-airbnb).
    1. `yarn add -D prettier eslint-config-prettier eslint-plugin-prettier eslint-plugin-cypress `

1. Copy the following files/folders from this template project to the newly created project.
    1. `.vscode`
    2. `.eslintrc.json`
    3. `.prettierrc`

1. Setup support to [analyze the bundle size](https://create-react-app.dev/docs/analyzing-the-bundle-size/).