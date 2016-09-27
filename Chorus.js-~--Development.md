# How to Set Up a Dev Environment #

## Prerequisites ##

* Node.js (tested with 6.3.1)
* Ruby (for installing Sass)
* [Sass](http://sass-lang.com/install) (tested with 3.4.22 - Selective Steve)
* [Grunt CLI](http://gruntjs.com/getting-started)
* [Bower](https://bower.io/#install-bower)

## Instructions ##

Clone the repo 

```
git clone https://github.com/mike-stumpf/chorus.js chorusJs
cd chorusJs
```

Install dependencies

```
npm install
bower install
```

Build the compiled files

```
grunt build
```

Run the node server

```
grunt dev
```

The Grunt dev command will open [http://localhost:3000/index.html](http://localhost:3000/index.html) in a browser window.  

* Note, the compiled files are the only files necessary to run Chorus.js. The node server is used for development purposes only.