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

**NOTE**: Exporting `FLASK_ENV=development` is important as it will force
invenio webpack to symlink your assets instead of copying them over. Therefore,
webpack can watch and live reload your assets.

## Invenio react libraries development

In order to develop locally an Invenio react module, e.g
**react-invenio-deposit** you need to follow the steps below:

1. Setup your instance for local development as described in
[RDM Instance development](#rdm-instance-development)

2. Setup your local react repository (we choose `react-invenio-deposit` for the example, but replace it by the repository of your choice):

```console
$ git clone git@github.com:inveniosoftware/react-invenio-deposit
$ cd react-invenio-deposit
$ npm install
$ npm run-script build
```

3. Link the distribution and rebuild it on code changes:

```console
$ npm run link-dist && npm run watch
```

4. Go to your instance's `node_modules/` folder (`<path-to-your-virtualenv>/var/instance/assets/node_modules`) and run:

```console
$ npm link react-invenio-deposit
```

5. Back in your instance's root folder with its virtualenv activated, run:

```console
$ invenio webpack run start
```

**NOTE**: Follow the exact same steps for developing other Invenio react modules
like **react-invenio-forms** for instance.