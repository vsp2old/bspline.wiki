# Examples for ver 3.0.2
## Example 2.1
```
require 'bspline'
include BSPLINE

puts "# Interpolation of the sec2(x) function"
ad = [
	[-4.0, 1.34095e-3],[-3.6, 2.98189e-3],[-3.2, 6.62420e-3],[-2.8, 1.46827e-2],
	[-2.4, 3.23838e-2],[-2.0, 7.06508e-2],[-1.6, 1.50527e-1],[-1.2, 3.05020e-1],
	[-0.8, 5.59055e-1],[-0.4, 8.55639e-1],[ 0.4, 8.55639e-1],[ 0.8, 5.59055e-1],
	[ 1.2, 3.05020e-1],[ 1.6, 1.50527e-1],[ 2.0, 7.06508e-2],[ 2.4, 3.23838e-2],
	[ 2.8, 1.46827e-2],[ 3.2, 6.62420e-3],[ 3.6, 2.98189e-3],[ 4.0, 1.34095e-3]]
Jbn = ARGV[0].to_i
Dp = 10
bp = ad.bspline order:5
vv = []
ad.each do |p|
	printf "% .2f, %f\r\n", p[0], p[1]
	vv.push p[0];
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = bp.plot(vv, Dp, Jbn) do |a,b|
	printf "% .2f, % f", a, b
	printf ", % f\n", bp.sekibun(a)
end

# Draw Graph
require "gnuplot"
 
Gnuplot.open do |gp|
	Gnuplot::Plot.new( gp ) do |plot|
		plot.title  'sec2(x)'
		plot.ylabel 'Y'
		plot.xlabel 'X'
 		x = vv.map {|v| v[0]}
		y = vv.map {|v| v[1]}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.linewidth = 2
			ds.notitle
		end
		y = x.map {|v| bp.sekibun(v)}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.title = "Integral"
		end
	end
end
```
## Example 2.2
```
require 'bspline'
include BSPLINE

def plotsub(bp, vp, dp, b = 0)
#
#	bp: Bspline Object
#	vp: list of data points
#	dp: number of the division
#   b : order of differential value （optional）
#
	n = vp.size
	xp = []
	for i in 0...n
		x = vp.shift
		xp.push x
	end
	s = (n - 1) * dp + 1
	for l in 1...n
		dt = (xp[l] - xp[l-1]) / dp
		n0 = (l == 1 ? 0 : 1)
		for nd in n0..dp
			np = nd + (l-1) * dp;
			tp = xp[l-1] + nd * dt;
			yp = (b == 0) ? bp[tp] : bp.value(tp, b);
			vp.push [tp, yp]
			yield tp, yp
		end
	end
	return s;
end

puts "# Interpolation of the Bessel function"
ad = [[0.0, 1.0    ],[0.8, 0.84629],[1.6, 0.45540],[2.0, 0.22389],[2.4, 0.00251],[3.2,-0.32019],[4.0,-0.39715]]
ac = [[0.4, 0.96040],[1.2, 0.67113],[2.8,-0.18504],[3.6,-0.39177]]
Jbn = ARGV[0].to_i
Dp = 10
bp = ad.bspline order:5, condition:ac
vv = []
ad.each do |p, q|
	printf "% .2f, % f\n", p, q
	vv.push p
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = plotsub(bp, vv, Dp, Jbn) do |a, b|
	printf "% .2f, % f\n", a, b
end

# Draw Graph
require "gnuplot"

Gnuplot.open do |gp|
	Gnuplot::Plot.new( gp ) do |plot|
		plot.title  'Bessel'
		plot.ylabel 'Y'
		plot.xlabel 'X'
		x = vv.map {|v| v[0]}
		y = vv.map {|v| v[1]}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.linewidth = 2
			ds.notitle
		end
		y = x.map {|v| bp.sekibun(v)}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.title = "Integral"
		end
	end
end
```
## Example 2.3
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
dp = xy.bspline order:5, condition:C, differential_order:D
vv = []
xy.each do |p|
	printf "%f, %f\n", p[0], p[1]
	vv.push p[0]
end
printf "# value of interpolation points, Dp = %d", Dp
if Jbn == 0
	print "\n"
else
	printf ", Jbn = %d\n", Jbn
end
s = dp.plot(vv, Dp, Jbn) do |a,b|
	printf "%f, %f\n", a, b
end

# Draw Graph
require "gnuplot"

Gnuplot.open do |gp|
	Gnuplot::Plot.new( gp ) do |plot|
		plot.title  'sin(x)'
		plot.ylabel 'Y'
		plot.xlabel 'X'
		x = vv.map {|v| v[0]}
		y = vv.map {|v| v[1]}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.linewidth = 2
			ds.notitle
		end
		y = x.map {|v| dp.sekibun(v) - 1}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.title = "Integral"
		end
	end
end
```
## Example 2.4
```
require 'bspline'
include BSPLINE

puts "# Interpolation of the Jacobi function"
xy = [
	[ 0.0,    0.0    ],[ 0.5474, 0.5    ],[ 1.2837, 0.86603],[ 2.7681, 1.0    ],
	[ 4.2525, 0.86603],[ 4.9888, 0.5    ],[ 5.5362, 0.0    ],[ 6.0836,-0.5    ],
	[ 6.8199,-0.86603],[ 8.3043,-1.0    ],[ 9.7887,-0.86603],[10.5250,-0.5    ],
	[11.0724, 0.0    ]]
Jbn = ARGV[0].to_i
Dp = 10
tp = xy.tspline order:5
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
s = tp.plot(vv, 10, Jbn) do |u, v|
	printf "%8.5f, % f\n", u, v
end

# Draw Graph
require "gnuplot"

Gnuplot.open do |gp|
	Gnuplot::Plot.new( gp ) do |plot|
		plot.title  'Jacobi'
		plot.ylabel 'Y'
		plot.xlabel 'X'
		x = vv.map {|v| v[0]}
		y = vv.map {|v| v[1]}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.linewidth = 2
			ds.notitle
		end
		y = x.map {|v| tp.value(v, 1)}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.title = "Differential"
		end
	end
end
```
## Example 2.5
```
require 'bspline'
include BSPLINE
include Math

a = []; j = 3; b = []; g = 0.1; gsize = 43
x0 = -1.256640; xn = 7.539820; xd = (xn - x0)/(gsize-1); xi = x0
for i in 0...gsize
	x = xi
	y = sin(xi) + sin(10 * xi)
	w = 1.0
	a[i] = [x, y]
	b[i] = x
	xi += xd
end
gsp = a.gspline order:j, smoothing_factor:g
vv = []
gsp.each do |p|
	x = p[0]
	printf("% .15f % .15f % .15f\n", x, p[1], gsp[x])
	vv.push p
end

# Draw Graph
require "gnuplot"

Gnuplot.open do |gp|
	Gnuplot::Plot.new( gp ) do |plot|
		plot.title  'Sample'
		plot.ylabel 'Y'
		plot.xlabel 'X'
		x = vv.map {|v| v[0]}
		y = vv.map {|v| v[1]}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.notitle
		end
		y = x.map {|v| gsp[v]}
		plot.data << Gnuplot::DataSet.new( [x, y] ) do |ds|
			ds.with = "lines"
			ds.linewidth = 2
			ds.title = "Smoothing"
		end
	end
end
```
