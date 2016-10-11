See also: [[Running on macOS]]

If you do not wish to isolate ``aleph`` using ``docker``, you can of course run the application directly. For this to work, make sure to have the following dependencies installed:

* PostgreSQL newer than 9.4 (with ``JSONB`` column type support), and ElasticSearch 2.2 or newer.
* LibreOffice 4.4 or newer (for document transformation)
* Ruby ``sass`` (``ruby-sass`` on Debian, or ``gem install sass``)
* Node.js, NPM and the packages ``bower`` and ``uglifyjs``
* ``git`` is needed to clone the source code repository

The following packages are strictly optional but enable additional document import and conversion options:

* ImageMagick (``imagemagick`` on Debian and Homebrew)
* A non-free version of ``unrar`` (``unrar`` on Debian and Homebrew)
* Tesseract 3.x with development libraries (``libtesseract-dev`` on Debian, ``tesseract`` on Homebrew), and language packages.
* wkhtmltopdf 0.12 or newer for HTML to PDF conversion.

Once these dependencies are installed, the following environment variables (might) need to be adjusted:

* ``TESSDATA_PREFIX`` must be set for OCR to work at all. This is the path of the ``tesseract`` training files, usually ``/usr/share/tesseract-ocr``.
* ``WKHTMLTOPDF_BIN`` to point to the ``wkhtmltopdf`` binary (if not in ``PATH``)
* ``SOFFICE_BIN`` to point to the LibreOffice binary (if not in ``PATH``)
* ``CONVERT_BIN`` to point to the ImageMagick binary (if not in ``PATH``)

Next, you can begin to clone and install ``aleph`` via git (please note that it is strongly recommended to use a Python ``virtualenv`` before installing the Python dependencies, [learn more](http://docs.python-guide.org/en/latest/dev/virtualenvs/)):

```bash
$ git clone https://github.com/pudo/aleph.git
$ cd aleph
$ pip install -r requirements.txt
$ pip install -e .
$ bower install
```

Before continuing, please make sure that you have created a PostgreSQL database for ``aleph`` using the UTF-8 encoding, and that an instance of ElasticSearch is available. If you do not have a database set up, you can usually create it like this:

```bash
$ createdb -E utf-8 aleph
```

## Setting up a config file

To configure ``aleph``, copy the configuration file template from ``contrib/docker_settings.py`` to a local path (e.g. ``settings.py``) and adapt it to suit your local environment. This includes setting up database and search index settings, outbound SMTP email settings, as well as OAuth and AWS credentials (see the ``docker`` section above).

You must also make sure that the environment variable ``ALEPH_SETTINGS`` is set to the absolute path of the configuration file. See [[Configuration]] for details on the available configuration options. 

## Create the database

After setting up the configuration, you can create the database schema and search index like this:

```bash
$ aleph upgrade
```

Most errors in this command will be due to an invalid configuration, please be sure you have the settings file prepared, database server and index running and all environment variables set.

## Running the interface

Once the database has been created, you can run a development HTTP server on localhost like this:

```bash
$ aleph runserver
```

Visit [http://localhost:5000](http://localhost:5000) to try out the web application. Make sure to use ``gunicorn`` instead of the built-in web server to run the web interface in production.

Other commands (used to crawl and ingest data, or manage the system) will be explained in the Usage section below.
