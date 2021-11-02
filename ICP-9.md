ICP Group:  8

Name :- Vamsi Gottugundala

Email:- vgymc@umsystem.edu


**** My Partner ****

Name:- Preethi Mondem

Email:- pmt4h@umsystem.edu

partner repository:- https://github.com/UMKC-APL-WebMobileProgramming/ICP9-PreethiMondem

**** My report, video and source code links ****

report link:- https://github.com/VAMSIREDDY-G/WebProgramming/wiki/ICP-9

video link:- https://drive.google.com/drive/folders/13zfxYdWNAYWVF1sCZXIFSUf0_b9Sy3Ba?usp=sharing

source link:- https://github.com/UMKC-APL-WebMobileProgramming/ICP9-VAMSIREDDY-G/tree/main/Pizzas/app/src

### Project structure
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/dire.PNG)


### AndroidManifest.xml file
This file contains App's activities, Services, Permissions requested by apps, minimum API required etc.,.

![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/manifest.PNG)

### activity_main GUI design

![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/Main_GUI.PNG)

Here we design GUI of the app by dragging the elements and dropping them in the location where we want to display and each element has unique id. When performing these tasks, simultaneously xml code will be automatically generated.

### activity_main.xml file

This file contains the GUI code.

![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainXML1.PNG)
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainXML2.PNG)
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainXML3.PNG)
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainXML4.PNG)
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainXML5.PNG)

### MainActivity.java file

Here we take user name, number of pizzas and toppings the user wants to add.
We have to button => order and summary.

By clicking on the order button sendMail() gets executed .

sendMail()=> further calls submitOrder() where this method contains logic to read the user input and creates summary message(using createOrderSummary() ) and calculates total cost (using calculatePrice()).And then sendMail() will navigate to gmail app.

By clicking on the summary button summFun() gets executed .

summFun()=> further calls submitOrder() where this method contains logic to read the user input and creates summary message(using createOrderSummary() ) and calculates total cost (using calculatePrice()).And will navigate to Summary_Activity Page.

increment()=> This method gets called by clicking the "-" button. This method decreases the quantity.

decrement()=> This method gets called by clicking the "+" button. This method increases the quantity.

display()=> used to diaplay quantity.


![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainJavaCode1.PNG)
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainJavaCode2.PNG)
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainJavaCode3.PNG)
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainJavaCode4.PNG)
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainJavaCode5.PNG)
![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/mainJavaCode6.PNG)

### activity_Summary GUI

![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/SummaryGUI.PNG)

### activity_Summary.xml file

![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/SummXML1.PNG)

![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/SummXML2.PNG)

### SummaryActivity.java file

In this file we wrote code to display the order summary and we used a button if we want to navigate back to the order page(Main activity).

![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/summJava1.PNG)

![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/summJava2.PNG)


## OUTPUT:-

We have used Emulator to deploy the output.

![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/intial1.PNG)



Initial the application will display order page(MainActivity)


![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/initial2.PNG)



Now we entered the quantity, name and toppings


![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/order1.PNG)



Now we clicked order button , so it will navigate to gmail app and will show the corresponding message in compose tab.


![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/Gmail1.PNG) 



Now we want to see the summary of the order, In order to do that we click on summary button.


![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/Summ1.PNG)



When we click on Go to order button it will redirect to main activity page.


![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/Goback.PNG)



If we try to decrease the quantity less than 1 then error message will be generated.


![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/error1.PNG)



If we try to order more than 100 Pizzas the it will generate the error message.


![](https://github.com/VAMSIREDDY-G/WebProgramming/blob/main/ICP9Documentation/Error2.PNG)















