# 1. Introduction
Bspline is a polynomial expression function defined segmentally.It is applied to the interpolation of the function widely.Therefore I made the tool which interpolated a function as a library of Ruby.
The characteristic has the interpolation of the function by plot method,and the function object by operator [ ].
# 2. Make the Bspline object
## 2.1 Module BSPLINE
   require 'bspline'

Module BSPLINE is in this way defined.

BSPLINE has 3 classes, Bspline, Tspline and Gspline.
## 2.2 Class Bspline
Bobject = BSPLINE::Bspline.new(*plist*, *j*, [*clist*, [*dlist*]])
- *plist*   
   List of the data points.   
   [ [_x1_,_y1_],...,[_xi_,_yi_],...,[_xn_,_yn_] ]   
   Note)_x1_<,...,<_xi_<,...,<_xn_ must be ascending order.
- *j*   
   Degree of the polynomial.   
- *clist* (optional)   
   Boundary condition by the data points in the Bspline of the odd number degree( *j* = 2m-1 ).   
   [ [_xc1_,_yc1_],...,[_xcj-1_,_ycj-1_] ]
- *dlist* (optional)   
   Boundary condition by the Differential calculus.   
   [*d1*,...*dj-1*]
   
I make a Bspline for data points [-2,4],[-1,1],[0,0],[1,1],[2,4].The degree of the Bspline assumes it 2, as follows.
>Bobject = BSPLINE::Bspline.new([ [-2,4],[-1,1],[0,0],[1,1],[2,4] ], 2)
   
I assume a degree 3 here and add data points [-1.5,2.25],[1.5,2.25], as follows.
>Bobject = BSPLINE::Bspline.new([ [-2,4],[-1,1],[0,0],[1,1],[2,4] ], 3, [ [-1.5,2.25],[1.5,2.25] ])
   
This time, I make data to add a differential calculus.
>Bobject = BSPLINE::Bspline.new([ [-2,4],[-1,1],[0,0],[1,1],[2,4]], 3, [[-2,-4],[2,4] ], [1,1])

## 2.2 Class Tspline
Tobject = BSPLINE::Tspline.new(*plist*, *j*)
- *plist*   
List of the data points.   
[ [*x~1~*,*y~1~*],...,[*x~i~*,*y~i~*],...,[*x~n~*,*y~n~*] ]   
Note)*x~1~*<,...,<*x~i~*<,...,<*x~n~* must be ascending order.
- *j*   
   Degree of the polynomial.   
   
Tspline makes Bspline in a period. I do xn-x1 with a period, and y1 = yn is necessary.
For example, I make a Bspline, for data points [0,0],[0.8,0.95],[1.6,0.6],[2.4,-0.6],[3.2,-0.95],[4,0].
>Tobject = BSPLINE::Tspline.new([[0,0],[0.8,0.95],[1.6,0.6],[2.4,-0.6],[3.2,-0.95],[4,0]], 5)
   
## 2.3 Class Gspline
Gobject = BSPLINE::Gspline.new(*plist*, *j*, *g*)
- *plist*
   List of the data points.
   [[*x~1~*,*y~1~*],...,[*x~i~*,*y~i~*],...,[*x~n~*,*y~n~*]]
   Note)*x~1~*<,...,<*x~i~*<,...,<*x~n~* must be ascending order.
- *j*
   Degree of the polynomial.
- *g*
   Smoothing coefficient.
   
Gspline makes a smoothing Bspline.Smooth degrees increase so that a value of *g* is big.
# 3. Instance Method
## 3.1 operator [ ]
Operator [ ] calculates interpolation for each argument.
   Bobject[1.5] => 2.25
   Bobject[0, 1.5, 2] => [0.0, 2.25, 4.0]
## 3.2 value method
Method value calculates a differential calculus interpolation value.
   Bobject.value(1.5, 1) => 3.0	(First order differential)
   Bobject.value(1.5, 2) => 2.0 (Second order differential)
## 3.3 sekibun method
Method sekibun calculates a integration value.
   Bobject.sekibun(1.0) => 3.0
## 3.4 plot method
Bobject.plot(*xlist*, *d* [, *b*]) { |x,y| ... }
- *xlist*
   List of the data points.
   [*x~1~*,...,*x~i~*,...*x~n~*]
- *d*
   The number of divisions of the each section [*x~i~*,*x~i+1~*].
- *b* (optional)
   Differential order.
   
The return value is the total number of the data points. It is listed the data points in *xlist*.

**Example 1.**
```
require 'bspline'
include BSPLINE

puts "# Interpolation of the sec2(x) function"
Ad = [[-4.0, 1.34095e-3],[-3.6, 2.98189e-3],[-3.2, 6.62420e-3],[-2.8, 1.46827e-2],
	  [-2.4, 3.23838e-2],[-2.0, 7.06508e-2],[-1.6, 1.50527e-1],[-1.2, 3.05020e-1],
	  [-0.8, 5.59055e-1],[-0.4, 8.55639e-1],[ 0.4, 8.55639e-1],[ 0.8, 5.59055e-1],
	  [ 1.2, 3.05020e-1],[ 1.6, 1.50527e-1],[ 2.0, 7.06508e-2],[ 2.4, 3.23838e-2],
	  [ 2.8, 1.46827e-2],[ 3.2, 6.62420e-3],[ 3.6, 2.98189e-3],[ 4.0, 1.34095e-3]]
Jbn = ARGV[0].to_i
Dp = 10
Bp = Bspline.new(Ad, 5)
vv = []
Ad.each do |p|
	printf "% .2f, %f\r\n", p[0], p[1]
	vv.push p[0];
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Bp.plot(vv, Dp, Jbn) do |a,b|
	printf "% .2f, % f", a, b
	printf ", % f\n", Bp.sekibun(a)
end
puts s
```
**Example 2.**
```
require 'bspline'
include BSPLINE

puts "# Interpolation of the Bessel function"
Ad = [[0.0, 1.0    ],[0.8, 0.84629],[1.6, 0.45540],[2.0, 0.22389],
      [2.4, 0.00251],[3.2,-0.32019],[4.0,-0.39715]]
Ac = [[0.4, 0.96040],[1.2, 0.67113],[2.8,-0.18504],[3.6,-0.39177]]
Jbn = ARGV[0].to_i
Dp = 10
Bp = Bspline.new(Ad, 5, Ac)
vv = []
Ad.each do |p, q|
	printf "% .2f, % f\n", p, q
	vv.push p
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Bp.plot(vv, Dp, Jbn) do |a, b|
	printf "% .2f, % f\n", a, b
end
puts s
```
**Example 3.**
```
require 'bspline'
include BSPLINE

puts "# Interpolation of the sin(x) function"
xy = [[0.0],[1.0],[2.0],[3.0],[4.0],[5.0],[6.283185]]
xy.each do |a|
	a.push Math.sin(a[0])
end
C = [[0.0, 1.0],[0.0, 0.0],[6.283185, 1.0],[6.283185, 0.0]]
D = [1, 2, 1, 2]
Jbn = ARGV[0].to_i
Dp = 10
dp = Bspline.new(xy, 5, C, D);
vv = []
xy.each do |p|
	printf "% f, % f\n", p[0], p[1]
	vv.push p[0]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = dp.plot(vv, Dp, Jbn) do |a,b|
	printf "% f, % f\n", a, b
end
puts s
```
**Example 4.**
```
require 'bspline'
include BSPLINE

puts "# Interpolation of the Jacobi function"
xy = [[ 0.0,    0.0    ],[ 0.5474, 0.5    ],[ 1.2837, 0.86603],[ 2.7681, 1.0    ],
	  [ 4.2525, 0.86603],[ 4.9888, 0.5    ],[ 5.5362, 0.0    ],[ 6.0836,-0.5    ],
	  [ 6.8199,-0.86603],[ 8.3043,-1.0    ],[ 9.7887,-0.86603],[10.5250,-0.5    ],
	  [11.0724, 0.0    ]]
Jbn = ARGV[0].to_i
Dp = 10
Tp = Tspline.new(xy, 5)
vv = []
xy.each do |p|
	printf "%8.5f, % f\n", p[0], p[1]
	vv.push p[0]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = Tp.plot(vv, 10, Jbn) do |u, v|
	printf "%8.5f, % f\n", u, v
end
puts s
```
**Example 5.**
```
require 'bspline'
include BSPLINE
include Math

a = []; j = 3; g = 1.0; gsize = 43
x0 = -1.256640; xn = 7.539820; xd = (xn - x0)/(gsize-1); xi = x0
for i in 0...gsize
	x = xi
	y = sin(xi) + sin(10 * xi)
	w = 1.0
	a[i] = [x, y]
	xi += xd
end
gsp = Gspline.new(a, j, g)
gsp.each do |p|
	x = p[0]
	printf("% .15f % .15f % .15f\n", x, p[1], gsp[x])
end
```
**Author**
Shinji Hayashi (vsp2old) mailto:yatcho@hotmail.co.jp