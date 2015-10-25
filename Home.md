Welcome to the Human_Robots_Interaction_Fall15 wiki!

Creating your first project:

1- log in to your HR-OS1 robot  
2- cd HROS1-Framework/Linux/project   
3- git clone https://github.com/Anmar1985/Human_Robots_Interaction_Fall15.git   
4- cd Human_Robots_Interaction_Fall15   
5- sudo make   
6- python helloRobot.py   


The robot "should" stand and sit repeatedly until you stop it with CTRL+'Z' .   
You can type "nano helloRobot.py" to view the code and work you magic :)  

You may also want to check the other sample code: "nano test.py"   

Then you should be able to import the api.py module no matter where it is located and it should work.   

The test.py file shows how to use it. The api.py file must be in the same folder as the script you are running.


NOTE, N.B. , ATTN. , CAUTION

Be careful with the motor value, if you enter a value that exceeds the physical motion limit the servo will burn.     
USE api.GetMotorValue(Servo ID#) to get the limits of the servo you want to move, and use those limits in your code.