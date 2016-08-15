text api should be used as below in screen objects.

    text(:logical_name,Locator)

logical_name is a name to uniquely represent a button.  

locator could be name, id, accessibility id ,xpath etc.. locators are assigned to object by developers during design.  


####Below methods are automatically created by using the above command  
  
>below method is used to click the text  
  
    logical_name  
 
>below method checks for the existence of the text. returns true or false  
       
    logical_name?  
  
>this method returns the text on the screen. It is like get_text method  
                            
    logical_name_text  

>this method returns the value on the screen  
                     
    logical_name_value  

>this method checks if the text that is sent as argument exists on the screen. Returns true or false
                 
    logical_name_dynamic?(argument)  



####Example

If I have a 'Welcome' text on the screen/page, assuming 'UITextField' as xpath, I would call the api/method as below

text(:welcome_text,"xpath~//UITextField")

Below  methods are automatically generated
welcome_text
welcome_text?
welcome_text_text
welcome_text_value
welcome_text_dynamic?(text)
 
Usage:

    class Login
 
      text(:welcome_text,"xpath~//UITextField")

          # DSL for clicking the Welcome text.

              def click_welcome_text
                    welcome_text # This will click on the Welcome text on the screen.
              end

          # DSL to check existence of welcome text

              def check_welcome_text
                  welcome_text? # This will return true or false based on existence of Welcome text.
              end

          # DSL to retrieve text of the attribute text.

              def get_welcome_text
                  welcome_text_text # This will return text of attribute 'text'.
              end

          # DSL to retrieve text for value attribute.

              def value_welcome_text
                  welcome_text_value  # This will return the text of 'value' attribute.
              end

text(:welcome_text,"UITextField")
logical_name_dynamic?(text) Usage:

suppose 'Welcome guest' text appears on the screen for non logged in user and it changes when user logged in on the screen and appears as 'Welcome <guest_name>'. this would be treated as dynamic text since it would be changing based on guest name.
   
text(:welcome_guest,"xpath~//UITextField")

          # DSL to check if the text that is sent as argument exists on the screen. Returns true or false
            def dynamic_welcome_guest(Welcome_<guest_name>)
                  welcome_text_dynamic?(welcome_<guest_name>)  # This will return true or false based welcome text exists on the screen.
              end
end