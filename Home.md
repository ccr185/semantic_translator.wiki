Welcome to the semantic_translator wiki!

This wiki contains all the information necessary to get up and running with the semantic translator back-end.
It has been developed to work directly with [[VariaMos|https://variamos.azurewebsites.net]] and a portion of the
configuration must be done on the front-end in order to interact with the server.

First things first, you will want to install and get the application running locally so that it is available
for the front-end. Since many of the operations made by the back-end are very CPU heavy, it will run locally
as a Docker Container.

Please see this section for details: [[Running and Deploying the application]]

Once your system is operational, you can begin defining the semantics of your language in VariaMos. In this
section ([[Defining a Language's Semantics]]) we go through multiple examples of how to achieve this.

Finally, once the language has semantics in place, it is now possible to begin placing queries to analyze your models
and find concrete solutions. Details are in the following section of the wiki: [[Writing Queries]]