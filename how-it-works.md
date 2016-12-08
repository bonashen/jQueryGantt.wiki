# Genesis

This editor has been created mainly as part of our [project management solution, Teamwork](http://twproject.com).

During the development we always kept&nbsp;in mind creating an open-source reusable “component”, while the focus was integration with Teamwork. This constraint gave us the opportunity to extend the standard Gantt&nbsp;behaviour&nbsp;by introducing key features like task’s statuses, or time buffers for parent tasks.

This is not the right place to discuss how these features make project modelling and management more flexible and closer to the real world: if you want go deeper have a look at [Teamwork user guide](http://www.twproject.com/documentation.page).

If&nbsp; Teamwork’s model influenced the behavior of the editor, the environment where Teamwork lives (Java Jsp Html5&nbsp; jQuery internationalized server side multi-db cross-operating-system etc.) influenced the packaging and the libraries of our editor; this is the reason for so many dependencies.

Despite this facts, our Gantt editor can be easily customized and extended as Javascript component.

# Main concepts

While a Gantt viewer (hence read-only) can be easily packed as a single component, a Gantt editor is a way more &nbsp;complicated object; so I prefer to think of it as jQuery application and not just as a plugin.

Actually our Gantt editor is composed by three main sub parts/editors: the grid editor on the left, the Gantt editor on the right, and the detailed task editor in popup; actually the popup editor is used also for resources and assignments.

The goal of our editor is to generate a json file representing the full project state that could be sent to a server to store it. During editing there is no interaction with the server.

The distributed version uses local storage to save the project status, but examples of server calls are available in the source code.

# How to use it

Download the component source code [here](https://github.com/robicch/jQueryGantt/zipball/master "jQueryGantt sources"), unzip the file: the&nbsp;“gantt.html” is already a working Gantt editor. If you&nbsp;open “gantt.html” with your preferred html editor: the source contains some comments so it should be readable ![Smile](https://rbicchierai.files.wordpress.com/2012/08/wlemoticon-smile.png?w=600) .

To play with the code use Firefox with Firebug plugin installed or Chrome (as I do).

In the code first we defined a global variable for accessing the editor, called “ge”.

In your browser try to change something on the gantt and then from your js debugger execute

> ge.saveProject()

This method returns the project in form of a json object. In the demo page we use local storage for saving the project (or a textarea if local storage is not available), but in a real environment you probably will need to send data to a server. I left a commented code for ajax communication with the server.

In order to load a project you must&nbsp;obviously supply a json object in the same format that has been saved on the server:

> ge.loadProject( _[yourJsonProject] _)

The same json object can be used both ways: load or save, and in consequence client-to-server or server-to-client.

# Project data structure

This is a project json object structure:

> {
> 
> tasks:[…]
> 
> resources: […]
> 
> roles: […]
> 
> … more
> 
> }

here&nbsp; tasks, resources and roles are arrays.

As it easy to guess, the “tasks” array contains a list of task in the Gantt, and this is the most relevant data to manage.

“Resources” and “roles” will be easy to understand by looking first to a task element in the “tasks” array:

> {
> 
> “id”:”tmp_fk1345562123031″,
> 
> “name”:”approval”,
> 
> “code”:”APP”,
> 
> “level”:2,
> 
> “status”:”STATUS_SUSPENDED”,
> 
> “start”:1348696800000,
> 
> “duration”:10,
> 
> “end”:1349906399999,
> 
> “startIsMilestone”:false,
> 
> “endIsMilestone”:false,
> 
> “assigs”:[…],
> 
> “depends”:”7:3,8″,
> 
> “description”:”Approval of testing”,
> 
> “progress”:20
> 
> }

First important consideration: the order of tasks in the array is the same of the editor. The index of the array is used as reference for dependencies.

Attributes like name, code and description require no explanation, but some do:

*   **id**: used to synch data with the server. If the id is supplied by the server it will untouched. Tasks created client side will acquire a temporary id starting with&nbsp; “tmp_”
*   **level**: it is the depth (the indentation) of a task in the Gantt structure. The root task is at level 0 (zero), its children at level 1 (one) and so on. Levels must be consistent with the project structure: you can’t have a task of level _n+1_&nbsp;if you don’t have a task of level _n _above on the array
*   **start, end**: are expressed in milliseconds. “start” is set to the first millisecond of the day, “end” is set to the last millisecond of the day.
*   **duration**: is always in working days. If there are holidays on the calendar (see below for&nbsp; holydays configuration) the end date will take it into account. Actually the end date is always recomputed using “start” and “duration”, and it is supplied for comfort &nbsp;![Smile](https://rbicchierai.files.wordpress.com/2012/08/wlemoticon-smile.png?w=600)
*   **startIsMilestone, endIsMilestone**: booleans. Once set to true, task’ start/end can’t move accidentally. You always can change dates directly on the task, but not by acting on children or predecessors.
*   **depends**: a string comma delimited containing indexes of tasks on which this task depends. Multiple dependencies are supported. Only the [finish-to-start](http://en.wikipedia.org/wiki/Dependency_(project_management) "Project dependencies types") dependency type is supported (other types can be workarounded by introducing intermediary brother tasks or children). It is possible to specify a “lag” in days by using a “:”. E.g.: 7:3,8 means that the task will start 3 days after task 7 is completed and task 8 is completed.
*   **status**: this is a string representing the status of the task. Allowed statuses are: STATUS_ACTIVE, STATUS_DONE, STATUS_FAILED, STATUS_SUSPENDED, STATUS_UNDEFINED. As stated before, task statuses allow to use your project like a sort of workflow: e.g.: if “task b” depends on “task a”, “task b” will remain in “STATUS_SUSPENDED” until “task a” will pass from “STATUS_ACTIVE” to “STATUS_DONE”. For the complete status transition rules see below.
*   **progress**: a number that specifies progress: 0%&nbsp; none 50% half way and so on. For Teamwork in some case 123% can be a meaningful value for progress, so there are no constraints.
*   **assigs**: array of&nbsp; assignment. Each assignment has the following structure:

    > {
> 
>     “resourceId”:”tmp_1″,
> 
>     “id”:”tmp_1345560373990″,
> 
>     “roleId”:”tmp_1″,
> 
>     “effort”:36000000
> 
>     }

mainly assignments are structured for carrying server-side&nbsp; data:

*   **resourceId**: is the unique id for the resource. Refers to the “resources” array
*   **id**: is the unique identifier of this assignment
*   **roleId**: is the unique identifier of this assignment. Refers to the “roles” array
*   **effort**: is the estimated effort in milliseconds

The “resources” array contains elements in the following form:

> {
> 
> “id”:”tmp_1″,
> 
> “name”:”Resource 1″
> 
> }

The “roles”&nbsp; array contains elements in the following form:

> {
> 
> “id”:”tmp_1″,
> 
> “name”:”Project Manager”
> 
> }

You must remember that this editor is the client part of something that manages persistence, alerts, interaction with other systems server-side; so we have to handle a few more attributes:

> deletedTaskIds:[…]
> 
> selectedRow: 7
> 
> canWrite: true
> 
> canWriteOnParent: true
> 
> minEditableDate:1349906300000
> 
> maxEditableDate:3499063999999

where

*   **deletedTaskIds:** is an array containing the ids of the tasks removed client side. Only tasks with a “real” id will be notified to the server (so not those starting with “tmp_”), locally generated ones will be removed silently.
*   **selectedRow**: is the line currently in edit
*   **canWrite**: is a boolean stating if you have permission to write/change/create/delete tasks on this project or not. Set it to true for a basic usage.
*   **canWriteOnParent**: this is a little bit obscure. It is used in case you are editing only a small part of a complex project. For instance&nbsp; you are a PM of&nbsp; sub-task but not of the top-project: maybe some changes you made on dates may affect the top-project schedule.

    Setting this boolean to false you will stop propagation to top project/s. Set it to true for a basic usage.
*   **minEditableDate, maxEditableDate**: are the boundaries used in case you can’t&nbsp; write on parent

Here is an example a the project json object:

<div><div id="highlighter_620986" class="syntaxhighlighter nogutter  jscript"><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="code"><div class="container"><div class="line number1 index0 alt2">`{`</div><div class="line number2 index1 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;``"tasks"``:[`</div><div class="line number3 index2 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number4 index3 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_fk1345624806538"``,`</div><div class="line number5 index4 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"name"``:``"Gantt editor "``,`</div><div class="line number6 index5 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"code"``:``""``,`</div><div class="line number7 index6 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"level"``:0,`</div><div class="line number8 index7 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"status"``:``"STATUS_ACTIVE"``,`</div><div class="line number9 index8 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"start"``:1346623200000,`</div><div class="line number10 index9 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"duration"``:5,`</div><div class="line number11 index10 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"end"``:1347055199999,`</div><div class="line number12 index11 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"startIsMilestone"``:``false``,`</div><div class="line number13 index12 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"endIsMilestone"``:``false``,`</div><div class="line number14 index13 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"assigs"``:[`</div><div class="line number15 index14 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number16 index15 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"resourceId"``:``"tmp_3"``,`</div><div class="line number17 index16 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_1345625008213"``,`</div><div class="line number18 index17 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"roleId"``:``"tmp_1"``,`</div><div class="line number19 index18 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"effort"``:7200000`</div><div class="line number20 index19 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``}`</div><div class="line number21 index20 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``],`</div><div class="line number22 index21 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"depends"``:``""``,`</div><div class="line number23 index22 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"description"``:``""``,`</div><div class="line number24 index23 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"progress"``:0`</div><div class="line number25 index24 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``},`</div><div class="line number26 index25 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number27 index26 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_fk1345624806539"``,`</div><div class="line number28 index27 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"name"``:``"phase 1"``,`</div><div class="line number29 index28 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"code"``:``""``,`</div><div class="line number30 index29 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"level"``:1,`</div><div class="line number31 index30 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"status"``:``"STATUS_ACTIVE"``,`</div><div class="line number32 index31 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"start"``:1346623200000,`</div><div class="line number33 index32 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"duration"``:2,`</div><div class="line number34 index33 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"end"``:1346795999999,`</div><div class="line number35 index34 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"startIsMilestone"``:``false``,`</div><div class="line number36 index35 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"endIsMilestone"``:``false``,`</div><div class="line number37 index36 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"assigs"``:[`</div><div class="line number38 index37 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number39 index38 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"resourceId"``:``"tmp_1"``,`</div><div class="line number40 index39 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_1345624980735"``,`</div><div class="line number41 index40 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"roleId"``:``"tmp_1"``,`</div><div class="line number42 index41 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"effort"``:36000000`</div><div class="line number43 index42 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``}`</div><div class="line number44 index43 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``],`</div><div class="line number45 index44 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"depends"``:``""``,`</div><div class="line number46 index45 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"description"``:``""``,`</div><div class="line number47 index46 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"progress"``:0`</div><div class="line number48 index47 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``},`</div><div class="line number49 index48 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number50 index49 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_fk1345624789530"``,`</div><div class="line number51 index50 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"name"``:``"phase 2"``,`</div><div class="line number52 index51 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"code"``:``""``,`</div><div class="line number53 index52 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"level"``:1,`</div><div class="line number54 index53 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"status"``:``"STATUS_SUSPENDED"``,`</div><div class="line number55 index54 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"start"``:1346796000000,`</div><div class="line number56 index55 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"duration"``:3,`</div><div class="line number57 index56 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"end"``:1347055199999,`</div><div class="line number58 index57 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"startIsMilestone"``:``false``,`</div><div class="line number59 index58 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"endIsMilestone"``:``false``,`</div><div class="line number60 index59 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"assigs"``:[`</div><div class="line number61 index60 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number62 index61 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"resourceId"``:``"tmp_2"``,`</div><div class="line number63 index62 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_1345624993405"``,`</div><div class="line number64 index63 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"roleId"``:``"tmp_2"``,`</div><div class="line number65 index64 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"effort"``:36000000`</div><div class="line number66 index65 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``}`</div><div class="line number67 index66 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``],`</div><div class="line number68 index67 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"depends"``:``"2"``,`</div><div class="line number69 index68 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"description"``:``""``,`</div><div class="line number70 index69 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"progress"``:0`</div><div class="line number71 index70 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``}`</div><div class="line number72 index71 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;``],`</div><div class="line number73 index72 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;``"resources"``:[`</div><div class="line number74 index73 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number75 index74 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_1"``,`</div><div class="line number76 index75 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"name"``:``"Resource 1"`</div><div class="line number77 index76 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``},`</div><div class="line number78 index77 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number79 index78 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_2"``,`</div><div class="line number80 index79 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"name"``:``"Resource 2"`</div><div class="line number81 index80 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``},`</div><div class="line number82 index81 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number83 index82 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_3"``,`</div><div class="line number84 index83 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"name"``:``"Resource 3"`</div><div class="line number85 index84 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``}`</div><div class="line number86 index85 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;``],``"roles"``:[`</div><div class="line number87 index86 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number88 index87 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_1"``,`</div><div class="line number89 index88 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"name"``:``"Project Manager"`</div><div class="line number90 index89 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;``},`</div><div class="line number91 index90 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;``{`</div><div class="line number92 index91 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"id"``:``"tmp_2"``,`</div><div class="line number93 index92 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;``"name"``:``"Worker"`</div><div class="line number94 index93 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;``}`</div><div class="line number95 index94 alt2">`&nbsp;&nbsp;``],`</div><div class="line number96 index95 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;``"canWrite"``:``true``,`</div><div class="line number97 index96 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;``"canWriteOnParent"``:``true``,`</div><div class="line number98 index97 alt1">`&nbsp;&nbsp;&nbsp;&nbsp;``"selectedRow"``:0,`</div><div class="line number99 index98 alt2">`&nbsp;&nbsp;&nbsp;&nbsp;``"deletedTaskIds"``:[],`</div><div class="line number100 index99 alt1">`&nbsp;&nbsp;``}`</div></div></td></tr></tbody></table></div></div>

# Status transition rules (aka project workflow)

Task statuses are a key feature of Teamwork, and our Gantt editor supports them in full.

Use the [demo](http://gantt.twproject.com/) page and try to close some tasks (change status to “completed”); you will see how dependent tasks/children will change their status according to the following rules:

*   **_any status_-&gt; STATUS_DONE**:&nbsp; may activate dependent tasks, both suspended and undefined. Will set to done all descendants.
*   **STATUS_FAILED -&gt; STATUS_DONE**:&nbsp; do nothing if not forced by hand.
*   **STATUS_UNDEFINED -&gt; STATUS_ACTIVE: **all children become active, if they have no dependencies.
*   **STATUS_SUSPENDED -&gt; STATUS_ACTIVE :** sets to active all children and their descendants that have no inhibiting dependencies.
*   **STATUS_DONE -&gt; STATUS_ACTIVE: **all those that have dependencies must be set to suspended.
*   **STATUS_FAILED -&gt; STATUS_ACTIVE: **nothing happens: child statuses must be reset by hand.
*   **<strong>_any status_**-&gt; STATUS_SUSPENDED</strong>: all active children and their active descendants become suspended. when not failed or forced
*   **<strong>_any status_**-&gt; STATUS_UNDEFINED</strong>: all active children and their active descendants become suspended. when not failed or forced.
*   **<strong>_any status_**-&gt; STATUS_FAILED</strong>: children and dependants are set to failed.

# A basic minimal implementation

The demo example is quite simple and commented, it should the right point to start.

Here I’ll sum-up what you’ll need to use our Gantt editor in your application:

first include javascript dependencies

<div><div id="highlighter_25225" class="syntaxhighlighter nogutter  xml"><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="code"><div class="container"><div class="line number1 index0 alt2">`&lt;``script` `src``=``"/jquery/1.7/jquery.min.js"``&gt;&lt;/``script``&gt;`</div><div class="line number2 index1 alt1">`&lt;``script` `src``=``"/jquery-ui.min.js"``&gt;&lt;/``script``&gt;`</div><div class="line number3 index2 alt2">&nbsp;</div><div class="line number4 index3 alt1">`&lt;``script` `src``=``"libs/jquery.livequery.min.js"``&gt;&lt;/``script``&gt;`</div><div class="line number5 index4 alt2">`&lt;``script` `src``=``"libs/jquery.timers.js"``&gt;&lt;/``script``&gt;`</div><div class="line number6 index5 alt1">`&lt;``script` `src``=``"libs/platform.js"``&gt;&lt;/``script``&gt;`</div><div class="line number7 index6 alt2">`&lt;``script` `src``=``"libs/date.js"``&gt;&lt;/``script``&gt;`</div><div class="line number8 index7 alt1">`&lt;``script` `src``=``"libs/i18nJs.js"``&gt;&lt;/``script``&gt;`</div><div class="line number9 index8 alt2">`&lt;``script` `src``=``"libs/dateField/jquery.dateField.js"``&gt;&lt;/``script``&gt;`</div><div class="line number10 index9 alt1">`&lt;``script` `src``=``"libs/JST/jquery.JST.js"``&gt;&lt;/``script``&gt;`</div><div class="line number11 index10 alt2">&nbsp;</div><div class="line number12 index11 alt1">`&lt;``script` `src``=``"ganttUtilities.js"``&gt;&lt;/``script``&gt;`</div><div class="line number13 index12 alt2">`&lt;``script` `src``=``"ganttTask.js"``&gt;&lt;/``script``&gt;`</div><div class="line number14 index13 alt1">`&lt;``script` `src``=``"ganttDrawer.js"``&gt;&lt;/``script``&gt;`</div><div class="line number15 index14 alt2">`&lt;``script` `src``=``"ganttGridEditor.js"``&gt;&lt;/``script``&gt;`</div><div class="line number16 index15 alt1">`&lt;``script` `src``=``"ganttMaster.js"``&gt;&lt;/``script``&gt;`</div></div></td></tr></tbody></table></div></div>

then some css

<div><div id="highlighter_532508" class="syntaxhighlighter nogutter  xml"><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="code"><div class="container"><div class="line number1 index0 alt2">`&lt;``link` `rel``=``stylesheet` `href``=``"platform.css"` `type``=``"text/css"``&gt;`</div><div class="line number2 index1 alt1">`&lt;``link` `rel``=``stylesheet` `href``=``"libs/dateField/jquery.dateField.css"` `type``=``"text/css"``&gt;`</div><div class="line number3 index2 alt2">`&lt;``link` `rel``=``stylesheet` `href``=``"gantt.css"` `type``=``"text/css"``&gt;`</div></div></td></tr></tbody></table></div></div>

then you need a div where to place the editor, something like:

<div><div id="highlighter_135253" class="syntaxhighlighter nogutter  xml"><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="code"><div class="container"><div class="line number1 index0 alt2">`&lt;``div` `id``=``"workSpace"` `style``=``"padding:0px; overflow-y:auto; overflow-x:hidden; border:1px solid #e5e5e5; position:relative; margin:0 5px; width:1024px; height:800px;"``&gt;&lt;/``div``&gt;`</div></div></td></tr></tbody></table></div></div>

now create the Gant editor and bind it to your div

<div><div id="highlighter_99242" class="syntaxhighlighter nogutter  jscript"><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="code"><div class="container"><div class="line number1 index0 alt2">`var` `ge = ``new` `GanttMaster();`</div><div class="line number2 index1 alt1">`ge.init($(``"#workSpace"``));`</div></div></td></tr></tbody></table></div></div>

your editor its ready to use.

## 

If you want to know how our Gantt editor works, go in depth by reading next chapter…

## 

# How it is built

Environment first!

## Libraries

Our Gantt editor is based on [jQuery](http://jquery.com/) and use some [jQuery UI](http://jqueryui.com/) components like draggable, sortable etc.

Other jQuery related libraries are used here like [livequery](http://docs.jquery.com/Plugins/livequery) and [timers](http://archive.plugins.jquery.com/project/timers).

For data selection I used one of&nbsp; my components (I have not yet published it but I will…; anyway its included here):

[![image](https://rbicchierai.files.wordpress.com/2012/08/image_thumb.png?w=213&amp;h=184 "image")](https://rbicchierai.files.wordpress.com/2012/08/image2.png)[![image](https://rbicchierai.files.wordpress.com/2012/08/image_thumb1.png?w=214&amp;h=184 "image")](https://rbicchierai.files.wordpress.com/2012/08/image3.png)

It supports date shortcuts like “t” (today), “y” (yesterday), “lm” (last month), “lq” (last quarter), “-4w” (4 week ago)&nbsp; and so on. See files on “/libs/dateField” folder for details. This component is MIT licensed so use it!

Another key component is a javascript template library called “JST” that I wrote some years ago and discussed in a [previous post “Easy going JavaScript templates”](https://roberto.open-lab.com/2010/09/14/easy-going-javascript-templates/).

It is used for creating editor side rows and Gantt task elements. The library is in “/libs/JST” folder; it is very powerful and I used it in several products.

Our Gantt editor uses extensively date computation and formatting.

I used [Matt Kruse’s date library](http://javascripttoolbox.com/lib/date/) with some extensions for managing holidays in date computation and with some changes for more comprehensive support of Java date formats and internationalization.

Our&nbsp;Gantt editor supports internationalization, but only English is implemented. Have a look at “/libs/i18n.js” file. Here you will find all the internationalization defaults, including the definition of a sample holidays calendar.

The last library used is “/libs/platform.js” that is a sort of toolbox for input validation, feedback management, extension of js objects (String, Array, Date) for cross-browser compatibility and other tricks.

I’m not very proud of this library and I cleaned it up many times with the secret hope to remove it completely, but it is very tightly linked to our “historic” development environment; if I had to fork the Gantt from our platform it would become difficult to maintain.

## Core objects

We have now arrived at the application’s core.

We divided the editor in three parts:

1.  the **GridEditor** object that manages the left part of the editor. Data editing is managed here.
2.  the **Ganttalendar** (sorry for the ugly name!) object that manages the right part of the editor with Gantt drawing, calendar scale, task date movement
3.  the **GantMaster** object that is responsible for the coordination of both sides, transactional management, event management and persistence.

    Your code should “talk” only with this object.

These objects are in the gridEditor.js, gantDrawer.js and gantMaster.js files respectively.

The entities managed are: **Task**, **Link**, **Resource**, **Role**, **Assignment**, and are defined in ganttTask.js file.

## Events

Once the Gantt Editor has been initialized

> var ge = new GanttMaster();
> 
> ge.init($(“#workSpace”));

it binds some events on the DOM object, in this case the DIV “workspace”.

Events bound are:

*   **refreshTasks.gantt**: perform a redraw of all tasks
*   **refreshTask.gantt**: accepts a task as parameter. Redraw the passed task:
*   **deleteCurrentTask.gantt**: delete the current selected task
*   **addAboveCurrentTask.gantt**: add a task above the current ones. The task inserted will be a brother of the current one
*   **addBelowCurrentTask.gantt**: add a task below the current ones. The task inserted will be a child of the current one
*   **indentCurrentTask.gantt**: the current task will become a child of the task above
*   **outdentCurrentTask.gantt**: the current task will become a brother of the task above
*   **moveUpCurrentTask.gantt**: the current task (and its own children) will be moved up
*   **moveDownCurrentTask.gantt**: the current task (and its own children) will be moved down
*   **zoomPlus.gantt**: restrict&nbsp; the time scale of the Gantt side (more detail)
*   **zoomMinus.gantt**: enlarge the time scale of the Gantt side (less detail)
*   **undo.gantt**: undo the last actions performed
*   **redo.gantt**: redo last actions

A basic usage for triggering an event will look like:

> $(‘#workSpace’).trigger(‘zoomMinus.gantt’);

When you perform an action in the project tree, the action could propagate along the tree. There are many constraints that must be respected like milestones, statuses, dependencies, boundaries and so on. Every constrain could make it impossible to complete the operation so we decided to wrap tree operations with a&nbsp; “transaction”; in case of constraint violation we rollback all the changes already done.

Events are transaction-safe, so you don’t need to worry about them.

## Methods

The GanttMaster object exposes some useful methods you may need for your application.

Be careful: unlike events, methods exposed are “low-level”, so you are responsible for managing transactions correctly; transactions are not managed unless otherwise specified.

Here is a list of most important methods:

### init (jQueryDomObject)

**description**: creates the Gantt editor, initializes project arrays, binds events.

_jQueryDomObject_: is a jQuery proxy for a DOM object tipically a &lt;div&gt; where you want to create the Gantt editor

**return**: nothing

### createTask (id, name, code, level, start, duration)

**description**: creates a Task object. The task created is not added to project, just created

_id_: task id

_name_: task name

_code_: task code

_level_: task indentation level. Root task is 0 (zero)

_start_: the task start date in millisecond

_duration_: task duration in days

**return**: the task created

### createResource (id, name)

**description**: creates a Resource object. The resource created is not added to resource list, just created

_id_: resource id

_name_: resource name

**return**: the resource created

### addTask (task, row)

**description**: adds a task to the project at the specified row

_task_: a Task object

_row_: row where to add the object, zero based

**return**: the task added

### loadProject(project)

**description**: loads a project on the editor. This method is transaction safe.

_project_: a project in json format as above defined in “Project Data Format” section.

**return**: nothing

### saveProject()

**description**: gets the project in json format as above defined in “Project Data Format” section

**return**: the json object

### loadTasks(tasks,row)

**description**: adds tasks to the current project from the specified row on

_tasks_: an array of Task object

_row_: row where to start adding tasks, zero based

**return**: nothing

### getTask(taskId)

**description**: retrieves a task by id

_tasksId_: the id of the task you want

**return**: a Task object

### getResource(resourceId)

**description**: retrieves a resource by id

_respurceId_: the id of the resource you want

**return**: a Resource object

## 

### changeTaskDates (task, start, end)

**description**: changes scheduling for a task in the project

_task_: task you want to change

_start_: the task start date in millisecond

_end_: task end in milliseconds

**return**: _true_ if changing was performed, _false_ if changes required are invalid. Error codes are set on current transaction.

### moveTask (task,newStart)

**description**: moves a task to a new starting date

_task_: task you want to move

_start_: the task start date in millisecond

**return**: _true_ if changing was performed, _false_ if changes required are invalid. Error codes are set on current transaction.

### updateLinks(task)

**description**: updates project link structure as defined in “task.depends” property

_task_: task you want to change

**return**: _true_ if changing was performed, _false_ if changes required are invalid. Error codes are set on current transaction.

### taskIsChanged ()

**description**: notifies GanttMaster that a task has been changed and enqueues a request for redrawing both sides. Redraw is executed asynchronously and only once after 50 milliseconds

**return**: _nothing_

### redraw()

**description**: redraw both sides. Redraw is executed immediately

**return**: _nothing_

### reset()

**description**: starts a new project and empties both sides

**return**: _nothing_

### showTaskEditor(taskId)

**desciption**: shows the complete task editor in popup

_taskId_: the id of the task you want to edit

**return**: _nothing_

### undo()

**description**: undoes the last operation performed. There is no limit to the number of operations (the limit is just the memory of your browser)

**return**: _nothing_

### redo()

**description**: redoes last operation undo-ed

**return**: _nothing_

### beginTransaction()

**description**: saves the current state of the project in memory. Transactions cannot be nested

**return**: _nothing_

### endTransaction()

**description**: closes the current transaction by making changes performed active. If there are errors set on the transaction, it rollbacks to previous state

**return**: _true _in case of&nbsp; successful commit_, false _if a rollback was performed

### setErrorOnTransaction(errorMessage, task))

**description**: sets an error message related to a Task object in the current transaction. If no transaction is started the message is displayed on console instead.

_errorMessage_: a string containing the error message

_task_: the Task object that generates the error

**return**: _nothing_

# Customization

The Gantt editor uses CSS so you can play customizing your Gantt editor look-and-feel.

Regarding internationalization, the question is a little bit complicated. As I’ve already said, actually only the English version is available.

The file “libs/i18n.js” is used for managing generic language/country specific data.&nbsp; There you can change the values for month names, day names, currency format, date format and some default message strings. Actually in our real environment ([Teamwork](http://twproject.com)) this file is server-side generated in base of user’s language settings.

In the same file you can/must change the implementation of the method isHoliday(date) that is used for taking care of&nbsp; working days. The current implementation supports both fixed holydays (like Christmas) and mobile ones (like Easter), but you can refine the implementation for your needs.

Gantt specific string are set on GanttMaster.messages object, and by default its values are in English: you can implement you own language.

# Recycling

There are lots of “tools” that can be reused; here is a list of some that I think may save a lot of time to developers:

**JST**: a javascript templating system, see here [previous post “Easy going JavaScript templates”](https://roberto.open-lab.com/2010/09/14/easy-going-javascript-templates/), but the version in Gantt is the updated ones (read until my last comment in the post linked!)

**DateField**: a jQuery calendar input component. No frills!

**Date/Time**: lots of functions that support multiple formats, relative dates, shortcuts etc. The changes from [Matt Kruse’s date library](http://javascripttoolbox.com/lib/date/)&nbsp;should be really useful for Java developers, and in general my version is a little bit more complete, even if the original its great by itself!

**Gridify**: a jQuery component that transforms a &lt;table&gt; making columns resizable. See it at work on the left side of Gantt editor

**Splittify**: a jQuery component that creates a splitter in a specified dom element. Used for splitting the editor from the Gantt part

**Transaction, undo-redo**:&nbsp; the idea and the implementation is very basic, so it can be used in many contexts

**Profiler**: a helpful tool for monitoring your javascript code performance

**Field validation**: validation function for email, url, date, time, integer, double, currency etc.

Everything is MIT!

I’m not sure if anyone can be interested on this stuff so for the moment that’s all, but in case someone is interested I’ll be pleased to publish a new post about them.

Every feedback will be really appreciated.