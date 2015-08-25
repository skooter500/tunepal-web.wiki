# Front-end #

## [Materialize](http://materializecss.com/) ##
One of the Material Design implementations, provides front-end UI widgets.

## [jQuery](https://jquery.com/) ##
Required by Materialize.

## [AngularJS](https://angularjs.org/) ##
Provides two-way data binding, MV* modularization, single page routing.

## [DSP.js](https://github.com/corbanbrook/dsp.js) ##
Provides FFT and window function.

# Development #

## [Node.js](https://nodejs.org/) ##
Used to run JavaScript build tools.

## [npm](https://www.npmjs.com/) ##
A Node.js package manager, used to install back-end and development packages, installed with Node.js by default.

The file `package.json` includes the basic information and the dependencies that this project need.

Running `npm run deps` will run the `deps` script in `package.json`

Running `npm install` will install all the dependencies in `package.json`

## [bower](http://bower.io/) ##
A Node.js package manager, used to install front-end packages.

Not used in this project for now.

## [gulp](http://gulpjs.com/) ##
A Node.js build tool.

The file `gulpfile.js` specifies the building logic of this project.

Running `gulp serve` will run the `serve` task in `gulpfile.js`. TODO:

## [Cordova](https://cordova.apache.org/) ##
Used to build mobile apps using web technologies. Provides wrappers for accessing native platform APIs, like geolocator, and audio capturing.

## [Babel](https://babeljs.io/) & [gulp-babel](https://github.com/babel/gulp-babel) ##
Compiles ECMAScript 6 to 5. The "gulp-babel" is a gulp wrapper for Babel.

## [ES6 Module Transpiler](https://github.com/esnext/es6-module-transpiler) & [gulp-es6-module-transpiler](https://github.com/ryanseddon/gulp-es6-module-transpiler) ##
Bundle ES6 modules into a single file before Babel compiles. The "gulp-es6-module-transpiler" is a gulp wrapper for ES6 Module Transpiler.
