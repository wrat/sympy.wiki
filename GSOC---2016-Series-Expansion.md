# GSOC 2016- Series Expansion
## About Me
My name is Abhishek Verma and I am a second year Computer Science student at National Institute of    Technology,JAIPUR.
 Email : iamvermaabhishek@gmail.com
 Github : wrat
 Time-zone : UTC + 5:30

## Programming And Mathematical Background 
 Presently I am pursuing computer science course and I have worked on various language (C and Java and python) with project in python related to Image processing(OpenCv). I have used Numpy in my project.My area of interest belongs to Artificial Intelligence(Machine Learning,NLP,Voice Recognition system).

Math has been a strong point for me. I have taken relevant courses in Math like Linear and Abstract algebra and I am quite familiar with the concepts.Presently I am taking Discrete Mathematics Course.

## Contribution to sympy
  Resently I have started contributing in sympy.most of my pull request related to limits and Integration.
 Merged:
 .
Unmerged:
.

## Issue Reported
.
.
### Project:
 Project is devide into subject based on Improvement and Method Implementation.In Gsoc 2014 and Gsoc 2015 lot of work has been done by Avichal Dayal and Shivam Vats on FormalPowerSeries and Asymtotic Expansion.SymPy now has support for Formal   Power Series (series.formal).The algorithm[1] is more or less complete.According to me sympy need a good User-Interface for it's Series and expansion to user.As given in UD - Function expansions and series - user interface 
Some method has been implemented in FormalPowerSeries But not all.There lots of thing for extension and Improvement in module.The module should be made faster.There are also a lot of XFAIL tests that can be made to pass.I have devided it in form of Sub project.
Here ,Sub-Project

 .Improvement
   . Work on issue
     . XFAIL TEST for Formal Series
     . Increase set of function solved by limit
     . Implement some method in present Formal Series
      . Inversion
      . composition
      . Convolution
      . Coefficient of Series
  . Extension of Formal Power series
    . Implement Formal Power series for Special Function/Orthogonal Polynomial
    . Implementing Multi-Variate Formal Power series

  . Unifying series and expansion

## Present Formal Series
```
>>> ps=fps(sin(x),x)
>>> ps
     3     5        
    x     x     ⎛ 6⎞
x - ── + ─── + O⎝x ⎠
    6    120        
>>> 
```
Gives series of function with order term.

Main thing it can be represented like infinite series as mathmatica and maple compute for its series output.
```
>>> ps.infinite
       ∞                                                             
    ________                                                         
    ╲                                                                
     ╲       ⎧                k   1                                  
      ╲      ⎪                ─ - ─                                  
       ╲     ⎪                2   2  k                               
        ╲    ⎪            -1/4     ⋅x                                
         ╲   ⎪────────────────────────────────────  for Mod(k, 2) = 1
          ╲  ⎨               ⎛     k   1⎞ ⎛k   1⎞                    
x +       ╱  ⎪RisingFactorial⎜3/2, ─ - ─⎟⋅⎜─ - ─⎟!                   
         ╱   ⎪               ⎝     2   2⎠ ⎝2   2⎠                    
        ╱    ⎪                                                       
       ╱     ⎪                 0                        otherwise    
      ╱      ⎩                                                       
     ╱                                                               
    ╱                                                                
    ‾‾‾‾‾‾‾‾                                                         
     k = 2                                                           
>>> 
``` 
Representation of infinite series.We can also play with infinite series.
Some other operation like 
1.convert to polynomial
```
>>> ps.polynomial()
  5    3    
 x    x     
─── - ── + x
120   6     
>>> 
```
2.Truncate the series
```
>>> ps.truncate(10)
     3     5     7       9           
    x     x     x       x       ⎛ 10⎞
x - ── + ─── - ──── + ────── + O⎝x  ⎠
    6    120   5040   362880         
>>> 
```
3.Function
```
>>> ps.function
sin(x)
>>> 
```
4.We can differentiate and integrate
```
>>> ps.integrate()
      2    4        
     x    x     ⎛ 6⎞
-1 + ── - ── + O⎝x ⎠
     2    24        
>>> 

```
# Improvement
## Working On issue Related To series and limits - 
### Formal #XFAIL test case:
     FormalPowerSeries:
       Methods:
        1.simpleDE()

      ```
      Converts a function to a simple differential equation
      ```

      2.DE-to-RE()
       ```
         Converts a differential equation to recurrence equation
       ```

      3.solveRE()
 
         ```
          Solves recurrence equation to find a formula
         ```
   
      4.as_summation()
       ```
       Writes the infinite series in summation form
       ```

    Most of test cases fails in these methods.I observe while fixing XFAIL Test case most of time there Computation of DE(Differential Equation is going to fail) .
  Here Example from XFAIL test case
   ```
    >>>f=x**n*sin(x**2)    
    >>>fps(f, x).truncate(8)
    >>>x**2*x**n - x**6*x**n/6 + O(x**(n + 8), x)
   ```
    But it gives NotImplemented Error.
Point in Regarding to solve the Issue:
     .Differential Equation from solve_de() method: 
       ```
        DE : x**2*Derivative(g(x), x, x) + (-2*n*x - x)*Derivative(g(x), x) + (n**2 + 2*n + 4*x**4)*g(x)
        RE : (_k**2 - 2*_k*n + 6*_k + n**2 - 6*n + 8)*g(_k + 4) + 4*g(_k)
        sol = _solve_hyper_RE(f, x, RE, g, k)
        sol=None(which not be like this)
      ```
      So XFAIL Can be solve by Efficient Implementation of above method and If something to implement I am going to 
      implement it.
 
    .Increase the set of function solved by it:
     Present Limit computation is based on gruntz algorithm and use series to get leading_term.Main step of this algorithm is to make set of Mrvterm(Most Rapid Varying term).gruntz working for exp-log function.rewriting as        
tractable function enable most function to compute its limit. 
 Also gruntz can solve only fix Number of class function.Most of function are not working Yet.Present algorithm can be extend further to work for more function.    



### Implement some method in present Formal Series

.Convolution

.Composition

   There exists a closed formula for composition of two power series and also to find the coefficients. This link   
    mentions them clearly: http://en.wikipedia.org/wiki/Fa%C3%A0_di_Bruno%27s_formula

.Inversion

  ```
   >>> ps1 = Summation(a(n)*x**n, (n, 0, oo))
   >>> ps1.invert()
       Summation(b(n)*x**n, (n, 0, oo))
       where b(n) = -Summation(a(i)*b(n-i), (i, 0, oo))/a(0)
  ``` 
.
# Extension:

## Special functions series implementation:
   Also I was thinking of having formalSeries made separately for special functions similar to what 
  eval_aseries and eval_nseries do. Although this algorithm can find series for error functions, exponential        
  integral functions etc, as well, it will be better to implement for them separately.
  here list of these special function-
    The algorithm has been extended to handle many special functions, in particular orthogonal poly-nomials.list of 
    function for which we 
     compute FormalSeries-
      1.Fibonacci polynomials Fibonacci(n,x)
      2.the Bessel functions BesselJ(n,x), BesselY(n,x), BesselI(n,x), and BesselK(n,x)
      3.Hankel functions Hankel1(n,x), and Hankel2(n,x)
      4.the Kummer functions KummerM(a,b,x), and KummerU(a,b,x)
        other function also there ,Presently I am studying about this function from[2].
    
    .Compute Series -
   
      Example From Reference[1]:

      ```
       we consider the Fibonacci polynomials
          RE : Fn (x) = x F n−1 (x) + F n−2 (x)
          F0 (x) = 0
          F1 (x) = 1.
      ``` 
      As above given four step for implementing the Formal Series ,same Approach can be also implemented for these  
      type function.
      
       But here several things that  We should keep in our mind that:
 
       1.the only precondition which must be met by a function to be covered by the algorithm is that its   
       derivative is defined in terms of functions which also may be handled by our algorithm. 
       2.The general derivative of an orthogonal polynomial of degree n can be defined in terms of the orthogonal 
        polynomials of degree n,and n − 1.
       3.We can teach our procedure to use this recurrence equation by assigning the table FPSRecursion.The second 
         index specifies the number of arguments of the function family.
      4.Derivative Rule -
           ```
            Fn (x).diff(x,1) = (n − 1) * x * Fn (x) + 2 * n * Fn−1 (x) / (x**2+4)
           ```
      Step By step Solution for Fibbonacci:
      
      1.solve_DE(Fibbonaci(n,x) , x)
         ```
          (x**2+4) * F(x).diff(x,2) + (n-1) *(n+1) *F(x) + 3*x * F(x).diff(x,1)        
         ```
      2.SolveRE():
       ```
        x = 0: Fn (0) = F n−2 (0)
      
        x=0 as initial point 
       ```
   
      3.Compute_fps(Fibonacci(n,x), x): 
        ```
         Series: { sin(1/2 n Pi)**2 *(n - 1) *(n + 1) *( ( (-1)**k /fac(- 1/2 n + 1/2 + k) *(1/2 n + 1/2 + k)! 
                *x**2k)/ (n - 2 k - 1)* (n + 2 k + 1)* /fac(2 k) )+ , (k,0,oo)}
     ```

# Implementation of Multivariate Series:
   Single Variable FormalPowerSeries can be easily computed from present algorithm but ,it is not Not Implemented for  Multivariate function.But it can be extended for multivariable.Here What Mathmatica Does with these type series
```
Series[f,{x,x0,nx},{y,y0,ny},…]
successively finds series expansions with respect to x, then y, etc.  
```
Example from mathmatica-
```
Power series in two variables:
 Series[sin[x+y],{x,0,3},{y,0,3}]
 >>>( (y - y**3/6 + O[y]**4) + (1- y**2/2 +O[y]**4)*x +(-y/2 +y**3/12 +O[y]**4) * x**2 +(-1/6 + y**2 /12 +O[y]**4)+  
      O[x]**4)  
```
So power series with multivariable can be computed.and Present algorithm is in state of Extension.
We need some method which can combine two(number of variable) individual series like [term] of one series * [coefficient] of other series . But this approach only good for till there are two variable . what if more than two variable are there.
Example from mathmatica:
```
```


# Unifying the Series and Expansion

After Improvement and Implementation , Same FormalPowerseries Algorithm[1] Can use as unifying the series and 
expansion, new class can be construct to work with all types of series and it's operation.
What exactly idea is FormalPowerSeries ---> series(FormalPowerSeries, TaylorSeries,LaurentSeries, Expansion(truncated series with order term O() )).
#### Basic class structure: <--un_series-->
For Example:
```
>>> s=sin(x).un_series(x,0)
>>> s
  x + x**3/6 + x**5/120 + ...
  or it can interpreted as 
>>> summation(a(n)*x**n, (n, 0, oo))
``` 
Sometime more convenient to obtain asymptotic expansion for some expression or function:

```
>>> s=sin(x).un_series(x,0)
>>> s.as_expansion(x,6)
x + x**3/6 + x**5/120 + O(x**6)
```
## Operation
Result from series , is infinite series and expansion is till Order term,But it is unreasonably to operate for series only with a few first terms " x + x**3/6 + x**5/120 " as ordinary polynomial while it is a infinite series.
More sense to operate with expansion with Big-O notation:

```
>>> s.as_expansion(x,6)
x + x**3/6 + x**5/120 + O(x**6)
>>>s1=cos(x).un_series(x,0)
>>> s.un_expansion(x,0) + s1.un_expansion(x,0)
1 + x - x**2/2 - x**3/6 + x**4/24 + x**5/120 + O(x**6)
>>> s1.as_expansion(x,6)**2 
1 - x**2 + x**4/3 + O(x**6)
```
Big-O signals to user what precision is and to do not forget terms of orders. Also it help for operations: eats high order terms which is not needed for user:

```
>>> cos(x).un_expansion(x)**2 + 1 + x + x**6 + 777*x**7 + x**8
2 + x - x**2 + x**4/3 + O(x**6)
```

Note:

All Operation that part of FormalPowerSeries can also be performed for un_series( ) .Difference only that while performing operation, un_series( ) should have track about property of function(what is type of series it represent).

## Internal and screen representations
User in above examples can do not suspect of internal representation of series. But really .series() method yield the expression of special type.

```
>>> s = sin(x).un_series(x)
>>> type(s)
<class 'sympy.un_series.FormalPowerSeries'>

>>>a=a.as_expansion(x)
>>> type(a)
sin(x).un_series(x)
<class 'sympy.un_series.SeriesExpansion'>
```

Operation with un_series same as implemented for formalpowerseries.Although I have to add some operation.
These classes track some info about:

```
>>> s.expression
sin(x)
>>> s.variable
x
>>> s.coefficients(n=3)
[0, 1, 0, 1/6]

>>> a.precision
6
```


Some properties:
```
>>> s.is_periodical()
False

>>> s.is_finite()
False

>>> s.to_taylor().coefficients(n=8)
[0, 1, 0, -1, 0, 1, 0, -1]

>>> s.to_taylor().is_periodical()
True

>>> s.to_taylor().period()
4

>>> s.to_taylor().sequence
Sequence(periodical=True, [0, 1, 0, -1])

```
Some analytic:
    .isAnalytical
    .hasLaurentSeries
    .hasTaylorSeries

