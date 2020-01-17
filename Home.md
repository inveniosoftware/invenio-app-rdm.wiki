# InvenioRDM Installation Guide - December Release


## TL;DR

**What will I be doing?**

You will follow a set of simple commands that will allow you to deploy an InvenioRDM instance in a containerized environment.

**What shall be the outcome?**

You should have an instance, running fully in docker containers, with ten records that you can query through the API or the UI. You should be able to browse the instance on https://localhost, customize the logo and the permissions, attach files to records via the API and preview them on the browser.

**What should I be testing?**

You should test the deployment process below, and experience the outcomes above. Note that there are some small known issues, these are noted at the end of each section. Finally, know that the datamodel is just a preliminary one; there will be some time to discuss it in January at the collaborators meeting. Make sure to sign up so you can give your input!

## Install the CLI

You can install and manage your InvenioRDM instance by using the Invenio CLI, aptly named `invenio-cli`. The package is available on [PyPI](https://pypi.org/project/invenio-cli/) and you should install it using `pipenv` (Follow the [instructions here](https://pipenv.readthedocs.io/en/latest/install/#installing-pipenv) to install `pipenv` for your platform):

``` console
$ pipenv install --pre invenio-cli
```

*Note: The CLI is still in alpha release. This release's version is **v1.0.0a8**. Use `pipenv run pip list | grep invenio-cli` to make sure you have the right version.*

**Known Issue**: If you are installing `invenio-cli` globally (e.g., pipx), some of the commands below in `--local` mode will not be found because they are not in the same virtualenv. We are investigating how to best remedy this. However, for the purposes of this installation guide, we use the `--containers` mode which doesn't face this issue.


## Bootstrap your instance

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

It will generate a test private key.

Enable your virtualenv then run the `init` command. You will want to run all the commands from here on out in this virtualenv:

``` console
$ pipenv shell
(your-virtualenv)$ invenio-cli init --flavour=RDM
Initializing RDM application...
You've downloaded /home/youruser/.cookiecutters/cookiecutter-invenio-rdm before. Is it okay to delete and re-download it? [yes]:
project_name [My Site]: December Release
project_shortname [december-release]:
project_site [december-release.com]:
github_repo [december-release/december-release]:
description [Invenio RDM December Release Instance]:
author_name [CERN]:
author_email [info@december-release.com]:
year [2019]:
Select database:
1 - postgresql
2 - mysql
3 - sqlite
Choose from 1, 2, 3 (1, 2, 3) [1]:
Select elasticsearch:
1 - 7
2 - 6
Choose from 1, 2 (1, 2) [1]:
-------------------------------------------------------------------------------

Generating SSL certificate and private key for testing....
Can't load /home/youruser/.rnd into RNG
139989104693696:error:2406F079:random number generator:RAND_load_file:Cannot open file:../crypto/rand/randfile.c:88:Filename=/home/youruser/.rnd
Generating a RSA private key
..................++++
..................................++++
writing new private key to 'docker/nginx/test.key'
-----
-------------------------------------------------------------------------------
Creating logs directory...
```

Finally, observe the generated files. A full description of each of them can be found in the [invenio-cli RFC](https://github.com/inveniosoftware/rfcs/pull/4)

``` console
$ ls -la december-release
total 56
drwxr-xr-x 5 youruser youruser 4096 Dec 19 13:45 ./
drwxr-xr-x 5 youruser youruser 4096 Dec 19 13:45 ../
drwxr-xr-x 4 youruser youruser 4096 Dec 19 13:45 docker/
-rw-r--r-- 1 youruser youruser 2932 Dec 19 13:45 docker-compose.full.yml
-rw-r--r-- 1 youruser youruser  943 Dec 19 13:45 docker-compose.yml
-rw-r--r-- 1 youruser youruser 1152 Dec 19 13:45 Dockerfile
-rw-r--r-- 1 youruser youruser  703 Dec 19 13:45 Dockerfile.base
-rw-r--r-- 1 youruser youruser 2665 Dec 19 13:45 docker-services.yml
-rw-r--r-- 1 youruser youruser 2018 Dec 19 13:45 .invenio
-rw-r--r-- 1 youruser youruser 1504 Dec 19 13:45 invenio.cfg
drwxr-xr-x 2 youruser youruser 4096 Dec 19 13:45 logs/
-rw-r--r-- 1 youruser youruser  431 Dec 19 13:45 Pipfile
-rw-r--r-- 1 youruser youruser  756 Dec 19 13:45 README.rst
drwxr-xr-x 3 youruser youruser 4096 Dec 19 13:45 static/
```

**Notes and Known Issues**

For now, the only available flavour is RDM (Research Data Management). In the future, there will be others, for example ILS (Integrated Library System).

You may be prompted with `You've downloaded /home/<username>/.cookiecutters/cookiecutter-invenio-rdm before. Is it okay to delete and re-download it? [yes]: `. Type `yes` and press enter in that case. This will download the latest cookiecutter template.

Some OpenSSL versions display an error message when obtaining random numbers, but this has no incidence (as far as we can tell) on functionality. We are investigating a possible solution to raise less eyebrows for appearance sake.


## Deploy your instance

The CLI supports two deployment modes: local development and containerized *semi*-production. This document will focus on deploying a containerized *semi*-production instance (we will use the `--containers` flag throughout). To deploy for local development, replace that flag by `--local`.

Before going on, let's move into the project directory:

``` console
$ cd december-release
```

**Known issues**:

- If you do not move into the correct directory you will get an error like this:
```
ERROR:root:No flavour specified.
```

The error message is not intuitive: it is not because no flavour was specified that there is an error! We will change it. It just means that the folder does not contain the `.invenio` config file because the current directory is wrong: *cd into it :-)*.

### Build the docker images

We use the `build` command with the `--containers` flag to build the images specified in the `december-release/docker-compose.full.yml`.
In addition, we need to add ``--pre`` in order to allow `pipenv` to install alpha releases, since many InvenioRDM packages are now in this phase. Be patient, the docker images might take some time to build.

``` console
(your-virtualenv)$ invenio-cli build --pre --containers
Building RDM application...
Locking dependencies...
Bootstrapping server...
Building base docker image...
Building applications docker image...
Creating services...
```

As a result, six images (December-Release, Nginx, Redis, PostgreSQL, RabbitMQ and Elasticsearch) have been built.

If you are building with the `--local` option, you will want to make sure your assets are built at this point. Run:

```console
(your-virtualenv)$ pipenv run invenio collect --verbose
# output ignored because large
(your-virtualenv)$ pipenv run invenio webpack buildall
# output ignored because large
```

**Known issue**: This approach has to be used because of a known issue with virtualenv crossing that prevents  `invenio-cli assets` from being used.

### Setup the DB, ES and others

We just need to initialize the database, the indices and so on. For this, we can use the `setup` command. Note that this command is only needed once. Afterwards, you can stop (not destroy) your instance and start again, and your data will still be there.

``` console
(your-virtualenv)$ invenio-cli setup --containers
Setting up environment for RDM application...
Setting up server...
Starting containers...
Creating database...
Creating indexes...
Creating files location...
Creating admin role...
Assigning superuser access to admin role...
Stopping containers...
```

In case you want to wipe out the data that was there (say to start fresh), you can use `--force` and nuke the content!

``` console
(your-virtualenv)$ invenio-cli setup --containers --force
Setting up environment for RDM application...
Setting up server...
Starting containers...
Flushing redis cache...
Deleting database...
Deleting indexes...
Purging queues...
Creating database...
Creating indexes...
Creating files location...
Creating admin role...
Assigning superuser access to admin role...
Stopping containers...
```

### Populate DB

Let's add some content so you can interact a bit with the instance. For this you will generate 10 random demo records, using the `demo` command:

``` console
(your-virtualenv)$ invenio-cli demo --containers
Setting up server...
Starting containers...
Populating instance with demo records...
```

### Run the instance

Let's get it rolling!

Once the images have been built, they just need to run. For that, the `server` command is executed. **WARNING: It is the SERVER command, NOT the RUN command**.

``` console
(your-virtualenv)$ invenio-cli server --containers
Booting up server...
Starting docker containers. It might take up to a minute.
Containers started use --stop to stop server.
```

**Known issues**:

The Elasticsearch container might crash due to lack of memory. One solution is to increase the maximum allowed allocation per process (See more [here](https://www.elastic.co/guide/en/elasticsearch/reference/6.6/docker.html)). Solving this issue depends on your OS:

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

## Use your instance: have fun!

Are we done? Yes, let the fun begin...

### List records

Let's see what is in the instance by querying the API. Using another terminal:

``` console
$ curl -k -XGET https://localhost/api/records/ | python3 -m json.tool
{
    "aggregations": {
        "access_right": {
            "buckets": [
                {
                    "doc_count": 10,
                    "key": "open"
                }
            ],
            "doc_count_error_upper_bound": 0,
            "sum_other_doc_count": 0
        },
        "resource_type": {
            "buckets": [
                {
                    "doc_count": 10,
                    "key": "Dataset"
                }
            ],
            "doc_count_error_upper_bound": 0,
            "sum_other_doc_count": 0
        }
    },
    "hits": {
        "hits": [
            {
                "created": "2019-12-19T20:15:29.167218+00:00",
                "id": "s2pwq-mzw48",
                "links": {
                    "files": "https://localhost/api/records/s2pwq-mzw48/files",
                    "self": "https://localhost/api/records/s2pwq-mzw48"
                },
                "metadata": {
                    "_access": {
                        "files_restricted": false,
                        "metadata_restricted": false
                    },
                    "access_right": "open",
                    "contributors": [
                        {
                            "name": "Jeanne Jones"
                        }
                    ],
                    "description": "repurpose robust eyeballs",
                    "owners": [
                        1
                    ],
                    "publication_date": "2009-12-30",
                    "recid": "s2pwq-mzw48",
                    "resource_type": {
                        "subtype": "dataset",
                        "type": "Dataset"
                    },
                    "title": "Rodriguez Group's dataset"
                },
                "revision": 0,
                "updated": "2019-12-19T20:15:29.167224+00:00"
            },
  ...
}
```

**Note**: Output shortened for readability. Your records will be different because they are generated randomly.

**Pro Tip**: You can use [jq](https://github.com/stedolan/jq) for color highlighting:

```console
$ curl -k -XGET https://localhost/api/records/ | jq .
...
```

### Create records

You can create a new record using the API:

```console
$ curl -k -XPOST -H "Content-Type: application/json" https://localhost/api/records/ -d '
{
    "access": {
        "metadata_restricted": "false",
        "files_restricted": "false"
    },
    "access_right": "open",
    "contributors": [{"name": "Jon Doe"}, {"name": "Ian Matyssik"}],
    "description": "Photo-analysis of doge in crystalline structures",
    "owners": [1],
    "publication_date": "05/11/2019",
    "resource_type": {
        "type": "image",
        "subtype": "photo"
    },
    "title": "Manually indexed record"
}'
```

And then search for it:

``` console
$ curl -k -XGET https://localhost/api/records/?q=doge | python3 -m json.tool
{
    "aggregations": {
        [...]
    },
    "hits": {
        "hits": [
            {
                "created": "2019-12-19T13:05:48.479895+00:00",
                "id": "pv1dx-rwa61",
                "links": {
                    "self": "https://localhost/api/records/pv1dx-rwa61"
                },
                "metadata": {
                    [...]
                    "title": "Manually indexed record"
                },
                "revision": 0,
                "updated": "2019-12-19T13:05:48.479900+00:00"
            }
        ],
        "total": 1
    },
    "links": {
        "self": "https://localhost/api/records/?sort=bestmatch&q=doge&size=10&page=1"
    }
}
```

### ** NEW ** Use your browser

Alternatively, you can use the web UI.

Navigate to https://localhost/search . Note that you might need to accept the SSL exception since it's using a test certificate.
And visit the record page for the newly created record. You will see it has no files associated with it. Let's change that!

### ** NEW ** Upload a file to a record

For demonstration purposes, we will attach this scientific photo:

![Very scientific picture of a shiba in the snow](https://images.unsplash.com/photo-1548116137-c9ac24e446c9?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1350&q=80)

By <a href="https://unsplash.com/@matyssik" target="_blank" rel="noopener noreferrer">Ian Matyssik</a>


Save it as `snow_doge.jpg` in your current directory. Then upload it to the record:

**WARNING** Change `pv1dx-rwa61` in the URLs below for the recid of your record.

```
$ curl -k -X PUT https://localhost/api/records/pv1dx-rwa61/files/snow_doge.jpg \
        -H "Content-Type: application/octet-stream" \
        --data-binary @snow_doge.jpg
```

This file can then be previewed on the record page and even downloaded.


## Configuration & Customization

### Configuration

You can configure your InvenioRDM instance to best suit your needs. The `invenio.cfg` file, overrides the `config.py` variables provided by [Invenio modules](https://invenio.readthedocs.io/en/latest/general/bundles.html) and their dependencies. We will use configuring permissions as an example of how to configure your application.

For the purpose of this example, we will only allow super users to create records through the REST API. To do so, we define our own permission policy.

Open the `invenio.cfg` file with your favorite editor. We will use `vim` to avoid `emacs` and other wars ;).

``` console
$ vim invenio.cfg
```

Let's add the following to the file:

```python
# imports at the top...
from invenio_rdm_records.permissions import RDMRecordPermissionPolicy
from invenio_records_permissions.generators import SuperUser

# ...

# At the bottom
# Our custom Permission Policy
class MyRecordPermissionPolicy(RDMRecordPermissionPolicy):
    can_create = [SuperUser()]

RECORDS_PERMISSIONS_RECORD_POLICY = MyRecordPermissionPolicy
```

When we set `RECORDS_PERMISSIONS_RECORD_POLICY = MyRecordPermissionPolicy`, we are overriding `RECORDS_PERMISSIONS_RECORD_POLICY` provided by [invenio-records-permissions](https://github.com/inveniosoftware/invenio-app-rdm). You will note that `invenio.cfg` is really just a Python module. How convenient!

**Pro tip** : You can type `can_create = []` to achieve the same effect; any empty permission list only allows super users.

That's it configuration-wise. If we try to create a record through the API, your instance will check if you are a super user before allowing you. The same approach to configuration holds for any other setting you would like to override. Now we must stop the current instance, rebuild the application image and re-start it to see our changes take effect.

You can run the same `build` command. If you are in a hurry, you can skip locking dependencies and building the base image.

``` console
(your-virtualenv)$ invenio-cli server --containers --stop
(your-virtualenv)$ invenio-cli build --pre --containers [--skip-base --skip-lock]
(your-virtualenv)$ invenio-cli server --containers --start
```

Did the changes work? We are going to try to create a new record:

``` console
 $ curl -k -XPOST -H "Content-Type: application/json" https://localhost/api/records/ -d '
{
    "access": {
        "metadata_restricted": "false",
        "files_restricted": "false"
    },
    "access_right": "open",
    "contributors": [{"name": "Jon Doe"}],
    "description": "A Holiday Record description",
    "owners": [1],
    "publication_date": "25/12/2019",
    "resource_type": {
        "type": "Dataset",
        "subtype": "dataset"
    },
    "title": "A Holiday Record"
}'
```

As you can see, the server could not know if we are authenticated/superuser and rejected us:

``` console
{"message":"The server could not verify that you are authorized to access the URL requested. You either supplied the wrong credentials (e.g. a bad password), or your browser doesn't understand how to supply the credentials required.","status":401}
```

**Advanced example**:

1- Create a user, for example using the web UI (*sign up* button).
2- Grant admin access to it. In order to perform this step you can use the `invenio` command line with the `access` command. However, we are working on improving the user experience when carrying out this step.
3- Get a token and try to create the record again.

``` console
$ curl -k -XPOST -H "Authorization:Bearer sHHq1K9y7a2v5doKDRSFmSFOxa1tZDHFcbs31npaxm1sFEt27yomLMt0ynkl" -H "Content-Type: application/json" https://localhost/api/records/ -d '
{
    "access": {
        "metadata_restricted": "false",
        "files_restricted": "false"
    },
    "access_right": "open",
    "contributors": [{"name": "Jon Doe"}],
    "description": "A Holiday Record description",
    "owners": [1],
    "publication_date": "25/12/2019",
    "resource_type": {
        "type": "Dataset",
        "subtype": "dataset"
    },
    "title": "A Holiday Record"
}'
```

It works!

### Customization

As we just saw, overriding configured values is an easy and common way of customizing your instance to your needs. Sometimes, however, you need to provide custom files too: logos, templates... We show how to perform these custom changes.

We are going to change the logo, take an *svg* file and update your **local** static files (You can use the [invenio color logo](https://github.com/inveniosoftware/invenio-theme/blob/master/invenio_theme/static/images/invenio-color.svg)):

``` console
$ cp ./path/to/new/color/logo.svg static/images/logo.svg
```

Then, use the update command:

``` console
(your-virtualenv)$ invenio-cli update --containers
Updating static files...
```

Go to the browser [*https://localhost/*](https://localhost) or refresh the page. And voila! The logo has been changed!

**WARNING**: If you do not see it changing, check in an incognito window, the browser might have cached the logo.

## Stop the instance

We have reached the end of this journey, we are going to stop the instance. Nonetheless you can keep testing and playing around with configurations!

``` console
(your-virtualenv)$ invenio-cli server --containers --stop
```

## Destroy the instance

Finally, we want to destroy it. This will take us to a clean state. Note that it destroys images, containers and volumes (the ones defined in the `december-release/docker-compose.full.yml`. ).

Stop the application:

``` console
(your-virtualenv)$ invenio-cli destroy --containers
Destroying RDM application...
```
