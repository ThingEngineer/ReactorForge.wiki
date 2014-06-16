## ReactorGraph

[ReactorGraph](https://github.com/joshcam/ReactorForge/tree/master/software/processing/ReactorGraph) is a Processing sketch that graphs and logs data sent over a serial connection. Processing is free to [download](http://processing.org/), easy to learn and open source.

ReactorGraph was written in the early stages of design to help me visualize operational parameters while the induction heater was running. 

Going from this:
![Before ReactorGraph](https://raw.github.com/joshcam/ReactorForge/master/doc/images/processing_before.png)

To this made all the difference in helping me understand the underlying processes at work.
![After ReactorGraph](https://raw.github.com/joshcam/ReactorForge/master/doc/images/processing_after.png)

This is also extremely helpful for control loop tuning. (PID, etc.) You can send data back to the running process, real time, and see the results immediately in the output. It's not a top priority right now but I do have plans to make a complete user interface, right now all setup and configuration must be done in the rg_config.json file. Although ReactorGraph works well as is, it is very much a work in progress and changed often, as needed.