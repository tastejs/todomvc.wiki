# Todo Application Specification
## Goal of Applications
The goal of each application is to clearly demonstrate the architectural design that the given framework encourages and enables. Applications should implement this specification and no more, so that we can produce the best comparison between frameworks.

## The Application
Probably the easiest way to get a feel for how an application should function is to view one of the many applications that already exist at http://addyosmani.github.com/todomvc What follows is the formal specification of features that should be present in a proper TodoMVC application implementation.  If you want to add a feature beyond what is listed here it should be discussed in a GitHub issue, as the feature will need to be added to all current applications if we decide to add it.

### Look And Feel
Each Todo application should look and feel the same. To accomplish this there is a base index.html and todos.css which have been provided. The index.html can be modified as needed by the application to enable templating and any other parts of the framework. However, the todos.css should only have minimal changes. The goal is to have each application look and function identically.

### Todo Persistence
Each application should use localStorage to persist tasks between page refreshes. Each of these applications will be running within the same origin, so they will share the same localStorage. Since each application can store its tasks in any arbitrary format applications should store their items in an application specific location. The current standard for this is to store tasks in localStorage['todos-framework'] where framework is replaced with the name of the framework. This ensures that different implementations do not interfere with one another.

### Single JavaScript File Applications
*We should probably put something here about how files can be laid out. The current backbone implementation has everything in a single js file, and this isn't the ideal. The backbone+require example breaks the application across multiple files, but require.js is not needed to do this.* Applications should be broken across files and folders in a way that best represents how larger applications could be built on the given framework. Single file js applications while sometimes easier to write tend to be less readable and understandable. If your framework is strongly biased towards single file applications, then using a single file is acceptable, but generally this doesn't scale to large applications which is where most of this architectural support has the most benefit.