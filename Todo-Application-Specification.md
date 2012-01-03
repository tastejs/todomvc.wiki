# Todo Application Specification

## Goal of Applications
The goal of each application is to clearly demonstrate the architectural design that the given framework encourages and enables. Applications should implement this specification and no more, so that we can produce the best comparison between frameworks.

### Look And Feel
Each Todo application should look and feel the same. To accomplish this there is a base index.html, todos.css and set of icons which have been provided. The index.html can be modified as needed by the application to enable templating and any other parts of the framework. However, the todos.css should only have minimal changes. The goal is to have each application look and function identically.

### Single JavaScript File Applications
_We should probably put something here about how files can be laid out. The current backbone implementation has everything in a single js file, and this isn't the ideal. The backbone+require example breaks the application across multiple files, but require.js is not needed to do this._ 

***I definitely agree that a single '.js' application isn't the best option. My thoughts are that we recommend adhering to using  ```js``` and ```css``` directories for scripts and styles with an index.html file used for markup. Any views/models/controllers/routers can then be arranged as needed in the ```js``` folder and we can recommend that they be split into sub-directories just so it's clear where everything this. If we wanted to be even more specific, we could say that all third party libraries used (e.g underscore/jquery/backbone etc.) be placed into a ```js/libs``` sub-directory. So, a typical app could be structured as follows:***

* index.html
* /css
* ...style.css
* /js
* .../libs
* .....underscore.js
* .....backbone.js
* .....jquery.js
* .../models
* .....todo.js
* .../views
* .....todoView.js
* .../collections
* .....todoList.js
* .../routers
* .....workspace.js

    

Applications should be broken across files and folders in a way that best represents how larger applications could be built on the given framework. Single file js applications while sometimes easier to write tend to be less readable and understandable. If your framework is strongly biased towards single file applications, then using a single file is acceptable, but generally this doesn't scale to large applications which is where most of this architectural support has the most benefit.

## The Application
Probably the easiest way to get a feel for how an application should function is to view one of the many applications that already exist at http://addyosmani.github.com/todomvc What follows is the formal specification of features that should be present in a proper TodoMVC application implementation.  If you want to add a feature beyond what is listed here it should be discussed in a GitHub issue, as the feature will need to be added to all current applications if we decide to add it.

### Todo Persistence

***At present, a number of the apps currently support storing data in localStorage if it's supported. Do you that it would be worth us moving these apps over to using store.js as a cross-browser persistence solution or is it enough that we just use localStorage?***

Each application should use localStorage to persist tasks between page refreshes. Each of these applications will be running within the same origin, so they will share the same localStorage. Since each application can store its tasks in any arbitrary format applications should store their items in an application specific location. The current standard for this is to store tasks in localStorage['todos-framework'] where framework is replaced with the name of the framework. This ensures that different implementations do not interfere with one another.

### Task Creation
Tasks can be created by typing into the textbox at the top of the application. After entering content the user should be able to hit enter to have the task created. The textbox should contain placeholder text that reads "What needs to be done?".  After a user has entered content into the creation textbox, and a delay has passed since the last keystroke a tooltip should appear on the creation textbox saying "Press enter to save this task". After pressing enter the task should be created, rendered in the task list, and the creation textbox should be cleared with focus remaining inside of it. Once created tasks should be stored according to the Todo Persistence section.

### Task List
The task list should show a list of all current tasks. Each task should have a checkbox that determines whether the task is complete or not. When this checkbox is checked the task should appear in a gray color with text-decoration: line-through, there is a css class for this provided in the standard todos.css file .is-done. When a user mouses over a task the remove icon and edit icon should appear on the right side of the task. Clicking the remove icon should delete the task completely.  Clicking the edit icon should put the user into task editing. Double clicking on any task should also take the user into task editing. When no tasks are present, this area should be completely hidden.

### Task Editing
When a user enters task editing mode the task in the task list should be changed from a checkbox with a label to a textbox taking up the same area that is filled with the value of the task. The user can enter a new value for the task, and upon hitting enter the task list is returned to its normal display with the new value for the given task. _Hitting escape should exit edit mode but leave the task unchanged._

***I'm on the fence about the last line in task editing. If we're going to support it, should we find a way to make it clear that this is a feature (from a usage perspective) or just assume the user might try to escape? The reason I bring this up is we ideally don't want someone to review the code and wonder why those lines of code are there if the feature isn't clearly marked. Open to your take on this. Feel free to disagree!***

### Mark All
Above the task list there should be a "Mark all as complete" checkbox.  When checked this checkbox should toggle the state of all the other tasks to match the state of the mark all checkbox.  This means that if the mark all checkbox was checked and is unchecked after the user clicks it, all other tasks should be unchecked (marked as incomplete). When there are no tasks present, this checkbox should be completely hidden.

### Task Counts
Below the task list there should be an area that shows how many items are left. Left aligned in this area should be text that reads "x items left" where x is the number of tasks that are incomplete. In the case that there is only one task that is incomplete, this text should read "1 item left". Right aligned on this same line should be a rounded button which reads "Clear y completed items" where y is the number of items that are complete. In the case that there is 1 complete item, then this should read "Clear 1 completed item". When there are no completed items this clear completed button should not be visible. When there are no tasks this area should be completely hidden.

### Questions
*_Do we enforce order? Some do some don't... should we have this?_
*_If we have order, should users be able to reorder?_

*** When I was writing up some entries for the Backbone book, I found it quite useful having to deal with order as it introduces one more syncing aspect between models and user interaction to consider. That said, my one concern is that those wishing to implement order (i.e drag/sort) may feel this requirement is a little much. I imagine some might just throw in a jQuery plugin (or even jQUI) to fill this requirement or struggle with time to implement this without a library. We could of course support order without the need to let users reorder which demonstrates the problem without adding too much to the specs. What do you think? Up for whatever is reasonable***