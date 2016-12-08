Welcome to the jQueryGantt wiki!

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