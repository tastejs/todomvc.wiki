Due to the current number of MVC/MVVM/MV* frameworks in circulation at the moment, it's not always possible to include each one in TodoMVC, but we would still like to show some of them off here.

## MV*

### Espresso.js

[Espresso.js](http://techlayer.com/espresso.js) is a tiny MVC framework with a focus on clean separation of code & markup.  You get _reactive_ views (no templating, shadow DOM or JSX) and data binding in a simple 500 LOC file.  Make static HTML pages interactive without templating - designers will thank you!  The ToDoMVC source is a single 100 LOC file.

- [Website](http://techlayer.com/espresso.js)
- [Source](https://github.com/techlayer/espresso.js/tree/master/examples/todomvc)
- [Demo](https://rawgit.com/techlayer/espresso.js/master/examples/todomvc/index.html)

### Scala.js + Binding.scala

[Binding.scala](https://github.com/ThoughtWorksInc/Binding.scala) is a data-binding framework for [Scala](http://www.scala-lang.org/), running on both JVM and [Scala.js](http://www.scala-js.org/).

Binding.scala can be used as a **reactive web framework**.
It enables you use native XML literal syntax to create reactive DOM nodes,
which are able to automatically change whenever the data source changes.

Binding.scala's TodoMVC application has the tiniest code size among all the TodoMVC implementations,
only one source file, 150 lines of code!

* [The Binding.scala Project Page](https://github.com/ThoughtWorksInc/Binding.scala)
* [This “Binding.scala • TodoMVC” Project Page](https://github.com/ThoughtWorksInc/todo)
* [This “Binding.scala • TodoMVC” DEMO](https://thoughtworksinc.github.io/todo)
* [API documentation](https://oss.sonatype.org/service/local/repositories/releases/archive/com/thoughtworks/binding/unidoc_2.11/5.2.0/unidoc_2.11-5.2.0-javadoc.jar/!/com/thoughtworks/binding/package.html)
* [Other live DEMOs](https://thoughtworksinc.github.io/Binding.scala/)
* [Chat on Gitter](https://gitter.im/ThoughtWorksInc/Binding.scala)

### Broke.js

> The Broke Javascript Framework is a porting of the fantastic Django Web Framework on Javascript. It summarizes all the best concepts present in Django like url resolving, decoupling, DRY principle, project-specific settings and a pretty simple template engine. It could be put in the big Javascript MVC frameworks group outside there, but, as Django is, this is more a MTV (Model-Template-View) framework.

- [Website](https://github.com/brokenseal/broke)

### ClojureScript One

This submission uses the ClojureScript One MVC framework.

> ClojureScript One is a "IDE in the browser" to develop/test/deploy web apps in Clojure/ClojureScript
View part is done with Enfocus/Enlive.

* [CjOne](http://clojurescriptone.com)
* [Enfocus](https://github.com/ckirkendall/enfocus) [Enlive](https://github.com/cgrand/enlive)
* [Source](http://github.com/phperret/cjone-todomvc)
* [Demo](http://todomvc.herokuapp.com)

### Halo

> Halo is a client-side MVC framework based on [Addy Osmani's talks][aura-talks] about [Aura][aura]. It was conceived while [Aura][aura] was still in private development, causing some concepts to be shared and others to be significantly different.

[aura-talks]: http://addyosmani.com/futureproofjs/
[aura]: https://github.com/aurajs/aura

- [Source](https://github.com/Ensighten/Halo)
- [Demo](http://ensighten.github.io/todomvc/labs/architecture-examples/halo/)

### reactive.coffee

A lightweight CoffeeScript library/DSL for reactive programming and for declaratively building dynamic web UIs.  It focuses on simplicity and on scalability in both performance and application architecture.

- [Website](http://yang.github.io/reactive-coffee/)
- [Source](https://github.com/yang/reactive-coffee/tree/0.0.1/examples/todomvc)

### Mithril 2 + MVVM + FRP + ES6 Modules

Mithril 2 project structured following Model-View-ViewModel pattern and Functional Reactive Programming.

- [Source](https://gitlab.com/fbn_/todomvc-mvvm-fpr-mithril)
- [Demo](https://vibrant-euler-f47c30.netlify.com/#!/)

## Non-MV*

### abaaso

> abaaso is a modern, lightweight Enterprise class RESTful JavaScript application framework. This version provides an alternative way to do the application with a focus on events & OOP, which create a reactive GUI. Sorting is implemented on the DataList with an SQL like syntax.

- [Website](http://abaaso.com)

### AbsurdJS

> AbsurdJS is a JavaScript library available for Node.js and the browser. It acts as a CSS and HTML preprocessor. There are a lot of build-in mixins called atoms and molecules. Having both, CSS and HTML preprocessing, you are able to create cutting edge web components. All for JavaScript and JavaScript for all.

- [Source](https://github.com/krasimir/todomvc/tree/gh-pages/labs/architecture-examples/absurd)
- [Website](http://absurdjs.com)
- [Demo](http://absurdjs.com/todomvc/)

### ClojureScript + C2

> Clojure is a lisp-dialect on the JVM, and ClojureScript is Clojure compiled to JavaScript.
This particular submission uses the [C2](https://github.com/lynaghk/c2) Clojure library, which is (roughly) what would happen if Knockout.js and D3.js had a baby and raised it on a diet of 100% organic, free-range, immutable data structures.

- [Source](https://github.com/lynaghk/c2-demos/tree/master/todoMVC)

### Laces.js

> Laces.js provides you with a Model, but nothing more. It provides you with the laces to tie your model to whatever View or Controller you prefer. It consists of about 700 lines of JavaScript code, including whitespace and comments. Optionally, you can add one or more add-ons for extra features.

- [Source](https://github.com/arendjr/laces.js)

### JavaScript

> JavaScript implementation provides pure and native code without using any external libraries. Project is based just on HTML, CSS and JS but nothing more. This version is very similar to jQuery & handlebarsjs solution. Its goal is to show how simple is to implement TodoMVC without MVC model.

- [Demo](http://squixy.zz.mu/todomvc/)

### Preact + ES6

> A Preact + ES6 + Webpack fork of the React TodoMVC implementation. Fast and ~7kb.

- [Source](https://github.com/developit/preact-todomvc)
- [Demo](http://developit.github.io/preact-todomvc/)

### VanillaJS by Ondras

> A fresh take on the existing "vanillajs" implementation in pure JavaScript. This version is rather short and compact, leverages JS prototypes and event handling using the [EventListener paradigm](https://developer.mozilla.org/en-US/docs/DOM/EventListener). Its goal is to show that a viable solution is well possible without tons of kilobytes of external tools - and that this solution is readable, maintainable and usable.

- [Source](https://github.com/ondras/todomvc/tree/gh-pages/vanilla-examples/vanillajs-ondras)



## Combinations

### AngularFire

> [Firebase](http://www.firebase.com) bindings for [AngularJS](http://angularjs.org) that will make it even easier for developers to write rich, real-time web applications using the two technologies.

- [Project](https://github.com/firebase/angularFire)
- [Blog post](https://www.firebase.com/blog/2013-03-29-firebase-bindings-for-angular.html)

### AngularJS + Persistence.js

- [Source](https://github.com/todomvcforks/todomvc_angularjs_persistencejs)
- [Demo](http://todomvcforks.github.io/todomvc_angularjs_persistencejs/architecture-examples/angularjs_persistencejs/)

### Backbone.Marionette

> Backbone.Marionette is a composite application library for Backbone.js that aims to simplify the construction of large scale JavaScript applications. It is a collection of common design and implementation patterns found in the applications that I (Derick Bailey) have been building with Backbone, and includes various pieces inspired by composite application architectures, such as Microsoft's "Prism" framework.

- [Source](https://github.com/derickbailey/todomvc/tree/marionette)
- [Project](https://github.com/derickbailey/backbone.marionette)

### Backbone.js with sorting

Backbone example with sorting of todos using jQuery UI.
- [Source](https://github.com/todomvcforks/todomvc_backbone_sorting)
- [Demo](http://todomvcforks.github.io/todomvc_backbone_sorting/architecture-examples/backbone/)

### Backbone.js + LMD

> LMD: Lazy Module Declaration - powerful yet simple loader/builder. LMD is not yet another RequireJS - it is different.

- [Project](https://github.com/azproduction/lmd/)

### Backbone.js + Socket.IO + Express.js + MongoDB

Realtime implementation by Ishuah Kariuki.

- [Project](https://github.com/ishuah91/Nodejs-MongoDb-TodoMVC)
- [Demo](http://todo.ishuah.com/)

### Ember.js + Persistence.js

- [Source](https://github.com/todomvcforks/todomvc_emberjs_persistencejs)
- [Demo](http://todomvcforks.github.io/todomvc_emberjs_persistencejs/labs/architecture-examples/emberjs_persistencejs/)

### Ember.js + RequireJS

The Ember code behind this application is almost an exact duplicate of the [example without RequireJS](http://todomvc.com/architecture-examples/emberjs). The code has been split into multiple files, using RequireJS to load them on demand.

A great discussion took place discussing the simplicity of the TodoMVC demo application and the current complexity of marrying an Ember.js application with RequireJS. To learn more about the reasoning behind keeping this implementation separate, a link is provided below.

- [Discussion](https://github.com/addyosmani/todomvc/pull/528)
- [Source](https://github.com/stephenplusplus/todomvc/tree/emberjs_require/dependency-examples/emberjs_require)
- [Demo](http://stephenplusplus.github.io/todomvc-emberjs-requirejs/dependency-examples/emberjs_require)

### ExtJS using widgets

- [Source](https://github.com/todomvcforks/todomvc_extjs_widgets)
- [Demo](http://todomvcforks.github.io/todomvc_extjs_widgets/architecture-examples/extjs/)

### Harmony + jQuery BBQ
- [Project](https://github.com/fredyang/harmony)
- [Source Architecture](https://github.com/fredyang/todomvc/tree/gh-pages/architecture-examples/harmony)
- [Demo](http://jsbin.com/ixoxac/1/edit)

### Meteor with CoffeeScript

- [Source](https://github.com/marcandre/todomvc/tree/new_meteor)

### knockoutjs + classBindingProvider

- [Source](https://github.com/tastejs/todomvc/tree/e3fdaeb15f9aaee583d1acf19874052ea1235b16/labs/architecture-examples/knockoutjs_classBindingProvider)

### React + Coffeescript

Using [React](http://facebook.github.io/react/) and vanilla [Coffeescript](http://coffeescript.org), following [this](https://news.ycombinator.com/item?id=7232695) discussion.

Heavily influenced by the [TodoMVC official implementation using react](https://github.com/tastejs/todomvc/tree/gh-pages/architecture-examples/react).

Really simple and readable code, and as fast as React using JS.

- [Demo](http://crubier.github.io/todomvc-react-coffee/)
- [Source](https://github.com/crubier/todomvc-react-coffee)

### GWT + GAE Channel

Using Google Web Toolkit + Google App Engine Channel API.

Real-time & collaborative.

Uses Command Pattern to distribute changes among clients and the server (only deltas, not whole objects are put on the wire). Based on this [Google I/O talk](http://www.youtube.com/watch?v=wWhd9ZwvCyw&t=29m44s) (10 minutes).

- [Demo](http://gwttodomvc.appspot.com/)

### FunScript (F#) + Ractive

[FunScript](http://funscript.info/) is a lightweight F# library that lets you rapidly develop single-page applications. You can connect to external data sources and call REST APIs with intellisense, produce dashboards using JavaScript visualization libraries and write asynchronous computations easily without explicit callbacks.

- [Source](https://github.com/alfonsogarciacaro/FunScript.Ractive.TodoMVC)

### Agility [unmaintained]

Agility.js is an MVC library for Javascript that lets you write maintainable and reusable browser code without the infrastructural overhead found in other MVC libraries. The goal is to enable developers to write web apps at least as quickly as with jQuery, while simplifying long-term maintainability through MVC objects.

- [Source](https://github.com/tastejs/todomvc/tree/5ff915aadea326a1d3b41f3f36b001c98bd7dab0/examples/agilityjs)

### Meteor with Iron Router

> [Meteor](https://www.meteor.com/) is a complete open source platform for building web and mobile apps in pure JavaScript. [Iron Meteor](https://github.com/iron-meteor) is a collection of packages that include [Iron Router](http://iron-meteor.github.io/iron-router/), a client and server side router designed specifically for Meteor.

- [Source](https://github.com/redice44/iron-router-todomvc)
- [Demo](http://iron-router-todomvc.meteor.com/)