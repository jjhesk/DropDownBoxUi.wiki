Welcome to the DropDownBoxUi wiki!
===================
Facebutton support

Started from [v0.04](https://github.com/jjhesk/DropDownBoxUi/releases/tag/v0.04). Added portion support and buttonface support.

First just do the setups
```java
  private float[] por2 = {
            0.6f, 0.4f
    };
    private float sum = 1f;
    private String[] labels = {"cate", "size", "qty"};

```

and then the implementations highlighted in comments.
```java

 LinearLayout g = (LinearLayout) findViewById(R.id.lvt);
        for (int i = 0; i < 3; i++) {
            final Droptouch d = new Droptouch(this);
   

            d
             .setButtonFace(R.drawable.hb_back)  //custom face button drawable
             .setPortionAuto(por3[i])   //making normal portion from 1.0f full
             .setLabel(labels[i]);

            g.addView(d);
        }
        g.setWeightSum(sum);
        g.requestLayout();
```
Since [v0.03](https://github.com/jjhesk/DropDownBoxUi/releases/tag/v0.03)
To set the hard code label from string
```java
               d.setLabel(YOUR CUSTOM STRING);
```
To hardcode or calculate the exact pixel from using the screen width.
```java
               d
                .initPortionCalculation(this)
                .setPortion(YOUR CUSTOM PORTION, 10);
```