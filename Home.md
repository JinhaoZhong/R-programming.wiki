lapply: loop over a list and evaluate a function on each element

x = list(a=1:5, b =rnorm(10))
lapply(x,mean)
$a
[1] 3

$b
[1] -0.4215802

sapply: same as lapply, but simplify the result

apply: apply a function over the margins of an array

tapply: apply a function over subsets of a vector

mapply: multivariate version of lapply
