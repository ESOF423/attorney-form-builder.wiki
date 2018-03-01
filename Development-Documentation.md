
# Installation
Install [nodejs](https://nodejs.org/en/) and ensure it is installed correctly:
```
$ node -v
```

Install [yarn](https://yarnpkg.com/en/docs/install) and ensure it is installed
```
$ yarn -v
```

Install node dependencies
```
$ yarn && yarn install --production=false
```

Run tests
```
$ yarn test
```

# Building and Running
Start webpack
```
yarn dev
```

Start express server
```
yarn serve
```

# Updating on server

```shell
ssh <username>@server.redstonelab.net # ssh into the server
cd /var/www/html # go to the html directory
sudo ./update.sh # run the update script
```

# Bug reporting
To report bugs, go to the "issues" link on this Github page. 