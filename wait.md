# WORK IN PROGRESS

Note: The default synchronization/wait time/timeout is given in capabilities during the session start up. Use below methods if you want to modify based on your needs.

Two wait instance methods are defined
wait_until
wait_step

wait_until (timeout, message, &block) 
    # timeout: default timeout is 5 seconds. Add an integer value if you want to increase or decrease the timeout.
    # message: message parameter adds message to the log
    # add a block where you want to start using this timeout value

***    This method changes the timeout for all the subsequent actions in the current session.

Usage   
    
     wait_until(10, "some_message") do
         login?
     end


wait_step (timeout, message, &block) 
    # timeout: default timeout is 5 seconds. Add an integer value if you want to increase or decrease the timeout.
    # message: message parameter adds message to the log
    # add a block where you want to start using this timeout value

***    This method changes the timeout only for the current action or method.

Usage  
    
     wait_step(10, "some_message") do
         login?
     end
 




Best Practices
Always use these methods in screens/pages.