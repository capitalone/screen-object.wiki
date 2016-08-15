# WORK IN PROGRESS

check box api should be used as below in screen objects.

checkbox(:logical_name,Locator)

logical_name is any name that you want to give to uniquely represent a button.
Locator is the one that you want to give to uniquely identify the element on the page. Example : name, id, accessibility id ,xpath etc..

below methods are automatically created by using the above command

check_logical_name          # this method is used to check the check box.
uncheck_logical_name      # this method is used to uncheck the check box if it is already checked.
logical_name?                    # this method is used to check existence of check box. return true or false.
logical_name_checked?    # this method returns true or false based on if check box is checked or not.

Please note that all the methods are automatically created with an extension to the logical name provided.

Example:

If I have a 'Remember Me' check box on the screen/page, I would define as below:

checkbox(:remember_me,"xpath~//UICheckBox")

Below methods are automatically created
check_remember_me
uncheck_remember_me
remember_me?
remember_me_checked?
 
Usage:

class Login
 
    checkbox(:remember_me,"xpath~//UICheckBox")

          # DSL to check the remember me check box.

              def check_remember_me_checkbox
                check_remember_me # This method will check the check box.
              end

          # DSL to uncheck remember me check box

              def uncheck_remmeber_me_check_box
                  uncheck_remember_me # This method will uncheck the check box if its checked.
              end

        # DSL for checking if remember me check box is exist..

              def exist_remember_me_check_box
                    remember_me? # This method is used to return true or false based on 'remember me' check box exist.
              end

        # DSL to check remember me check box checked or not

              def check_remember_me_checked
                    remember_me_checked? # This method will check if remember me checked?. return true or false based on checked?
              end
end