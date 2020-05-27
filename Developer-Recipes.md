A collection of developer recipes for working with InvenioRDM.

# Development Setup

## RDM Instance development

In order to develop locally your RDM instance you need to follow the steps
below:

1. Cookiecutter a new instance and run:
```console
$ export FLASK_ENV=development
$ invenio-cli install
$ invenio-cli update
$ invenio-cli services
$ invenio-cli demo
```
2. In one terminal  run:
``` console
# you don't need to export FLASK_ENV=development 
# here since invenio-cli does it for you
$ invenio-cli run
```
3. In another terminal run:
``` console
$ export FLASK_ENV=development
$ invenio webpack run start
```

**NOTE**: Exporting `FLASK_ENV=development` is important as it will force
invenio webpack to symlink your assets instead of copying them over. Therefore,
webpack can watch and live reload your assets.

## Invenio react libraries development

In order to develop locally an Invenio react module, e.g
**react-invenio-deposit** you need to follow the steps below:

1. Setup your instance for local development as described in
[RDM Instance development](#rdm-instance-development)
2. Go to your local repo of `react-invenio-deposit` (`git clone git@github.com:inveniosoftware/react-invenio-deposit` if you haven't cloned it) and run the commands:
```console
$ npm run link-dist && npm run watch
```
3. Go to your `<path-to-yout-virtualenv>/var/instance/assets/node_modules`
folder and run:
```console
$ npm link react-invenio-deposit
```

4. In 2 different terminals, run the commands:

Terminal 1
```console
$ invenio webpack run start
```

Terminal 2
```console
$ invenio-cli run
```

**NOTE**: Follow the exact same steps for developing other Invenio react modules
like **react-invenio-forms**.