# Installing, Developing, and Testing
Integrating newspaper_works in your Hyrax 2.5.x application.

Your [Hyrax 2.5](https://github.com/samvera/hyrax) based application can extend and utilize `newspaper_works`

## Newspaper_works testing site
A public instance of the Newspaper_works gem is available for testing [here](https://newspaperworks.digitalnewspapers.org/). **Note** the public site may not be the latest release of the gem.

## Extending, Using

* Add `gem 'newspaper_works', :git => 'https://github.com/marriott-library/newspaper_works.git'`
	to your Gemfile.
* Run `bundle install`
* Run `rails generate newspaper_works:generate`

### Ingest, Application Interface

_See [wiki](https://github.com/marriott-library/newspaper_works/wiki)_.

### Application/Site Specific Configuration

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
