# WORK IN PROGRESS
###button

button api should be used as below in screen objects.

    button(:logical_name,locator)

>logical_name is a name to uniquely represent a button.  

>locator could be name, id, accessibility id ,xpath etc.. locators are assigned to object by developers during design.  
  
####Below methods are automatically created by using the above command

    logical_name  # this method is used to click the button  

    logical_name? # this method checks for existence of the button. returns true or false
                         
    logical_name_enabled?       # this method checks if the button is enabled. returns true or false.  

    logical_name_value          # this method checks if the button is enabled. returns text for value attribute.  

    logical_name_scroll             # this method scroll to the first element and click. (iOS Specific)  

    logical_name_scroll_dynamic(text)  # this method scroll to the first element with exact target  dynamic
                                                                            click on the element.(iOS Specific)  

    logical_name_scroll_(text)  # this method scroll to the first element with containing static text and
                                                           click on the button.(Android Specific)  

    logical_name_scroll_dynamic_(text)  # this method scroll to the first element with containing dynamic text and
                                                                           click on the button (Android Specific)  

    logical_name_scroll_exact_(text)  # this method scroll to the first element with exact dynamic text and
                                                                           click on the button (Android Specific)  

    logical_name_scroll_dynamic_exact_(text)  # this method scroll to the first element with exact dynamic text and
                                                                             click on the button (Android Specific)  

 
Please note that all the methods are automatically created with an extension to the logical name provided.

Example:

If I have a login button on the screen/page, I would define as below:

button(:login_button,"xpath~//UIButtonField")
 
Below  methods are automatically created
login_button
login_button?
login_button_enabled?
login_button_value
 
Usage:

class Login
 
     button(:login_button,"xpath~//UIButtonField")

          # DSL for clicking the login button

               def click_login_button
                   login_button # This will click on the button.
               end

          # DSL to check existence of login button

               def check_login_button
                   login_button?  # This will return true or false based on existence of button.
              end

          # DSL to check if button is enabled or not

               def enable_login_button
                   login_button_enabled? # This will return true or false if button is enabled or disabled.
              end

          # DSL to retrieve text for value attribute.

               def value_login_button
                   login_button_value  # This will return the text of value attribute.
              end

          # DSL to scroll on iOS application screen and click on button.
               
               button(:login_button,"xpath~//UIButtonField")

              def scroll_button
                   login_button_scroll            # This will not return any value. It will scroll on the screen until object found and click
                                                                  on the object i.e. button. This is iOS specific method and should not be used for android
                                                                 application.
              end

         # DSL to scroll on iOS application screen and click on button. This method should be used when button text is dynamic..
               
               button(:login_button,"UIButtonField")  # button API should have class name as shown in this example.
               OR
               button(:login_button,"UIButtonField/UIButtonFieldtext")  # button API should have class name as shown in this example.


              def scroll_button
                   login_button_scroll_dynamic(text)    # This will not return any value. we need to pass button text or name as parameter.
                                                                                      It will scroll on the screen until object with same name found and click on
                                                                                     the object i.e. button. This is iOS specific method and should not be used
                                                                                     for android application.
              end

        # DSL to scroll on Android application screen and click on button. This method should be used when button text is static...
                            
               button(:login_button,"xpath~//UIButtonField")
    
              def scroll_button
                   login_button_scroll_(text)            # This will not return any value. we need to pass button text or
                                                                             name[containing targeted text or name] as parameter.It will scroll on the
                                                                              screen until object with same name found and click on the
                                                                             object i.e. button. This is Android specific method and should not be used
                                                                            for iOS application. This method matches with containing text for the
                                                                            button on the screen and click on it.
              end

       # DSL to scroll on Android application screen and click on button. This method should be used when button text is dynamic......
                           
               button(:login_button,"UIButtonField")  # button API should have class name as shown in this example.
               OR
               button(:login_button,"UIButtonField/UIButtonFieldtext")  # button API should have class name as shown in this example.
   
              def scroll_button
                   login_button_scroll_dynamic_(text)       # This will not return any value. we need to pass button text or name
                                                                                           [containing targeted text or name] as parameter.It will scroll on the screen
                                                                                           until object with same name found and click on the
                                                                                           object i.e. button. This is Android specific method and should not be used
                                                                                           for iOS application. This method matches with containing text for the button
                                                                                           on the screen and click on it.
              end

       # DSL to scroll on Android application screen and click on button. This method should be used when button text is static. it matches with exact text.
                           
               button(:login_button,"xpath~//UIButtonField")
   
              def scroll_button
                   login_button_scroll_exact_(text)       # This will not return any value. we need to pass button text or name
                                                                                      [EXACT text or name] as parameter. It will scroll on the screen until
                                                                                      object with same name found and click on the
                                                                                     object i.e. button. This is Android specific method and should not be used
                                                                                      for iOS application. This method matches with exact text for the button on
                                                                                      the screen and click on it.
              end

       # DSL to scroll on Android application screen and click on button. This method should be used when button text is dynamic. it matches with exact text.
                           
               button(:login_button,"UIButtonField")  # button API should have class name as shown in this example.
               OR
               button(:login_button,"UIButtonField/UIButtonFieldtext")  # button API should have class name as shown in this example.
   
              def scroll_button
                   login_button_scroll_dynamic_exact_(text)       # This will not return any value. we need to pass button text or name
                                                                                                    [EXACT text or name] as parameter. It will scroll on the screen until object
                                                                                                    with same name found and click on the object i.e. button.
                                                                                                    This is Android specific method and should not be used
                                                                                                   for iOS application. This method matches with exact text for the button on
                                                                                                  the screen and click on it.
              end

end