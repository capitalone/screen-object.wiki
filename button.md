# WORK IN PROGRESS
###button

button api should be used as below in screen objects.

    button(:logical_name,locator)

>logical_name is a name to uniquely represent a button.  

>locator could be name, id, accessibility id ,xpath etc.. locators are assigned to object by developers during design.  
  
####Below methods are automatically created by using the above command
  

>below method is used to click the button  
 
    logical_name  
  
>below method checks for existence of the button. returns true or false  

    logical_name?  
 
>below method checks if the button is enabled. returns true or false.  
                           
    logical_name_enabled?  

>below method checks if the button is enabled. returns text for value attribute.  
 
    logical_name_value  
  
>below method scroll to the first element and click. (iOS Specific)  
    
    logical_name_scroll  
              
>below method scroll to the first element with exact target  dynamic click on the element.(iOS Specific)  
  
    logical_name_scroll_dynamic(text)  
  
>below method scroll to the first element with containing static text and click on the button.(Android Specific)  

    logical_name_scroll_(text)  

 
>below method scroll to the first element with containing dynamic text and click on the button (Android Specific)  
 
    logical_name_scroll_dynamic_(text)  
  
>below method scroll to the first element with exact dynamic text and click on the button (Android Specific)   

    logical_name_scroll_exact_(text)  
  
>below method scroll to the first element with exact dynamic text and click on the button (Android Specific)  
  
    logical_name_scroll_dynamic_exact_(text)  

 
>Please note that all the methods are automatically created with an extension to the logical name provided.

###Example:

If I have a login button on the screen/page, I would define as below:

    button(:login_button,"xpath~//UIButtonField")
 
Below  methods are automatically created  

login_button  

login_button?  

login_button_enabled?  

login_button_value  

 
