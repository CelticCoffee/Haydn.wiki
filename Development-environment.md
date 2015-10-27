Currently, the tool chain is focused on the front end:

* yeoman - scaffolds all the rest
* bower - for front end components
* gulp - for task automation
* sass - for css preprocessing
* autoprefixer - for handling varieties of browsers


I'll put a little tutorial with some references here.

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

<code>
# the basics
$ npm install -g bower node-sass autoprefixer

# the task manager and plugins
$ npm install gulp --save-dev
$ npm install gulp-autoprefixer --save-dev
$ npm install gulp-sass --save-dev
$ npm install gulp-gh-pages --save-dev
</code>
