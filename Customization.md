The following properties are here to customize the appearance of the graph (colors, alphas, etc.).    
* [Top part of the graph](#colortop)
* [Line of the graph](#colorline)
* [Bottom part of the graph](#colorbottom)
* [Points](#colorpoint)
* [Axis labels](#colorxaxislabel)
* [Touch Input Line](#colortouchinputline)
* [Popup label](#colorbackgroundpopuplabel)

<p align="center"><img src="http://s14.postimg.org/6klq7tafl/Properties_Custom.png"/></p>

***
### colorTop
The color of the top part of the graph (between the line and the top of the graph view).
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorTop;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorTop = [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1];
```
***
### alphaTop
The alpha of the top part of the graph (between the line and the top of the graph view).
##### Declaration
```Objective-C
@property (nonatomic) CGFloat alphaTop;
```
##### Usage & Default Value
```Objective-C
self.myGraph.alphaTop = 1.0;
```
***
### colorLine
The color of the line of the graph.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorLine;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorLine = [UIColor colorWithRed:255.0/255.0 green:255.0/255.0 blue:255.0/255.0 alpha:1];
```
***
### alphaLine
The alpha of the line of the graph.
##### Declaration
```Objective-C
@property (nonatomic) CGFloat alphaLine;
```
##### Usage & Default Value
```Objective-C
self.myGraph.alphaLine = 1.0;
```
***
### widthLine
The width of the line of the graph.
##### Declaration
```Objective-C
@property (nonatomic) CGFloat widthLine;
```
##### Usage & Default Value
```Objective-C
self.myGraph.widthLine = 1.0;
```
***
### colorBottom
The color of the bottom part of the graph (between the line and the X-axis).
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorBottom;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorBottom = [UIColor colorWithRed:0 green:122.0/255.0 blue:255/255 alpha:1];
```
***
### alphaBottom
The alpha of the bottom part of the graph (between the line and the X-axis).
##### Declaration
```Objective-C
@property (nonatomic) CGFloat alphaBottom;
```
##### Usage & Default Value
```Objective-C
self.myGraph.alphaBottom = 1.0;
```
***
### colorPoint
The color of the circles that represent each point.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorPoint;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorPoint = [UIColor whiteColor];
```
***
### sizePoint
The size of the circles that represent each point.
##### Declaration
```Objective-C
@property (nonatomic) CGFloat sizePoint;
```
##### Usage & Default Value
```Objective-C
self.myGraph.sizePoint = 10.0;
```
***
### colorXaxisLabel
The color of the label's text displayed on the X-Axis.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorXaxisLabel;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorXaxisLabel = [UIColor blackColor];
```
***
### colorYaxisLabel
The color of the label's text displayed on the Y-Axis.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorYaxisLabel;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorYaxisLabel = [UIColor blackColor];
```
***
### colorBackgroundXaxis
The color of the X-Axis' background.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorBackgroundXaxis;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorBackgroundXaxis = nil;
```
***
### colorBackgroundYaxis
The color of the Y-Axis' background.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorBackgroundYaxis;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorBackgroundYaxis = nil;
```
***
### alphaBackgroundXaxis
The alpha of the X-Axis' background.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *alphaBackgroundXaxis;
```
##### Usage & Default Value
```Objective-C
self.myGraph.alphaBackgroundXaxis = 1.0;
```
***
### alphaBackgroundYaxis
The alpha of the Y-Axis' background.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *alphaBackgroundYaxis;
```
##### Usage & Default Value
```Objective-C
self.myGraph.alphaBackgroundYaxis = 1.0;
```
***
### colorTouchInputLine
The color of the line that appears when the user touches the graph.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorTouchInputLine;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorTouchInputLine = [UIColor grayColor];
```
***
### alphaTouchInputLine
The alpha of the line that appears when the user touches the graph.
#####Declaration
```Objective-C
@property (nonatomic) CGFloat alphaTouchInputLine;
```
##### Usage & Default Value
```Objective-C
self.myGraph.alphaTouchInputLine = 0.2;
```
***
### widthTouchInputLine
The width of the line that appears when the user touches the graph.
##### Declaration
```Objective-C
@property (nonatomic) CGFloat widthTouchInputLine;
```
##### Usage & Default Value
```Objective-C
self.myGraph.widthTouchInputLine = 1.0;
```
***
### colorBackgroundPopUplabel
The color of the pop up label's background displayed when the user touches the graph.
##### Declaration
```Objective-C
@property (strong, nonatomic) UIColor *colorBackgroundPopUplabel;
```
##### Usage & Default Value
```Objective-C
self.myGraph.colorBackgroundPopUplabel = [UIColor whiteColor];
```
***