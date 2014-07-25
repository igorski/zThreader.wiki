This page documents the API available to **zThreader** and **zThread**-usage. First up an explanation : a zThread is basically a class that can separate a heavy operation into several iterations, which are executed whenever the CPU has free resources, this to ensure that an application remains responsive and smooth during heavy calculations and to omit the dreaded script timeout that can lead to browser crashes!

In JavaScript there is no true threading and Workers leave you with a limited scope of application, and as such, when a process takes a long time to complete this will stall remaining script execution (which in the worst case can affect the rendering of on-screen elements, leaving your application in what appears to be a frozen state as not even a page scroll can render smoothly until the heavy operation has finished!).

zThreader is a cross platform method that divides script execution evenly amongst heavy operations, making sure there is enough CPU resources left for updating the screen and running other (asynchronous) script operations.

It is important to realize that it is up to you to write your operations in such a manner that it can be executed in separate iterations (consider having to do a loop of up to 15,000,000 cycles, you'd have to write the logic so that you can break the loop and continue where you left off - for instance: doing 500,000 cycles per iteration). The zThread and its zThreader manager will take care off executing the code whenever the processor is idle. It is also important to notice that a zThreaded operation will run slower than running it without iterations, but by writing an efficient iterated function, the difference can be negligible, and the benefit of having a responsive, smooth application makes it worth the effort!

## zgor.ZThreader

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

**stop**

Removes all registered threads from the zThreader and stop listening to allotted CPU time, basically flushing the existing queue.

**getAmountOfThreads**

Returns the number of actively running threads.

**setPriority**( aPercentage )

Where _aPercentage_ is a numerical value between 0 - 1 to dictate the amount of CPU resources we'd like to distribute to the zThreader.

### zgor.ZThread

TODO: write the thing