#Configuration#
Configuration is made using single w3.org XML document.

This XML document is passed to **RunnerManager** object instantination.  RunnerManager constructor creates objects and perform action accordong XML elements found in passed XML document.  
In general, **RummerManager** (and lower level configuration routines) uses element attributes to get some information about object maintenence passing the remaining Node down to configure the creating object.

XML Document Elements for **RunnerManager** is distinguised by theirs elements's names.  
There could be:
* **factory**    - factory objects (that in run-time creates working modules);
* **task**       - modules chain definition to be performed in runtime in working thread;
* **pool**       - thread pool (subclass of **ThreadPoolExecutor**) where working thread are;
* **changepool** - change threadpoll settings;
* **start**      - start task execution in defined pool;
* **comment**    - comments, just skipped in processing;
* **log**        - strings to be placed into log;

XML Element itself is passed as parameter to new created object.

##Factory##
Factory element should implement NewRunnerInterface (consists of single newRunnerInterface(Element conf) method).  
We use following attributes of the element:
* name  - to make references to this objext under task creation;
* class - to load class implementing the factory

The node of element is passed to the element constructor.  
If the said class could be loaded, the class hasn't constructor with Element argument or doesn't implement NewRunnerInerface then factory element creation aborted. If "name" is omitted, "default" used. The "name" value is case sensutive. Next definition with the same "name" value overrides exisiting factory object with the name.

##Task##
Task list. This element determines list of modules (invoked via **RunnerInterface**) to be invoked in worker therad in runtime. Each subelement in the element in general determines a module with **RunnerInterface** interface to be invoked. Subelements are: 
* **comment** - skipped;
* **log**     - to be written in log
* **factory** - holds the name of factory in "name" 

