DEPLOYMENT

We have now provisioned the server and it’s time to setup some basic things. First of all, SSH into the server with our selected private key. Replace ‘Devdatta.pem’ with the full path to your private key:

ssh -i "Devdatta.pem" ubuntu@52.2.139.74

You are logged into the brand new server. Update the existing packages first:
sudo apt-get update && sudo apt-get -y upgrade

Git is required for automated deployments via Capistrano, so install Git on the server:
sudo apt-get install git

Installing PostgreSQL
sudo apt-get install postgresql postgresql-contrib libpq-dev

After postgreSQL is installted, create a production database and its user:
sudo -u postgres createuser -s contactbook

Set the user’s password from psql console:
sudo -u postgres psql

After logging into the console, change the password:
postgres=# \password contactbook

Enter your new password and confirm it. Exit the console with \q. It’s time to create a database for our application:

sudo -u postgres createdb -O contactbook contactbook_production

Installing RVM & Ruby
We will use RVM to install our desired Ruby version:
su - deploy
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
rvm use ruby
Install bundler:

gem install bundler --no-ri --no-rdoc





