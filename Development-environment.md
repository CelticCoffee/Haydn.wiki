Currently, the tool chain is focused on the front end:

* yeoman - scaffolds all the rest
* bower - for front end components
* gulp - for task automation
* sass - for css preprocessing
* autoprefixer - for handling varieties of browsers

Uses git large file storage (https://git-lfs.github.com/)

See the slide decks

* http://slides.com/auraelius/task-automation-11#/ 
* https://slides.com/auraelius/scaffolding-with-yeoman/

for background.

The site was scaffolded with yeoman, so it has a number of things already built in:

* HTML5 Boilerplate
* jQuery
* Sass 
* Bootstrap 
* Modernizr
* manifest files for node, bower
* gulp file for running common tasks.

# Installing tools

The tools all install with node package manager

    # the basics
    $ npm install -g bower node-sass autoprefixer

    # the task manager and plugins
    $ npm install gulp --save-dev
    $ npm install gulp-autoprefixer --save-dev
    $ npm install gulp-sass --save-dev
    $ npm install gulp-gh-pages --save-dev

Once the tools are installed, use the following gulp tasks (and look at the gulp file to see more tasks)

    # builds, starts server, opens browser, and sets up watchers
    $ gulp serve

    # deploys to github pages
    $ gulp deploy

# How to clone the repo and initialize your local clone

After cloning the repo, you need to install the node and bower packages as specified in the repo's manifest files using the following commands

    $ git clone git@github.com:CelticCoffee/Haydn.git
    $ cd Haydn
    $ npm install
    $ bower install
    $ gulp serve

