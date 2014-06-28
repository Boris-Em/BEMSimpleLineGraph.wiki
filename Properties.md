All of the public properties available on <b>BEMSimpleLineGraph</b> are documented on this page as well as their declaration and usage. The properties default values are indicated in the usage example.

##Customization
The following properties are here to customize the appearance of the graph (colors, alphas, etc.).  
<p align="center"><img src="http://s14.postimg.org/6klq7tafl/Properties_Custom.png"/></p>
***
###colorBottom
The color of the bottom part of the graph (between the line and the X-axis).
#####Declaration
    @property (strong, nonatomic) UIColor *colorBottom;
#####Usage & Default Value
    self.myGraph.colorBottom = [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1];
***
###colorTop
The color of the top part of the graph (between the line and the top of the graph view).
#####Declaration
    @property (strong, nonatomic) UIColor *colorTop;
#####Usage & Default Value
    self.myGraph.colorTop= [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1];
***
