# Installing, Developing, and Testing
<!-- TOC -->

- [Installing, Developing, and Testing](#installing-developing-and-testing)
- [Note](#note)
  - [Installing Newspaper Works](#installing-newspaper-works)
  - [Development Environment](#development-environment)
  - [Assumptions](#assumptions)
- [System Requirements](#system-requirements)
- [Getting Started (New Installation)](#getting-started-new-installation)
  - [Setting up the environment and installing dependencies for a new Hyrax installation](#setting-up-the-environment-and-installing-dependencies-for-a-new-hyrax-installation)
    - [single command install all non-ruby/rails dependencies ( after running below, proceed to [Fedora Commons deployment](Installing and Deploying Fedora Commons 4.7.5))](#single-command-install-all-non-rubyrails-dependencies--after-running-below-proceed-to-fedora-commons-deploymentinstalling-and-deploying-fedora-commons-475)
  - [Installing and Deploying Fedora Commons 4.7.5](#installing-and-deploying-fedora-commons-475)
  - [Deploying Apache Solr](#deploying-apache-solr)
  - [Installing Newspaper_works](#installing-newspaper_works)
  - [Application/Site Specific Configuration](#applicationsite-specific-configuration)
  - [Development and Testing with Vagrant](#development-and-testing-with-vagrant)
  - [Public Newspaper_works testing site](#public-newspaper_works-testing-site)
    - [Ingest, Application Interface](#ingest-application-interface)

<!-- /TOC -->

Integrating newspaper_works in your Hyrax 2.5.x application.

Your [Hyrax 2.5.x](https://github.com/samvera/hyrax) based application can extend and utilize `newspaper_works`

# Note
This software is **still under development** so the installation instructions here might not be up to date with the latest release. The instructions provide the necessary information to implement a test environment. Currently, these instructions are not intended to be used for deploying the application in a production environment.

## Installing Newspaper Works

## Development Environment
Looking to quickly and easily deploy a Newspaper Works development/test environment? Check out our [Newspaper_works vagrant box](https://github.com/marriott-library/samvera-newspapers-vagrant)

## Assumptions
The installation instructions below assume the following:
* This is a clean [Hyrax 2.5.x](https://github.com/samvera/hyrax) installation
* Your production environment is [Ubuntu 16.04 LTS](http://releases.ubuntu.com/16.04/)

# System Requirements
* [Ruby 2.5.5](https://www.ruby-lang.org/en/)
* [Rails 5.1.7](https://rubyonrails.org/)
* [OpenJDK 11](https://openjdk.java.net/projects/jdk/11/)
* [Fedora Commons 4.73+](https://duraspace.org/fedora/)
* [Apache Solr 7.x](https://lucene.apache.org/solr/)
* [Hyrax 2.5.x](https://github.com/samvera/hyrax)
* [FITS 1.4.1](https://projects.iq.harvard.edu/fits/home)
* [Sidekiq](https://sidekiq.org/)
* [Redis](https://redis.io/)
* [poppler-utils](https://github.com/danigm/poppler)
* [Ghostscript](https://www.ghostscript.com/)
* [ImageMagick](https://www.imagemagick.org/script/index.php)
* [LibreOffice](https://www.libreoffice.org/)
* [Tesseract 3.x](https://github.com/tesseract-ocr/tesseract)
* [libcurl3](https://packages.ubuntu.com/search?keywords=libcurl3)
* [jetty9](https://www.eclipse.org/jetty/)

# Getting Started (New Installation)

## Setting up the environment and installing dependencies for a new Hyrax installation

1. Install Ruby (2.5.5), rails (5.1.7), rbnev, Nginx, Phusion Passenger, and Database (MySQL or Postgres)
    * [Ubuntu 18.04 LTS](https://gorails.com/deploy/ubuntu/18.04)
    * [Ubuntu 16.04 LTS (recommended built in jp2 support)](https://gorails.com/deploy/ubuntu/16.04)
2. Install FITS (1.4.1 recommended)
    * [File Downloads](https://github.com/harvard-lts/fits/releases)
    * [Installation Notes](https://projects.iq.harvard.edu/fits/get-started-using-fits)

### single command install all non-ruby/rails dependencies ( after running below, proceed to [Fedora Commons deployment](Installing and Deploying Fedora Commons 4.7.5))
  `sudo apt-get install poppler-utils ghostscript imagemagick graphicsmagick libreoffice tesseract-ocr libcurl3 redis-server jetty9 wget`

## Installing Fedora Commons 4.7.x
Instructions on installing Fedora Commons 4.x can be found [here](https://wiki.duraspace.org/display/FEDORA4x/Deploying+Fedora+4+Complete+Guide)

## Installing Apache Solr 7.x
Instructions on installing Apache Solr 7.x can be found [here](https://wiki.duraspace.org/display/FEDORA4x/Deploying+Fedora+4+Complete+Guide)
https://lucene.apache.org/solr/guide/7_7/installing-solr.html

## Installing Newspaper_works

1. Create a new rails application (skip to step 6)
  `rails _5.1.7_ new my_newspaper_application -m https://gist.githubusercontent.com/brianmcbride/ff6ae5efedec1e0de8cd09212f6b9ccf/raw/dafa3988ef4aebb6829ee6dc463627db227cfc2b/newspaper_works_template.rb`
2. (install without template) Add the following to your applications Gemfile  
   ```
   gem 'hyrax', '2.5.1'  
   gem 'mysql2', '0.5.2'  
   gem 'sidekiq'
   gem 'hydra-role-management'
   gem 'newspaper_works', :git => 'https://github.com/marriott-library/newspaper_works.git'
	 gsub_file 'Gemfile', /^gem ["']sqlite3["']$/, 'gem "sqlite3", "~> 1.3.0"'  
   ```
3. Run bundle install
  `bundle install`
4. Ensure that the Fedora.yml and Solr.yml files are properly configured to reflect the environment variables.
5. Run generators in the following sequence:    
   ```
   generate 'hyrax:install', '-f'
   generate 'roles'
   generate 'newspaper_works:install'
   hyrax:default_admin_set:create
   hyrax:workflow:load
   rails generate newspaper_works:generate
	 ```
6. Update Hyrax initializer file  
   `vim config/initializers/hyrax.rb`   
    set the following attributes  
   ```
    config.work_requires_files = false
    config.iiif_image_server = true
    config.fits_path = /location/of/fits.sh
   ```
7. Update the Hyrax production environment variable   
  `vim config/environments/production.rb`  
   set the following attributes   
  `config.public_file_server.enabled = true`

8. Restart Nginx service
  `sudo service nginx restart`

## Application/Site Specific Configuration
* In order to use some fields in forms, you will want to make sure you
have a [username for Geonames](http://www.geonames.org/login),
and configure that username in the
`config.geonames_username` value in `config/intitializers/hyrax.rb` of your app.

- This will help fields such as "Place of Publication" provide autocomplete using the Geonames service/vocabulary.

  * NewspaperWorks requires that your application's `config/initializers/hyrax.rb`
    be edited to make uploads optional for (all) work types, by setting
    `config.work_requires_files = false`.

  * NewspaperWorks expects that your application's `config/initializers/hyrax.rb`
    be edited to enable a IIIF viewer, by setting
    `config.iiif_image_server = true`.    

  * NewspaperWorks expects that your application's `config/initializers/hyrax.rb`
    be edited to set the FITS path, by setting
    `config.fits_path = /location/of/fits.sh`

  * NewspaperWorks expects that your application's `config/environments/production.rb`
    be edited to set file server to public, by setting
    `config.public_file_server.enabled = true`

  * NewspaperWorks overrides Hyrax's default `:after_create_fileset` event
    handler, in order to attach pre-existing derivatives in some ingest
    use cases.  The file attachment adapters for NewspaperWorks use this
    callback to allow programmatic assignment of pre-existing derivative
    files before the primary file's file set has been created for a new
    work.  The callback ensures that derivative files are attached,
    stored using Hyrax file/path naming conventions, once the file set
    has been created.  Because the Hyrax callback registry only allows single
    subscribers to any event, application developers who overwrite
    this handler, or integrate other gems that do likewise, must take care
    to create a custom composition that ensures all work and queued jobs
    desired run after this object lifecycle event.

## Development and Testing with Vagrant
A custom vagrant setup has been created for users to develop and test
the Newspapers_works application. Additional information about the vagrant setup
can be found at the [samvera-newspapers-vagrant](https://github.com/marriott-library/samvera-newspapers-vagrant) project site.

## Public Newspaper_works testing site
A public instance of the Newspaper_works gem is available for testing [here](https://newspaperworks.digitalnewspapers.org/). **Note** the public site may not be the latest release of the gem.

### Ingest, Application Interface
  _See [wiki](https://github.com/marriott-library/newspaper_works/wiki)_.
