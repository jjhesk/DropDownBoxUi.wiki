Welcome to the DropDownBoxUi wiki!
===================
Facebutton support

Added portion support and buttonface support.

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
                    .setPortionAuto(por3[i])
                    .setLabel(labels[i]);

            g.addView(d);
        }
        g.setWeightSum(sum);
        g.requestLayout();
```

To hardcode or calculate the exact pixel from using the screen width.
```java

                  d
                    .initPortionCalculation(this)
                    .setPortion(YOUR CUSTOM PORTION, 10)
                    .setLabel(YOUR CUSTOM STRING);

```