## repetitive coding
- at the [frame3](https://github.com/techies03/DREAMLIGHT-CINEMAS/blob/master/src/Frame3.java) I waste a lot of time writing repetitive code.

The solution is just create a method to assign seat and method for countSeat (I think it can reduce the total line by 300).

## repetitive method that's same but different frame
- I used ``getCurrentDateTime()`` / ``getCurrentDate()`` in multiple frame by copy-paste the whole method.

The solution is just call the frame and call the method:
```java
//Make sure the frame that you want to call is <current frame (I really hope you understand that 😅)
//let's say we are currently in frame3

//call the method
frame2 f2 = new frame2(blah2...);
//call the method
f2.getCurrentDateTime();
```
## writing a lot of code without a method especially inside ``action Performed``.
The solution is create a method to do the calculation. (I actually did this but only in frame4).

- method [example](https://github.com/techies03/DREAMLIGHT-CINEMAS/blob/a22b7a35d89fbf54de1a32806481c2bd5a0eac9b/src/Frame4.java#L502) (the parameter is the most important thing)
- how to call the method [example](https://github.com/techies03/DREAMLIGHT-CINEMAS/blob/a22b7a35d89fbf54de1a32806481c2bd5a0eac9b/src/Frame4.java#L404)

## if it says the variable is not declared, then you need to declare first inside class frame:

```java
//class frame
public class Frame4 extends JFrame {

    //blah2
    JPanel panelPay = new JPanel();

    //frame method
    public Frame4(blah2...){

      //hundred of lines
      //lets say inside the action Performed
        panelPay.setVisible(true);
      //end of the action performed

        panelPay = new JPanel();
        panelPay.setBackground(prussianBlue);
        panelPay.setBounds(10, 211, 204, 80);
        panelPay.setVisible(false);
        panelCheckOut.add(panelPay);
        panelPay.setLayout(null);
    }
}
```

## write too much colorPalette:
- I write it at every single frame
- same as font
- same as imageIcon

The solution is create a method for it (void).
I'm not sure if it works since I've never tried it. But, the logic is there!

## pass data from one frame to another
- actually I don't think there's better way to pass the data except how I did. But, if you somehow know how to do the easier way than let me know! 