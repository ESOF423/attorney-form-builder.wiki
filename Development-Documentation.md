# Installation of project

1. Install [nodejs](https://nodejs.org/en/)
2. Install [yarn](https://yarnpkg.com/en/)
3. Clone project `git clone https://github.com/ESOF423/attorney-form-builder`
4. Install project dependencies `yarn install && yarn install --production=false`


# Running the project
attorney form builder uses react as a front end framework, so it must be preprocessed with babel. To start this preprocessing run
```
yarn dev
```

the node express server must also be started
```
yarn serve
```

now you can simply navigate to http://localhost:8080 to view the application

you can also run
```
yarn test
```
to start the tests