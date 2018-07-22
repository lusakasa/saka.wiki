## Requirements For Development
* Chrome and Firefox installed on your machine
* Yarn (https://yarnpkg.com/lang/en/docs/install/)
* Any IDE of your choice that can support [Prettier](https://prettier.io/docs/en/editors.html) and [ESLint](https://eslint.org/docs/user-guide/integrations)
  * VSCode users:
    * Integration with Prettier ([VSCode Plugin](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode))
    * Integration with ESLint ([VSCode Plugin](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint))

## Download Saka
```bash
git clone https://github.com/lusakasa/saka.git;
cd saka;
yarn install;
```
## Build Saka
### Chrome
```bash
yarn run build:chrome;
# or if you want to generate an optimized production build
yarn run build:chrome:prod;
```

### Firefox
```bash
yarn run build:firefox;
# or if you want to generate an optimized production build
yarn run build:firefox:prod;
```
