# WORK IN PROGRESS
There are few instance methods for scroll.

>Below method is used to scroll from top to bottom until object is found (Android specific method).  

    scroll_down_find(locator, locator_value, num_loop)  
 
    #  locator — locator such as class , xpath, name , id etc..  
    #  locator_value — object locator value which is actual xpath, id, name etc
    #  num_loop :  Loop time out . if you do not specify then default is 15 times.  
 
>method is used to scroll from top to bottom until object is found and click on the object.  
 
    scroll_down_click(locator, locator_value, num_loop)  
 
    #  locator — locator such as class , xpath, name , id etc..  
    #  locator_value — object locator value which is actual xpath, id, name etc 
    #  num_loop :  Loop time out . if you do not specify then default is 15 times.

####Below method is used to drag on scroll from source element to target element.

    drag_and_drop_element(source_locator, source_locator_value, target_locator, target_locator_value)

    #  source_locator — locator such as class , xpath, name , id etc..  
    #  source_locator_value — which is actual xpath, id, name etc  
    #  target_locator — locator such as class , xpath, name , id etc.. 
    #  target_locator_value — which is actual xpath, id, name etc