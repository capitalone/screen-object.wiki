#WORK IN PROGRESS

image api should be used as below in screen objects.

image(:logical_name,Locator)

logical_name is any name that you want to give to uniquely represent a button.
Locator is the one that you want to give to uniquely identify the element on the page. Example : name, id, accessibility id ,xpath etc..

below methods are automatically created by using the above command

logical_name                                    # this method is used to click on image
logical_name?                                  # this method checks for the existence of the image. returns true or false.
 
Please note that all the methods are automatically created with an extension to the logical name provided.

Example:

If I have a 'capitalone logo' image on the screen/page, I would define as below:

image(:capitalone_logo_image,"xpath~//UIImage")Below methods are automatically created

capitalone_logo_image
capitalone_logo_image?
 
Usage:

class Login
 
    image(:capitalone_logo_image,"xpath~//UIImage")

          # DSL to click on capitalone Image logo.

              def click_capitalone_image
                  capitalone_logo_image  # This method is used to click on image
              end

          # DSL to check existence of capital one logo image

              def check_capitalone_logo_image
                  capitalone_logo_image? # This will return true or false based on existence of logo.
              end
end