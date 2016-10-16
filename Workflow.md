#Workflow#
Workflow within a thread is sequential.  

On start the therad is in idle mode building its modulelist as **RunnerInterface** array. If the build is failed, futher progress is stopped and the thread is remains in idle mode.  
Once modulelist is built successfully, the thread can canghe mode into runnig and start executing the modulelist.
Modulelist is executed (in general case) sequentually, step by step increasing **RunnerInterface** array index. Output of one module (**RunningData** object) is input for following module.
In some cases this behavior can be changed:
* code = JUMPn, index is added to given offset (that could be negative enablig iteration cycles for examplr);
* code = JUMPi, index is set to named module position with given name
* code = CALL,  invocation by name to subroutine to be reformed,
* code = RET,   return from subroutine to be performed.
