# Note
This software is still under development so the installation instructions here might not be up to date with the latest release. The instructions provide the necessary information to implement a test environment. Currently, these instructions are not intended to be used for deploying the application in a production environment. 

## Development Environment 
Looking to quickly and easily deploy a Newspaper Works development/test environment? Check out our [newspaper works vagrant box](https://github.com/marriott-library/samvera-vagrant) 

## Assumptions
The installation instructions below assume the following:
* This is a clean [Hyrax 2.5.1](https://github.com/samvera/hyrax) installation
* Your production environment is [Ubuntu 16.04 LTS](http://releases.ubuntu.com/16.04/)

# System Requirements
* [Ruby 2.5.5](https://www.ruby-lang.org/en/)
* [Rails 5.1.7](https://rubyonrails.org/)
* [Fedora Commons 4.75](https://duraspace.org/fedora/)
* [Apache Solr 7.7.2](https://lucene.apache.org/solr/)
* [Hyrax 2.5.1](https://github.com/samvera/hyrax)
* [FITS 1.4.1](https://projects.iq.harvard.edu/fits/home)
* [poppler-utils](https://github.com/danigm/poppler)
* [Ghostscript](https://www.ghostscript.com/)
* [Redis](https://redis.io/)
* [ImageMagick](https://www.imagemagick.org/script/index.php)
* [LibreOffice](https://www.libreoffice.org/)
* [FFmpeg](https://ffmpeg.org/)
* [Tesseract](https://github.com/tesseract-ocr/tesseract)
* [libcurl3](https://packages.ubuntu.com/search?keywords=libcurl3)

# Getting Started

## Setting up the environment and installing dependencies

1. Install Ruby (2.5.3),rbnev, Nginx, Rhusion Passenger, rails (5.1.6), and Database (MySQL or Postgres) 
    * [Ubuntu 18.04 LTS](https://gorails.com/deploy/ubuntu/18.04) 
    * [Ubuntu 16.04 LTS (recommended)](https://gorails.com/deploy/ubuntu/16.04) 
2. Install FITS   
Files and Installation notes can be found [here](https://projects.iq.harvard.edu/fits/get-started-using-fits)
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
8. Install ffmpeg (optional)   
  `sudo apt-get install ffmpeg`  
9. Install TesseractOCR  
  `sudo apt-get install tesseract-ocr`
10. Install libcurl3  
  `sudo apt-get install libcurl3`
11. Install redis-server  
  `sudo apt-get install redis-server`
12. Install jetty9 (this will install openjdk libraries)  
  `sudo apt-get install jetty9`
13. Install wget  
  `sudo apt-get install wget`

### single command install all non-ruby/rails dependencies
  `sudo apt-get install poppler-utils ghostscript imagemagick graphicsmagick libreoffice ffmpeg tesseract-ocr libcurl3 redis-server jetty9 wget` 

## Deploying Fedora Commons 4.7.5
These instructions assume that you will be deploying Fedora Commons using a jetty9

1. Download Fedora Commons 4.7.5 to the jetty9 webapps directory   
  `cd /usr/local/jetty9/webapps && sudo wget https://github.com/fcrepo4/fcrepo4/releases/download/fcrepo-4.7.5/fcrepo-webapp-4.7.5.war`
2. Update the jetty9 configuration for Fedora Commons  
`sudo nano /etc/default/jetty9`
    ```
    # Fedora Commons Settings
    JAVA_OPTIONS="-Xmx3096m"
    JAVA_OPTIONS="${JAVA_OPTIONS} -Dfcrepo.modeshape.configuration=classpath:/config/jdbc-mysql/repository.json"
    JAVA_OPTIONS="${JAVA_OPTIONS} -Dfcrepo.home=/[path/to/storage/system]"
    ```
3. Restart jetty9 service  
  `sudo service jetty9 restart`
4. Verify that Fedora Commons is running  
  `curl 127.0.0.1:8080/fedora-4.7.5/rest/`
## Deploying Apache Solr

1. Change directory to /opt   
  `cd /opt`
2. Download Apache Solr 7.7.1  
  `wget https://www.apache.org/dist/lucene/solr/7.7.1/solr-7.7.1.tgz`
3. untar solr-7.7.1.tgz  
  `tar xzf solr-7.7.1.tgz.tgz solr-7.7.1/bin/install_solr_service.sh --strip-components=2`
4. Run the default Apache Solr installation script  
  `sudo bash ./install_solr_service.sh solr_7.7.1.tgz`
5. Start Apache solr  
  `sudo service solr start`
6. Verify solr is running  
  `curl 127.0.0.1:8983/solr/` 

## Installing Newspaper_works

1. Create a new rails application (skip to step 6) 
  `rails _5.1.6_ new my_newspaper_application -m https://gist.githubusercontent.com/brianmcbride/ff6ae5efedec1e0de8cd09212f6b9ccf/raw/19b1cfff0f958b3cc7c146afd615123f3ded2948/newspaper_works_template.rb`
2. (install without template) Add the following to your applications Gemfile  
   ```
   gem 'hyrax', '2.5.1'  
   gem 'mysql2', '0.5.2'  
   gem 'sidekiq'
   gem 'hydra-role-management'
   gem 'newspaper_works', git: 'https://github.com/marriott-library/newspaper_works.git'  
   ```
3. Run bundle install
  `bundle install`
4. Ensure that the Fedora.yml and Solr.yml files are properly configured to reflect the environment variables.
5. Run generators in the following sequence:    
     ```
     generate 'hyrax:install', '-f'
     generate 'roles'
     generate 'newspaper_works:install'
      ```
6. Update Hyrax initializer file  
   `nano config/initializers/hyrax.rb`   
    set the following attributes  

   ```
    config.work_requires_files = false
    config.iiif_image_server = true
    config.fits_path = /location/of/fits.sh
   ```
7. Update the Hyrax production environment variable   
    `nano config/environments/production.rb`  
     set the following attributes   
    `config.public_file_server.enabled = true` 
