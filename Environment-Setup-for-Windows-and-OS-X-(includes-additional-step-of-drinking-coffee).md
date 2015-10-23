Prerequisites:
* Virtualbox: https://www.virtualbox.org/wiki/Downloads
* Vagrant: https://www.vagrantup.com/downloads.html
* Vagrant's plugin vagrant-docker-compose: https://github.com/leighmcculloch/vagrant-docker-compose

Optional:
* Vagrant plugin vagrant-vbguest: https://github.com/dotless-de/vagrant-vbguest (installs latest Vbox Guest Additions)

Run containers:
1. Git clone code from https://github.com/SpotScore/spotscore or go to your existing project
2. Start terminal and change working directory to be the project's folder.
3. Run:  `vagrant up`.
4. Go drink a coffee.
5. Vagrant box and docker images are downloaded, containers are run. Go to http://localhost:3000 with your browser and you should get a response.