All of the public properties available on <b>BEMSimpleLineGraph</b> are documented on this page as well as their declaration and usage. The properties default values are indicated in the usage example.
* [**Customization**](#customization)
  * [Top part of the graph](#colortop)
  * [Line of the graph](#colorline)
  * [Bottom part of the graph](#colorbottom)
  * [Points](#colorpoint)
  * [Axis labels](#colorxaxislabel)

##Customization
The following properties are here to customize the appearance of the graph (colors, alphas, etc.).  
<p align="center"><img src="http://s14.postimg.org/6klq7tafl/Properties_Custom.png"/></p>
***
###colorTop
The color of the top part of the graph (between the line and the top of the graph view).
#####Declaration
    @property (strong, nonatomic) UIColor *colorTop;
#####Usage & Default Value
    self.myGraph.colorTop = [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1];
***
###alphaTop
The alpha of the top part of the graph (between the line and the top of the graph view).
#####Declaration
    @property (nonatomic) CGFloat alphaTop;
#####Usage & Default Value
    self.myGraph.alphaTop = 1.0;
***
###colorLine
The color of the line of the graph.
#####Declaration
    @property (strong, nonatomic) UIColor *colorLine;
#####Usage & Default Value
    self.myGraph.colorLine = [UIColor colorWithRed:255.0/255.0 green:255.0/255.0 blue:255.0/255.0 alpha:1];
***
###alphaLine
The alpha of the line of the graph.
#####Declaration
    @property (nonatomic) CGFloat alphaLine;
#####Usage & Default Value
    self.myGraph.alphaLine = 1.0;
***
###widthLine
The width of the line of the graph.
#####Declaration
    @property (nonatomic) CGFloat widthLine;
#####Usage & Default Value
    self.myGraph.widthLine = 1.0;
***
###colorBottom
The color of the bottom part of the graph (between the line and the X-axis).
#####Declaration
    @property (strong, nonatomic) UIColor *colorBottom;
#####Usage & Default Value
    self.myGraph.colorBottom = [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1];
***
###alphaBottom
The alpha of the bottom part of the graph (between the line and the X-axis).
#####Declaration
    @property (nonatomic) CGFloat alphaBottom;
#####Usage & Default Value
    self.myGraph.alphaBottom = 1.0;
***
###colorPoint
The color of the circles that represent each point.
#####Declaration
    @property (strong, nonatomic) UIColor *colorPoint;
#####Usage & Default Value
    self.myGraph.colorPoint = [UIColor whiteColor];
***
###sizePoint
The size of the circles that represent each point.
#####Declaration
    @property (nonatomic) CGFloat sizePoint;
#####Usage & Default Value
    self.myGraph.sizePoint = 10.0;
***
###colorXaxisLabel
The color of the label's text displayed on the X-Axis.
#####Declaration
    @property (strong, nonatomic) UIColor *colorXaxisLabel;
#####Usage & Default Value
    self.myGraph.colorXaxisLabel = [UIColor blackColor];
***
###colorYaxisLabel
The color of the label's text displayed on the Y-Axis.
#####Declaration
    @property (strong, nonatomic) UIColor *colorYaxisLabel;
#####Usage & Default Value
    self.myGraph.colorYaxisLabel = [UIColor blackColor];
***