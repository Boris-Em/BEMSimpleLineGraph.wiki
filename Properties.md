All of the public properties available on <b>BEMSimpleLineGraph</b> are documented on this page as well as their declaration, usage and default value.

##Customization
The following properties are here to customize the appearance of the graph (colors, alphas, etc.).  


***
###colorBottom
The color of the bottom part of the graph (between the line and the X-axis).
#####Declaration
    @property (strong, nonatomic) UIColor *colorBottom;
#####Usage
    self.myGraph.colorBottom = [UIColor blueColor];
#####Default Value
    _colorBottom = [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1];
***
###colorTop
The color of the top part of the graph (between the line and the top of the view).
#####Declaration
    @property (strong, nonatomic) UIColor *colorTop;
#####Usage
    self.myGraph.colorTop= [UIColor blueColor];
#####Default Value
    _colorTop = [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1];
***
