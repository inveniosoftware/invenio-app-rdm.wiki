A collection of recipes for developers of InvenioRDM.

## RDM Instance development

In order to develop locally your RDM instance you need to follow the steps
below:

1. Cookiecutter a new instance and run:
```console
$ export FLASK_ENV=development
$ invenio-cli install
$ invenio-cli services
$ invenio-cli demo
```
2. In the same terminal run:
``` console
$ invenio-cli run
```
3. In another terminal run:
``` console
$ pipenv shell
(my-site)$ export FLASK_ENV=development
(my-site)$ invenio webpack run start
```

**NOTE**: Exporting `FLASK_ENV=development` is important as it will force
invenio webpack to symlink your assets instead of copying them over. Therefore,
webpack can watch and live reload your assets. Before you run one of the
invenio-cli commands `install` or `update` you **MUST** ensure that in your
terminal the `FLASK_ENV` variable is set to `development`!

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
$ npm run build
```

3. Link the distribution and watch code changes:

```console
$ npm run link-dist && npm run watch
```

4. Go to your instance's `node_modules/` folder (`<path-to-your-virtualenv>/var/instance/assets/node_modules`) and run:

```console
$ npm link react-invenio-deposit
```

5. Back in your instance's root folder with its virtualenv activated, stop and
run again:

```console
$ export FLASK_ENV=development
$ invenio webpack run start
```

**NOTE**: Follow the exact same steps for developing other Invenio react modules
like **react-invenio-forms** for instance.