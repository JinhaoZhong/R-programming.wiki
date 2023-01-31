# Array
array(data, dim(row, col, dim), dimnames)dimname通常可以不写  
eg：x= array(rnorm(10), dim=c(2,2,10))  
创造一个 2*2 array, 一共创10个


# apply
all these apply is like a loop, use the function to each row/col

###  lapply(list apply): loop over a list and evaluate a function on each element  
也就是给出一个list的数据， lapply(x,function), 然后function应用到list的每组数据里再返回结果

### sapply: same as lapply, but simplify the result  
和lapply一样，但是返回的结果只是一个vector或者一个list包含所有结果

### apply: apply a function over the margins of an array  
apply(x, margin, function) margin 1表示行, 2表示列,也就是每一行/列都应用function

### tapply: apply a function over subsets of a vector  
tapply(x, index, function,...)， use with gl  
x= vector, index is factor or list factor(like a group)  
eg:  
x = c(1:12) #num1~12  
y = gl(3,4) #gl function, gl(level, num), 3 levels, each level has 4 num  
tapply(x,y,sum) # use data = x, divide in 3 levels, each level has 4 num, sum each level

### mapply: multivariate version of lapply  
mapply(function, arg1,arg2)  
eg： mapply(rep, 1:3, 1:4)  
then have: 1, 2 2 , 3 3 3, 4 4 4 4  

### split  
类似分组
eg:  
x2 =c(1:12)  
split(x2,c(3,'tmp')) #split(name1, name2,...)  
output:  
$`3`  
[1]  1  3  5  7  9 11  
$`tmp`  
[1]  2  4  6  8 10 12  

side eg  
rowsums = apply(x,1,sum)  
colsum = apply(x,2,sum)  
rowmean = apply(x,1,mean)  
colmean = apply(x,2,mean)


# generat random numbers

d for density  
r for random num  
p for cumulative distribution  
q for quantile function  

exp 指数分布  
f:f distibution  
gamma:gamma distibution  
geom:geom distibution  
hyper: hyper distibution  
logis: logistic distibution  
multinom: mutinormal distibution  
nbinom: negative binormal distibution  
pois: poisson distibution  
t: t distibution  
chisq: chi square