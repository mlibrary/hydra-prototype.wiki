MiWorkspace has to install:

- homebrew
  - which should get setup in `/usr/local/brew`
- XCode
  - which you *may* be able to install from the App Store; try first!
  - in particular, you need the command line tools installed
- Java Developer Kit
  - you'll probably have to download this from Oracle and contact them to run the installer

After that...

Install Ruby, etc.

```bash
$ brew install rbenv
$ brew install ruby-build
# find the latest Ruby
rbenv install --list | egrep "2\." # let's say it's 2.2.3
$ rbenv install 2.2.3
```

Update your environment:

```bash
$ echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> $HOME/.bashrc
$ echo 'export PATH=/usr/local/brew/bin:$PATH' >> $HOME/.bashrc
# reload the environment
$ . $HOME/.bashrc
```

Install other dependencies/utilities:

```bash
$ brew install git
$ brew install ack # for faster code searching!
$ brew install imagemagick
$ brew install wget
```

Then make a Hydra working directory:

```bash
$ mkdir $HOME/work # whatever you want
$ cd $HOME/work
$ rbenv local 2.2.3 # whatever you installed
```

First you'll want a local Jetty service; I just used the [Dive into Hydra](https://github.com/projecthydra/hydra/wiki/Lesson---generate-a-rails-application) app to set one up to where you can do the `bundle exec rake jetty:start`. **OR SEE BELOW**.

To work with hydra-prototype:

```bash
$ git checkout git@github.com:mlibrary/hydra-prototype.git
$ cd hydra-prototype
$ bundle install --path=.bundle
$ echo 'export FEDORA_URL=http://127.0.0.1:8983/fedora/rest' >> .bundle/env
$ echo 'export SOLR_URL=http://localhost:8983/solr/development' >> .bundle/env
```

That `env` file sets up the environment variables that override the default hydra-prototype config. To load them in the environment:

```bash
$ . .bundle/env
```

Because it's in `.bundle`, it's ignored by git, and doesn't clutter up anyone else's configuration.

## Configuring a jetty app

```bash
$ rails new jettyapp --skip-bundle
```

Then edit the `Gemfile` and add:

```ruby
gem 'curation_concerns', :git => 'git://github.com/projecthydra-labs/curation_concerns'

gem 'puma'
gem 'pry-rails'
gem 'slim-rails'

# Preemptively require gems so that rails generate hydra:install will complete.
#   This is a vendorized gems issue with Bundle.with_clean_env
gem 'orm_adapter'
gem 'responders'
gem 'warden'
gem 'devise'
gem 'devise-guests', '~> 0.3'
gem 'bcrypt'
gem 'thread_safe'

group :development, :test do
  gem 'rspec-rails'
  gem 'jettywrapper'
end
```

Then 

```bash
$ cd jettyapp
$ bundle install --path=.bundle
$ bundle exec rails g hydra:jetty
$ bundle exec rake curation_concerns:jetty:config
```

And now you can run the dev jetty:

```bash
$ bundle exec rake jetty:start
```





