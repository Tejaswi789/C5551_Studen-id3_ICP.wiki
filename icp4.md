# Student Class Id: 3
Student Name: Tejaswi Ayyadapu
Partner Name: Priyanka Gaikwad

# Problem statement

1.Change the login username and password validation to your name and password.

2.Change the Translate activity so that the user will be able to select any two of the available languages one as his source and the other as the target language to be translated to.

3.Create a logout button in translate page to take back the user to login page

Approach:

### 1.changing username and password to our name and password

![](https://github.com/Tejaswi789/C5551_Studen-id3_ICP/blob/master/ICP_4/Documenatation/booleanfun.PNG)


### 2.Translate activity 

first language is english
Second language has many languages mentioned in the code in switch case

![](https://github.com/Tejaswi789/C5551_Studen-id3_ICP/blob/master/ICP_4/Documenatation/Capture.PNG)


The code for translate activity is

![](https://github.com/Tejaswi789/C5551_Studen-id3_ICP/blob/master/ICP_4/Documenatation/Capture%20(1).PNG)


### 3.Inserting logout button in translate activity

![](https://github.com/Tejaswi789/C5551_Studen-id3_ICP/blob/master/ICP_4/Documenatation/logout.PNG)

## 1.Differentiate Liner/Framed/Relative and Constrained layout:

LinearLayout: means you can align views one by one (vertically/ horizontally).

RelativeLayout :means based on relation of views from its parents and other views.

ConstraintLayout :is similar to a RelativeLayout in that it uses relations to position and size widgets, but has additional flexibility and is easier to use in the Layout Editor.

FrameLayout: to load child one above another, like cards inside a frame, we can place one above another or anywhere inside the frame

## 2.Differentiate - implicit and explicit intent

### Implicit activity call
Implicit Intents have not specified a component
Example:
Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.example.com"));
startActivity(intent);
### Explicit activity call

We can make a call that indicates exactly which activity class to use:
Example:
Intent intent = new Intent(this, ActivityABC.class);
startActivity(intent);


### 3.Do android apps have main():

In core Java programs we need a main() method, because while executing the byte code the JVM will search for the main() method in the class and start executing there.

In the case of Android, the Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and which is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of a main() method.


