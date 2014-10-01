This page documents the API available to **zThreader** and **zThread**-usage. First up an explanation : a zThread is basically a class that can separate a heavy operation into several iterations, which are executed whenever the CPU has free resources, this to ensure that an application remains responsive and smooth during heavy calculations and to omit the dreaded script timeout that can lead to browser crashes!

In JavaScript there is no true threading and Workers leave you with a limited scope of application, and as such, when a process takes a long time to complete this will stall remaining script execution (which in the worst case can affect the rendering of on-screen elements, leaving your application in what appears to be a frozen state as not even a page scroll can render smoothly until the heavy operation has finished!).

zThreader is a cross platform method that divides script execution evenly amongst heavy operations, making sure there is enough CPU resources left for updating the screen and running other (asynchronous) script operations. Additionally, you have the benefit of creating Java / C-style daemons (i.e. repeated operations that never finish during the application lifetime) without halting all other script execution!

Note : if you desire your custom thread to be finite and used only for performing a single (but heavy!) calculation: it is important to realize that it is up to you to write your operation in such a manner that it can be executed in separate iterations (consider having to do a loop of up to 15,000,000 cycles, you'd have to write the logic so that you can break the loop and continue where you left off). The zThread and its zThreader manager will take care off executing the code whenever the processor is idle. It is also important to notice that a zThreaded operation will run slower than running it synchronously in one go, but by writing an efficient iterated function, the difference can be negligible, and the benefit of having a responsive, smooth application makes it worth the effort!

## zThreader

Can be seen as a "static class" managing individual "threads". Each zThread will automatically register itself into (and out of) the zThreader when required.

The zThreader uses _requestAnimationFrame_ which basically means the browser sends a signal whenever it is ready to perform another set of operations (for instance: if you were to switch to another tab in the browser, the application running in the previous tab is suspended as no requests will be fulfilled by the browser). This is essentially to use less processor resources, save battery life on your tablet/phone and to ensure no animations keep running in animated applications). zThreader uses the requestAnimationFrame to manage execution of the registered threads. By setting the zThreader _priority_, you basically specify a percentage of CPU resources which are allotted to executing the individual thread operations. When the allotted percentage has been spent on running threads, the remainder is free for the browser to continue executing other script operations / render the screen.

When an individual thread has finished all its required operations, it will automatically remove itself from the zThreader manager, which in turn will dedicate more time to the remaining threads, speeding up their individual processes, until they have all finished.

If there are no threads registered (or all have completed their process), zThreader will unregister itself (_cancelAnimationFrame_) until it is needed again.

### zThreader public methods:

**init**( priority, fps )

where _priority_ is a percentage (in the 0 to 1 range) which dictates how much % of the CPU will be used upon each thread execution. Even a 100 % (1) allocation will keep the application more responsive as it would be in non-threaded execution. Lower values ensure smooth animations will retain their smoothness.

_fps_ is an optional value (defaults to 60) and implies "frames per second", which will make more sense if your application also uses strictly timed animations (for instance: a game). Syncing this to the animations ensures an even distribution of CPU resources between running the threaded functions and the animation rendering.

Running this method once is the minimum you need to actually use zThreader within your application. The following public methods are all accessed by individual zThreads:

**add**( zThread )

Invoked by given _zThread_ when its run-method is invoked. This adds a new zThread to the thread list, allowing zThreader to manage it (and thus execute its operations when resources are available). If this is the first addition of a Thread, the zThreader will automatically start listening to allotted CPU time.

**remove**( zThread )

Invoked by given _zThread_ when it has completed its operations. This removes the zThread from the thread list. If this leads to an empty thread list, the zThreader will automatically stop listening to allotted CPU time, remaining idle.

**hasThread**( zThread )

Returns a boolean value whether given _zThread_ is currently being managed by the zThreader.

**stop**()

Removes all registered threads from the zThreader and stop listening to allotted CPU time, basically flushing the existing queue.

**getAmountOfThreads**()

Returns the number of actively running threads.

**setPriority**( aPercentage )

Where _aPercentage_ is a numerical value between 0 - 1 to dictate the amount of CPU resources we'd like to distribute to the zThreader.

## zThread

A _zThread_ is a function/"class"-instance. As such, your custom threads' prototype must extend a zThread. A custom zThread should ideally only contain a custom _executeInternal_-function body where your custom operations are executed. A zThread should be instantiated and its _run_-method must be invoked, after which it can be ignored as invoking _run_ will ensure it will register itself into the ZThreader who will execute it as it sees fit, and removes it when ready. As such you need to maintain no reference to the zThread so it will be garbage collected automatically and memory can be freed when it has completed it's life cycle.

### zThread constructor and public methods:

**zThread**( aOptionalCallback )

Constructs a new zThread instance. _aOptionalCallback_ is an optional Function reference. This is a method that will be executed once the zThread has completed its operation, you can use this to tie together (asynchronous) application logic that is dependent upon the zThread operation results.

**run**()

Will register the thread into the zThreader, which in turn will execute its operations as it sees fit.

**execute**()

Invoked by the zThreader when the CPU has allotted time for this thread, this method shouldn't be invoked manually. Your custom zThread extension mustn't override this method, but rather override _executeInternal_

**pause**()

Halts a threads execution until _unpause_ has been invoked. This will leave the thread inside the zThreader, but will divide its allocated time over the remaining threads.

**unpause**()

Resumes a paused threads execution.

**sleep**( timeoutInMilliseconds )

Can be invoked to temporarily suspend a threads execution (for the given timeout period in milliseconds). During the timeout the thread will not execute its operations and the zThreader will increase allotted time for the remaining (active) threads.

**stop**()

Will halt the threads execution and remove it from the zThreader. Should be used when it is feasible to dispose a unfinished thread.

**isExecutable**()

Returns a boolean indicating whether the thread can be executed (if _sleep_ or _pause_ have been invoked it should be suspended and thus return false). This is queried by the zThreader prior to execution.

### zThread protected methods:

**_executeInternal**()

This method must be overridden by your custom zThread. It is here where your operations are executed. This method must return a boolean value which is *true* when the thread has finished all its operations and can be removed from the zThreader. If the thread still hasn't finished, it must return *false* to instruct the base _execute_-method that the thread must remain registered in the zThreader, so it can continue to execute on the next available time slot.

Note that if your threads custom operation is loop-based (i.e. uses iterations and thus: can _finish_), you can use the protected __iterations_-property of the zThread (which is always 0 once it starts running) to monitor progress. For instance: if you are to perform a calculation over a maximum of 15 million iterations, you can query and increment _iterations inside this function body to "continue where you left off" in between adjacent executions invoked by the zThreader.

**handleComplete**()

Automatically invoked by the zThread base _execute_-method once its operations have completed. This will unregister the zThread from the zThreader and invoke the registered callback (if there was one). After completion the zThread can be garbage collected (unless strong references to it remain within your application).