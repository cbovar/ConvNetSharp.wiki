Neural networks created by **ConvNetSharp** use objects called **_Volume_** as input and output.

***

### Volume
A **_Volume_** is a 4-dimensions matrix (It is often called tensor in other libraries).  
A **_Volume_** is defined by a type (float/double) and a **_Shape_**.  

### Shape
The **_Shape_** specifies the size of each Volume's dimensions.  
**_Shape_** have this format: [Width, Height, Class, Batch Size]  

![](https://user-images.githubusercontent.com/5098385/28248428-3716f330-6a77-11e7-820e-caf995326741.png)
![](https://user-images.githubusercontent.com/5098385/28248467-9eef5268-6a77-11e7-8c50-91153054031d.png)

e.g.  
A **_Volume_** used to store 10 640 x 480 color images would be: [640, 480, 3, 10]. The third dimension is 3 to store each RGB channels.  
A **_Volume_** used to store the classification (among 20 categories) of 1048 items would be: [1, 1, 20, 1048]  

### How to create a Volume