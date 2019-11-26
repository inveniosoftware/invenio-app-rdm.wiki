# InvenioRDM Installation Guide (preview)


## TL;DR

**What will I be doing?**

You will follow a set of simple commands (**only four!**) that will allow you to deploy an InvenioRDM instance with a development environment. Yes the guide has more than four commands, but those are for completeness or customization, with four you have an up and running instance.

**What shall be the outcome?**

You should have an instance with ten records that you can query through the API.

**What should I be testing?**

You should test the deployment process of a development environment, the commands work and produce the expected output. Note that there are some small known issues, these are noted at the end of each section. Finally, know that the datamodel is just a preliminary one; there will be some time to discuss it in January at the collaborators meeting: make sure to sign up so you can give your input!

## Install the CLI

You can install and manage your InvenioRDM instance by using the new `Invenio CLI`. The package is available in [PyPI](https://pypi.org/project/invenio-cli/) and you can install it using `pip`:

``` console
$ pip install invenio-cli
```

*Note: The CLI is still in alpha release. The recommended version is currently **v1.0.0a5** (upcoming). If you are using `pipenv`, it means running: `pipenv install --pre invenio-cli`.*

For completeness, you can find below the list of commands and options provided by the CLI. However, this document will guide you through all the steps needed to run your instance, and even perform a simple customization.

``` console
$ invenio-cli --help
Usage: invenio-cli [OPTIONS] COMMAND [ARGS]...

  Initialize CLI context.

Options:
  --flavour [RDM]
  --help           Show this message and exit.

Commands:
  build    Locks the dependencies and builds the corresponding docker images.
  destroy  Removes all associated resources (containers, images, volumes).
  init     Initializes the application according to the chosen flavour.
  run      Starts the application server.
  setup    Sets up the application for the first time (DB, ES, queue, etc.).
  upgrade  Upgrades the current application to the specified newer version.

```

## Bootstrap your instance

For now, the only available flavour is RDM (Research Data Management). In the future, there will be others, for example ILS (Integrated Library System).

### Initialize your file system

Running the `init` command and passing the requested configuration values will create the necessary files and folders in your working directory.

The CLI will require the following data:
- Project name: Title of your project with space allowed (project name for humans)
- Project short name: Hyphenated and lowercased title or one word (project name for machine)
- Project website: URL where the project will be deployed
- Github repository: Repository in format `<owner>/<code repository>`
- Description: Short description of project
- Author name: Your name or that of your organization
- Author email: Email for communication
- Year: The current year
- One of the three available storage systems: postgresql (default), mysql or sqlite
- The version of Elasticsearch: 7 (default) or 6

And finally, it will generate a test private key.

``` console
$ invenio-cli --flavour=RDM init
Initializing RDM application...
project_name [My Site]: Demo RDM
project_shortname [demo-rdm]: 
project_site [demo-rdm.com]: 
github_repo [demo-rdm/demo-rdm]: 
description [InvenioRDM Demo RDM Instance]: InvenioRDM Demo Instance
author_name [CERN]: 
author_email [info@demo-rdm.com]: 
year [2019]: 
Select database:
1 - postgresql
2 - mysql
3 - sqlite
Choose from 1, 2, 3 (1, 2, 3) [1]: 1
Select elasticsearch:
1 - 7
2 - 6
Choose from 1, 2 (1, 2) [1]: 2
-------------------------------------------------------------------------------

Generating SSL certificate and private key for testing....
Can't load /home/ppanero/.rnd into RNG
140087695000000:error:2406F079:random number generator:RAND_load_file:Cannot open file:../crypto/rand/randfile.c:88:Filename=/home/ppanero/.rnd
Generating a RSA private key
...........................++++
...........................................++++
writing new private key to 'docker/nginx/test.key'
-----
-------------------------------------------------------------------------------
$ ls -la
.
..
.invenio
demo-rdm/
```

As it can be seen the CLI not only created the instance directory but also a `.invenio` file. This file contains some configuration needed for the CLI. Mainly the flavour (RDM) and the absolute path where the instance was initialized.

**Note**: You may be prompted with `You've downloaded /home/<username>/.cookiecutters/cookiecutter-invenio-rdm before. Is it okay to delete and re-download it? [yes]: `. Type `yes` and press enter in that case. This will download the latest cookiecutter template.

Finally, observe the generated files. A full description of each of them can be found in the [invenio-cli RFC](https://github.com/inveniosoftware/rfcs/pull/4)
``` console
$ ls -la demo-rdm/
.
..
docker/
docker-compose.full.yml
docker-compose.yml
Dockerfile
Dockerfile.base
docker-services.yml
invenio.cfg
Pipfile
README.rst
scripts/
static/
```
**Note**: The `scripts` folder is there temporarily. It will disappear in upcoming versions. Instead all functionality will be ported to the CLI itself.

**Known issues**:

- If the instance folder already exists, cookiecutter will only detect it at the end ([#21](https://github.com/inveniosoftware/invenio-cli/issues/21)).
- If an instance was already created in the same folder, the CLI will not be able to override the configuration ([#20](https://github.com/inveniosoftware/invenio-cli/issues/20)).

## Deploy your instance

The CLI supports two deployment modes: development and *semi*-production. This document will focus on deploying a development instance. 
However, unless specified, a *semi*-production instance could be deployed by changing the `--dev` flag to `--prod`.

### Build the docker images

No matter which environment you are building, at first you will want to lock the dependencies. For that the `--lock` flag is passed. This will create a 
lock file with the current version of the dependencies, allowing you to control them using some version control technology.

To build the images needed for a development environment, the `--dev` flag is used. This will build the images specified in the `demo-rmd/docker-compose.yml`. 
In addition, we need to add ``--pre`` in order to allow pipenv to install alpha releases, since many InvenioRDM packages are now in this phase. If you are running the ``--prod`` build, be patient, the docker images might take some time to build. In future versions we will improve the experience of this step.

**Note**: Because we are building a development environment, some dependencies are assumed to be installed on your computer. Namely: a C compiler (via devtools typically), python development headers (python-dev or python-devel depending on your OS for instance) and nodejs (tested with v10.16.3+) + npm (tested with 6.9.0+). The following output has been shortened to improve readability.

``` console
$ invenio-cli build --dev --pre --lock
Building RDM application...
Locking dependencies...
[...]
Bootstrapping development server...
[...]
Successfully installed demo-rdm
[...]
Created, installed and built webpack project.
Creating development services...
Creating network "demordm_default" with the default driver
Creating demordm_mq_1 ... 
Creating demordm_es_1 ... 
Creating demordm_cache_1 ... 
Creating demordm_db_1 ... 
Creating demordm_es_1 ... done
Creating demordm_cache_1 ... done
Creating demordm_db_1 ... done
Creating demordm_cache_1
```

**Note**: both `--dev` and `--lock` are enabled by default. They have been used for completeness.

As a result, four images (Redis, PostgreSQL, RabbitMQ and Elasticsearch) have been built.

### Run the instance

Once the images have been built, they just need to run. For that, the `run` command is executed. Use `--bg` to run the containers in detached mode, to avoid the flood of logs.

``` console
$ invenio-cli run --dev --bg
Starting/Stopping server for RDM application...
Starting demordm_mq_1 ... 
Starting demordm_mq_1
Starting demordm_es_1 ... 
Starting demordm_es_1
Starting demordm_cache_1 ... 
Starting demordm_cache_1
Starting demordm_db_1 ... 
Starting demordm_cache_1 ... done
Courtesy Notice: Pipenv found itself running within a virtual environment, so it will automatically use that environment, 
    instead of creating its own for any project. You can set PIPENV_IGNORE_VIRTUALENVS=1 to force pipenv to ignore that environment and create its own instead. 
    You can set PIPENV_VERBOSITY=-1 to suppress this warning.
Courtesy Notice: Pipenv found itself running within a virtual environment, so it will automatically use that environment, instead of creating its own for any project. 
    You can set PIPENV_IGNORE_VIRTUALENVS=1 to force pipenv to ignore that environment and create its own instead. You can set PIPENV_VERBOSITY=-1 to suppress this warning.
[2019-10-11 15:09:04,273] DEBUG in entrypoint: Loading config for entry point invenio_app_rdm = invenio_app_rdm.config
 * Environment: development
 * Debug mode: on
[2019-10-11 15:09:06,093] DEBUG in entrypoint: Loading config for entry point invenio_app_rdm = invenio_app_rdm.config
 * Running on https://127.0.0.1:5000/ (Press CTRL+C to quit)
 * Restarting with stat
[2019-10-11 15:09:10,803] DEBUG in entrypoint: Loading config for entry point invenio_app_rdm = invenio_app_rdm.config
 * Debugger is active!
 * Debugger PIN: 231-340-157
```

**Known issues**:

- The Elasticsearch container might crash due to lack of memory. One solution is to increase the maximum allowed allocation per process (See more [here](https://www.elastic.co/guide/en/elasticsearch/reference/6.6/docker.html)). 

On Linux, add the following to ``/etc/sysctl.conf`` on your local machine (host machine):

```console
# Memory mapped max size set for ElasticSearch
vm.max_map_count=262144
```

On macOS, do the following:

```console
screen ~/Library/Containers/com.docker.docker/Data/com.docker.driver.amd64-linux/tty
# and in the shell
sysctl -w vm.max_map_count=262144
```

- The worker might take a few tries to connect to the RabbitMQ container. Check this [issue](https://github.com/inveniosoftware/cookiecutter-invenio-rdm/issues/10) for more info.


### Setup the DB, ES and others

Since we are running the Flask application in the foreground (but the service containers in the background), we need to open another terminal to run the next set of commands. In your new terminal? Good. We just need to initialize the database, the indices and so on. For this, we can use the `setup` command. Note that this command is only needed once. Afterwards, you can stop (not destroy) your instance and start again, and your data will still be there.

``` console
$ invenio-cli setup --dev

Cache cleared
Destroying database postgresql+psycopg2://demo-rdm:demo-rdm@localhost/demo-rdm
Creating database postgresql+psycopg2://demo-rdm:demo-rdm@localhost/demo-rdm
Creating all tables!
  [####################################]  100%   
Created all tables!
Destroying indexes...
Creating indexes...
records  [####################################]  100%                         
Putting templates...
Indexing queue has been initialized.
Indexing queue has been purged.
default-location
Role "admin" created successfully.
```

**WARNING**: `invenio-cli setup` is a destructive operation. It will destroy and create a new database if we re-run!

### Have fun!

Now is your turn to act. Firstly we will create some demo records. For this step we need to be in the project directory and use the virtualenv that our command above created. Our project folder is `demo-rdm`, but yours may be different:

``` console
$ cd demo-rdm
$ pipenv run invenio rdm-records demo
Creating demo records...
Created records!
```

Then we will use the API to get them, interacting with the repository via the RESTful API:

``` console
$ curl -k -XGET https://localhost:5000/api/records/ | python3 -m json.tool
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   211  100   211    0     0   4057      0 --:--:-- --:--:-- --:--:--  4057
{
  "aggregations": {
    "type": {
      "buckets": [],
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0
    }
  },
  "hits": {
    "hits": [{"created":"2019-11-01T19:18:49.070162+00:00", ...}],
    "total": 10
  },
  "links": {
    "self": "https://localhost:5000/api/records/?sort=mostrecent&size=10&page=1"
  }
}
```

**Note**: Output shortened for readability.

You can use [jq](https://github.com/stedolan/jq) for color highlighting:

```console
$ curl -k -XGET https://localhost:5000/api/records/ | jq .
...
```

You can also manually index a record:

``` console
$ curl -k -XPOST -H "Content-Type: application/json" https://localhost:5000/api/records/ -d '
{
    "access": {
        "metadata_restricted": "false",
        "files_restricted": "false"
    },
    "access_right": "open",
    "contributors": [{"name": "Jon Doe"}],
    "description": "Manual description, is not long",
    "owners": [1],
    "publication_date": "05/11/2019",
    "title": "Manually indexed dataset"
}'
```

And then search it:

``` console
$ curl -k -XGET https://localhost:5000/api/records/?q=manual | python3 -m json.tool
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   670  100   670    0     0   3964      0 --:--:-- --:--:-- --:--:--  3988
{
    "aggregations": {
        [...]
    },
    "hits": {
        "hits": [
            {
                "created": "2019-11-06T13:05:48.479895+00:00",
                "id": "11",
                "links": {
                    "self": "https://localhost:5000/api/records/11"
                },
                "metadata": {
                    [...]
                    "title": "Manually indexed dataset"
                },
                "revision": 0,
                "updated": "2019-11-06T13:05:48.479900+00:00"
            }
        ],
        "total": 1
    },
    "links": {
        "self": "https://localhost:5000/api/records/?sort=bestmatch&q=manual&size=10&page=1"
    }
}

```

Alternatively, you can use the web UI. However, that is not yet supported and it might break. To use it, navigate to [*https://localhost:5000/*](https://localhost:5000). Note that you might need to accept the SSL exception since it's using a test certificate.

If you deployed the *semi*-production environment, the url should not contain the port ([*https://localhost/*](https://localhost)).

## Configuration & Customization

### Configuration

You can configure your InvenioRDM instance to best suit your needs. In the `invenio.cfg` file, override the `config.py` variables provided by [Invenio modules](https://invenio.readthedocs.io/en/latest/general/bundles.html) and their dependencies --don't forget to rebuild when deploying in production mode! We will use configuring permissions as an example of how to configure your application. 

For the purpose of this example, we will only allow super users to create records through the REST API. To do so, we define our own permission policy.

In `invenio.cfg`, add the following lines:

```python  
# imports at the top...
from invenio_rdm_records.permissions import RDMRecordPermissionPolicy
from invenio_records_permissions.generators import SuperUser

# automatically set configuration variables
ACCOUNTS_SESSION_REDIS_URL=...
# ...

# Our custom Permission Policy
class MyRecordPermissionPolicy(RDMRecordPermissionPolicy):
    can_create = [SuperUser()]

RECORDS_PERMISSIONS_RECORD_POLICY = MyRecordPermissionPolicy
```

When we set `RECORDS_PERMISSIONS_RECORD_POLICY = MyRecordPermissionPolicy`, we are overriding `RECORDS_PERMISSIONS_RECORD_POLICY` provided by [invenio-records-permissions](https://github.com/inveniosoftware/invenio-app-rdm). You will note that `invenio.cfg` is really just a Python module. How convenient!

**Pro tip** : You can type `can_create = []` to achieve the same effect; any empty permission list only allows super users.

That's it. If we try to create a record through the API, your instance will check if you are a super user before allowing you. The same approach to configuration holds for any other setting you would like to override. 

As we just saw, overriding configured values is an easy and common way of customizing your instance to your needs. Sometimes, however, you need to provide custom files too: logos, templates... We show how to perform these custom changes next.  
 
### Customization

For this release you can perform a simple customization involving additional files: changing the logo. In order to do so, you only need to perform three steps (Okay, four... but choosing which logo you want should not count!):

1. Stop the current application. To do so, just press `CTRL+C` in the terminal where the application is running.

2. Copy your desired logo to `static/images/logo.svg`. Take into account that for now the name has to be `logo.svg` (even if it's not an svg). This will be configurable in future releases.

```console
$ cp new_log.svg demo-rdm/static/images/logo.svg
```

3. Rebuild the instance assets (Note that you can avoid locking dependencies now, since it was done before):

```console
$ invenio-cli build --dev --pre --skip-lock
```

If you run the *semi*-production instance, you might want to also avoid rebuilding the base image since it is not required. For that use the `--skip-base` flag. In case you just want to rebuild the base image, you can use ``--skip-app``.

4. Relaunch your instance:

```console
$ invenio-cli run --dev --bg
```

And voila! The logo has been changed!

**WARNING**: If you do not see it changing, check in an incognito window, the browser might have cached the logo.

**Known issues**

- Due to the initialization of the volumes, when running the *semi*-production environment the static files are not updated correctly. We will fix this soon!

## Destroy the instance

Finally, we want to stop the instance and destroy it. This will take us to a clean state. Note that it only destroys containers and images, it does not destroy the initialized files.

Stop the application:
``` console
^C
worker: Hitting Ctrl+C again will terminate all running tasks!
SIGINT, stopping server...

worker: Warm shutdown (MainProcess)
Stopping demordm_db_1    ... done
Stopping demordm_mq_1    ... done
Stopping demordm_cache_1 ... done
Stopping demordm_es_1    ... done
```

Destroy the containers:

``` console
$ invenio-cli destroy --dev
Destroying RDM application...
Removing demordm_db_1    ... done
Removing demordm_mq_1    ... done
Removing demordm_cache_1 ... done
Removing demordm_es_1    ... done
Removing network demordm_default
```
