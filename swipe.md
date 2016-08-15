#WORK IN PROGRESS

swipe is an instance method  

    swipe(start_x, start_y, end_x, end_y, touch_count, duration)  

    #:start_x (int) — Where to start swiping, on the x axis. Default 0.
    #:start_y (int) — Where to start swiping, on the y axis. Default 0.
    #:end_x (int) — Where to end swiping, on the x axis. Default 0.
    #:end_y (int) — Where to end swiping, on the y axis. Default 0.
    #:duration (int) — How long the actual swipe takes to complete in milliseconds.

####Best Practices  

Always use this method in screens or pages.

scroll_down_find(locator, locator_value, num_loop) : This method is used to scroll from top to bottom until object is found.
locator — locator such as class , xpath, name , id etc..
locator_value — object locator value
num_loop :  Loop time out . if you do not specify then default is 15 times. 
 
scroll_down_click(locator, locator_value, num_loop) : This method is used to scroll from top to bottom until object is found and click on the object.
locator — locator such as class , xpath, name , id etc..
locator_value — object locator value
num_loop :  Loop time out . if you do not specify then default is 15 times.

drag_and_drop_element(source_locator, source_locator_value, target_locator, target_locator_value) : This method is used to drag on scroll from source element to target element.
source_locator — locator such as class , xpath, name , id etc..
source_locator — locator such as class , xpath, name , id etc..
target_locator_value — object locator value
target_locator_value — object locator value