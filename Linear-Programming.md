## Introduction
Hello! Today I'm gonna teach you how to linear program. First, let me tell you the super simplified version of linear programming so when we get to the hard stuff it doesn't blow your mind. What a linear program does is it starts a timer, and while the timer is going you can make the code run in the order you put it in.

## Example
```java
timer.start;
AMove();
BMove();
```
While the timer is running, the code will go in the order it's in from left to right (or top to bottom) so it will run AMove, then BMove. 

So, lets start getting into the nitty gritty. Im going to go over Autonomous first, then Tele-Op. So, in Autonomous what you do is first you make a ????????, then under the file you ???????? then we make the timer. lets call it t1. heres an example of how we make it ????????? dont worry, ill explain what the listener is in a minute. now, the first number states what value the timer starts at. Then, while the timer is running, the listener runs and keeps track of the timer. lets first make the listener. so, the listener is basically a class within your class which contains the code you want to run it. how it generally works is the code runs until the timer gets to a certain point, in which you then tell it to do something else until the timer gets to a certain point, and so on. 
## Example
```java
private Timer t1;
t1 = new Timer(0, new Listener());
 private class Listener implements ActionListener
   {
      public void actionPerformed(ActionEvent e)
      {
AMove();
if(t1>100){
BMove();
}
if(t1>85){
CMove();
}
```
now, in the code up above, CMove would keep running until