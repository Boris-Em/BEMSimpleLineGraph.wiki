All of the public properties available on <b>BEMSimpleLineGraph</b> are documented on this page as well as their declaration and usage. The properties default value is indicated in the usage example.

##Customization
The following properties are here to customize the appearance of the graph (colors, alphas, etc.).  


***
###colorBottom
The color of the bottom part of the graph (between the line and the X-axis).
#####Declaration
    @property (strong, nonatomic) UIColor *colorBottom;
#####Usage
    self.myGraph.colorBottom = [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1]; // Default Value
***
###colorTop
The color of the top part of the graph (between the line and the top of the graph view).
#####Declaration
    @property (strong, nonatomic) UIColor *colorTop;
#####Usage
    self.myGraph.colorTop= [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1]; // Default Value
***
