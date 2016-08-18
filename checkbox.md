check box api should be used as below in screen objects.

    checkbox(:logical_name,locator)

>logical_name is a name to uniquely represent a button.  

>locator could be name, id, accessibility id ,xpath etc.. locators are assigned to object by developers during design. For example, xpath locator should be defined as follows, "xpath~//UICheckBox".

####Below methods are automatically created by using the above checkbox method



>Below method is used to check the check box  

    check_logical_name  

>Below method is used to uncheck the check box if it is already checked  
          
    uncheck_logical_name  

>Below method is used to check existence of check box. return true or false  

    logical_name?  

>Below method checks if the box is checked. returns true or false  

    logical_name_checked?


####Example

>If I have a 'Remember Me' check box on the mobile screen, I would define as below:  


    checkbox(:remember_me,"xpath~//UICheckBox")

Below methods are automatically created

check_remember_me  

uncheck_remember_me  

remember_me?  

remember_me_checked?  
  

 
####Usage:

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