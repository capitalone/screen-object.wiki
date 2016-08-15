# WORK IN PROGRESS

text_field api should be used as below in screen objects.

text_field(:logical_name,Locator)

logical_name is any name that you want to give to uniquely represent a button.
Locator is the one that you want to give to uniquely identify the element on the page. Example : name, id, accessibility id ,xpath etc..

below methods are automatically created by using the above command

logical_name                                    # this method is used to get the text from text field
logical_name?                                  # this method checks for the existence of the text field. returns true or false.
logical_name=argument                 # this method is used to enter value in text field
clear_logical_name                         # this method is used to clear the value in the text field.
logical_name_value                        # this method returns the value on the screen for this text field.

Please note that all the methods are automatically created with an extension to the logical name provided.

Example:

If I have a 'username' text field on the screen/page, I would define as below:

text_field(:username,"xpath~//UITextField")

Below methods are automatically created
username
username_text?
username=argument
clear_username
username_value
 
Usage:

class Login
 
    text_field(:username,"xpath~//UITextField")

          # DSL to retrieve text of the attribute text for username text field.

              def get_username_text_field
                  username # This will return text of attribute 'text' for username text field.
              end

          # DSL to check existence of username text_field

              def check_username_text_field
                  username? # This will return true or false based on existence of username text field.
              end

        # DSL for entering text in username text field.

              def set_username_text_field(username)
                    self.username=username   # This method will enter text into username text field.
              end

        # DSL to clear pre populated text from username text field.

              def clear_username_text_field
                    clear_username # This will clear the text of username text field.
              end
 
          # DSL to retrieve text for value attribute.

              def value_username_text_field
                  username_value  # This will return the text of 'value' attribute.
              end
end