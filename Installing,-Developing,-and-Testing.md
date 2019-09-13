# Installing, Developing, and Testing

<!-- TOC -->
- [Installing, Developing, and Testing](#installing-developing-and-testing)
- [Note](#note)
  - [Installing Newspaper Works](#installing-newspaper-works)
  - [Development Environment](#development-environment)
  - [Assumptions](#assumptions)
- [System Requirements](#system-requirements)
- [Getting Started](#getting-started)
  - [Setting up the environment and installing dependencies](#setting-up-the-environment-and-installing-dependencies)
    - [single command install all non-ruby/rails dependencies](#single-command-install-all-non-rubyrails-dependencies)
  - [Installing and Deploying Fedora Commons 4.7.5](#installing-and-deploying-fedora-commons-475)
  - [Deploying Apache Solr](#deploying-apache-solr)
  - [Installing Newspaper_works](#installing-newspaper_works)
    - [need to complete instructions [WIP]](#need-to-complete-instructions-wip)
  - [Extending, Using](#extending-using)
    - [Ingest, Application Interface](#ingest-application-interface)
    - [Application/Site Specific Configuration](#applicationsite-specific-configuration)
  - [Application/Site Specific Configuration](#applicationsite-specific-configuration-1)
  - [Development and Testing with Vagrant](#development-and-testing-with-vagrant)
    - [Host System Requirements (install these before proceeding)](#host-system-requirements-install-these-before-proceeding)
    - [Test Environment Setup (provisioning of virtual machine)](#test-environment-setup-provisioning-of-virtual-machine)
    - [Using/testing the Newspaper_works application with Vagrant](#usingtesting-the-newspaper_works-application-with-vagrant)
  - [Development and Testing Setup](#development-and-testing-setup)
  - [Newspaper_works testing site](#newspaper_works-testing-site)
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

3. Install poppler-utils  
  `sudo apt-get install poppler-utils`
4. Install ghostscript  
  `sudo apt-get install ghostscript`
5. Install ImageMagic  
  `sudo apt-get install imagemagick`
6. Install graphicsmagick  
  `sudo apt-get install graphicsmagick`
7. Install LibreOffice   
 `sudo apt-get install libreoffice`
8. Install TesseractOCR  
  `sudo apt-get install tesseract-ocr`
9. Install libcurl3  
  `sudo apt-get install libcurl3`
10. Install redis-server  
  `sudo apt-get install redis-server`
11. Install jetty9 (this will install openjdk libraries)  
  `sudo apt-get install jetty9`
12. Install wget  
  `sudo apt-get install wget`

## Installing and Deploying Fedora Commons 4.7.5
These instructions assume that you will be deploying Fedora Commons using jetty9.
Additional notes about installing Fedora Commons can be found [here](https://wiki.duraspace.org/display/FEDORA4x/Deploying+Fedora+4+Complete+Guide)

1. Download Fedora Commons 4.7.5 to the jetty9 webapps directory   
  `cd /usr/local/jetty9/webapps && sudo wget https://github.com/fcrepo4/fcrepo4/releases/download/fcrepo-4.7.5/fcrepo-webapp-4.7.5.war`
2. Update the jetty9 configuration for Fedora Commons  
`sudo vim /etc/default/jetty9`
    ```
    # Fedora Commons Settings
    JAVA_OPTIONS="-Xmx4096m"
    JAVA_OPTIONS="${JAVA_OPTIONS} -Dfcrepo.modeshape.configuration=classpath:/config/jdbc-mysql/repository.json"
    JAVA_OPTIONS="${JAVA_OPTIONS} -Dfcrepo.home=/path/to/storage/system"
    ```
3. Restart jetty9 service  
  `sudo service jetty9 restart`
4. Verify that Fedora Commons is running  
  `curl 127.0.0.1:8080/fedora-4.7.5/rest/`

## Deploying Apache Solr
These instructions assume that you will be deploying Apache Solr in a separate JVM container.
Additional notes about installing Apache Solr can be found [here](https://wiki.duraspace.org/display/FEDORA4x/Deploying+Fedora+4+Complete+Guide)
https://lucene.apache.org/solr/guide/7_7/installing-solr.html

1. Change directory to /opt   
  `cd /opt`
2. Download Apache Solr 7.7.2  
  `wget https://www.apache.org/dist/lucene/solr/7.7.2/solr-7.7.2.tgz`
3. untar solr-7.7.2.tgz  
  `tar xzf solr-7.7.2.tgz.tgz solr-7.7.2/bin/install_solr_service.sh --strip-components=2`
4. Run the default Apache Solr installation script  
  `sudo bash ./install_solr_service.sh solr_7.7.2.tgz`
5. Start Apache solr  
  `sudo service solr start`
6. Verify solr is running  
  `curl 127.0.0.1:8983/solr/`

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

### Host System Requirements (install these before proceeding)

* [Vagrant](https://www.vagrantup.com/) version 1.8.3+
* [VirtualBox](https://www.virtualbox.org/) version 5.1.38+

### Test Environment Setup (provisioning of virtual machine)

1. Clone newspaper works samvera-newspapers-vagrant `git clone https://github.com/marriott-library/samvera-newspapers-vagrant.git`
2. Change the directory to the repository `cd samvera-newspapers-vagrant`
3. Provision vagrant box by running `vagrant up`
4. Shell into the machine with `vagrant ssh` or `ssh -p 2222 vagrant@localhost`

### Using/testing the Newspaper_works application with Vagrant
* Ensure you're in the samvera-newspapers-vagrant directory
* Start vagrant box provisioning (incase you have not provisioned the virtual machine)
  - `vagrant up`
* Shell into vagrant box **three times**
  - `vagrant ssh`
* First shell (start fcrepo_wrapper)
  - `cd /home/vagrant/newspaper_works fcrepo_wrapper --config config/fcrepo_wrapper_test.yml`
* Second shell (start solr_wrapper)
  - `cd /home/vagrant/newspaper_works solr_wrapper --config config/solr_wrapper_test.yml`
* Third shell testing and development
* Run spec tests
  - `cd /home/vagrant/newspaper_works rake spec`
* Run rails console
  - `cd /home/vagrant/newspaper_works rails s`

## Development and Testing Setup
* clone `newspaper_works`:
  - `git clone https://github.com/marriott-library/newspaper_works.git`
* Install Gem and dependencies:
  - `bundle install`
* Generate internal testing application
  - `rake engine_cart:generate`
* Each in a distinct terminal session, run Solr and Fedora Commons Wrappers:
  - `solr_wrapper --config config/solr_wrapper_test.yml`
  - `fcrepo_wrapper --config config/fcrepo_wrapper_test.yml`
* Now you can either:
  - Run tests via `rake spec` in the root of the `newspaper_works` gem.
  - Run an interactive Rails console in the generated testing app:
    - `rails`
* For development, you may want to include a clone of `newspaper_works`
  in your app's Gemfile, either via `github:` or by `path:` in a local
  Gemfile used only for local development of your app.

## Newspaper_works testing site
A public instance of the Newspaper_works gem is available for testing [here](https://newspaperworks.digitalnewspapers.org/). **Note** the public site may not be the latest release of the gem.

### Ingest, Application Interface
  _See [wiki](https://github.com/marriott-library/newspaper_works/wiki)_.
