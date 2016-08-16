#WORK IN PROGRESS

swipe is an instance method  

    swipe(start_x, start_y, end_x, end_y, touch_count, duration)  

    #:start_x (int) — Where to start swiping, on the x axis. Default 0.
    #:start_y (int) — Where to start swiping, on the y axis. Default 0.
    #:end_x (int) — Where to end swiping, on the x axis. Default 0.
    #:end_y (int) — Where to end swiping, on the y axis. Default 0.
    #:duration (int) — How long the actual swipe takes to complete in milliseconds.

####Best Practices  

Always use this method in a DSL method inside screen object.
