# GSOC 2016- Abhishek Verma: Series Expansion
## About Me
My name is Abhishek Verma and I am a second year Computer Science student at National Institute of    Technology,JAIPUR.

**Email** : iamvermaabhishek@gmail.com

**Github** : wrat

**Time-zone**: UTC + 5:30

## Programming And Mathematical Background 
 Presently I am pursuing computer science course and I have worked on various language (C and Java and python) with project in python related to Image processing(OpenCv). I have used Numpy in my project.My area of interest belongs to Artificial Intelligence(Machine Learning,NLP,Voice Recognition system).

Math has been a strong point for me. I have taken relevant courses in Math like Linear and Abstract algebra and I am quite familiar with the concepts.Presently I am taking Discrete Mathematics Course.

## Contribution to sympy
Resently I have started contributing in sympy.pull requests are related to limits and Integration.

* Merged:
 * [#10792](https://github.com/sympy/sympy/pull/10792) integrals: Improved heurisch.py to get Unevaluated Integral Object of non-polynomial.

* Unmerged:
  * [#10801](https://github.com/sympy/sympy/pull/10825) limit working now with binomial 

## Issue Reported

*  [#10680](https://github.com/sympy/sympy/issues/10680) Integral is not working non-polynomial( x**log(x**log(x**log(x))) ).

*Comment - Use code blocks for writing code*

*  [#10868](https://github.com/sympy/sympy/issues/10868) sympy is unable to solve limit for function log( x ) + asech( x ) at both point x = 0 and x = oo .

### Project:

The Project is divided into subject based on Improvement(Method Implementation) and Extension.In Gsoc 2014 and Gsoc 2015 lot of work has been already done by Avichal Dayal and Sartaj singh on FormalPowerSeries and Asymtotic Expansion.SymPy now has support for Formal   Power Series (series.formal).The algorithm[1] is more or less complete.According to me sympy need a good User-Interface for it's Series Representation and expansion for user.As like given in UD - Function expansions and series - user interface .

Some method has been implemented in FormalPowerSeries But not all.There lots of thing for extension and Improvement in module.The module should be made faster.There are also a lot of XFAIL tests that can be made to pass.I have devided it in form of Sub project.

Here ,Sub-Project.

* **Improvement**
  * Work on issue
    * XFAIL TEST for Formal Series
    * Improve limit Algorithm *(Comment - How do you plan to do this?)*
    * Implement some method in present Formal Series
      * Inversion
      * composition
      * Convolution
      * Series Expansion With Assumptions of variable

*Comment - Examples of how the above things will work would be nice*

* **Extension of Formal Power series**
    * Implement Formal Power series for Special Function/Orthogonal Polynomial *(Comment - Some Details please)*
    * Implementing Multi-Variate Formal Power series *(Comment - How do you plan on doing this?)*

* **Unifying series and expansion** *(Comment - Something need to be added here?)*
# **Timeline:**
   
    * Week 1: Made Pass All @XFAIL TEST - CASES In Formal Series
    * Week 2: Implement Method Related to limit and method for fast limit computation(limit With oscillating function 
                Implement Tractable function(gruntz unable to solve) ) *(Comment - Specifications?)*
    * Week 3: Implement Extra method in Formal Series(Inverse , composition,convolution,series with assumption,etc)
    * Week 4: Add test-cases for FormalSeries for new operation
    * Week 5: Implement FormalSeries Special Funtion and Add Test - cases *(Comment - Specifications?)*
    * Week 6: Implement Multivariate Series for Normal function. *(Comment - Specifications?)*
    * Week 7-8 : Implement Multivariate Series for inverse Function *(Comment - Specifications?)*
    * Week 9: Add Test Case For Multivariate -Series. *(Comment - This is generally done along with the code)*
    * Week 10: Unifying all type of series(Import Whole Implementation of Formal Series to new series module 
                 un_series() ) *(Comment - Elaborate)*
    * Week 11: Work on Internal Representation of Series(Differentiate all types series) *(Comment - Elaborate)*
    * Week 12: Add test cases for new series module (un_series)
    * Week 13: Documentation, docstrings and stylistic changes where necessary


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

*Comment - You could work on https://github.com/sympy/sympy/issues/9885*

# Improvement

## Working On issue Related To series and limits -
 
### Formal #XFAIL test case:

* FormalPowerSeries:

       * Methods:
         1. simpleDE()

          ```
          Converts a function to a simple differential equation
          ```

        2. DE-to-RE()

          ```
           Converts a differential equation to recurrence equation
          ```

        3. solveRE()
 
         ```
          Solves recurrence equation to find a formula
         ```
        4. as_summation()

         ```
         Writes the infinite series in summation form
         ```
Most of test cases fails in these methods.I observe while fixing XFAIL Test case most of time while Computing of DE(Differential Equation is going to fail) .
Here Example from XFAIL test case

   ```
>>>f=x**n*sin(x**2)    
>>>fps(f, x).truncate(8)
>>>x**2*x**n - x**6*x**n/6 + O(x**(n + 8), x)
   ```

But it gives NotImplemented Error.
Point in Regarding to solve the Issue:
     * Differential Equation from solve_de() method:
 
        ```
         DE : x**2*Derivative(g(x), x, x) + (-2*n*x - x)*Derivative(g(x), x) + (n**2 + 2*n + 4*x**4)*g(x)
         RE : (_k**2 - 2*_k*n + 6*_k + n**2 - 6*n + 8)*g(_k + 4) + 4*g(_k)
         sol = _solve_hyper_RE(f, x, RE, g, k)
         sol=None(which not be like this)
       ```

       So XFAIL Can be solve by Efficient Implementation of above method and If something to implement I am going to 
       implement it. *Comment - How?*
 
## **Improvement in limit algorithm:**
Present Limit computation is based on gruntz algorithm and use series to get leading_term.Main step of this algorithm is to make set of Mrvterm(Most Rapid Varying term).gruntz working for exp-log function.rewriting as tractable function enable most function to compute its limit. 
Also gruntz can solve only fix Number of class function.Most of function are not working Yet.Present algorithm can be extend further to work for more function.

* limit of fraction with oscillating term in the numerator:

```
>>> limit((n+cos(n))/n,n,oo)
>>>     x + cos(x)
lim ──────────
x─→∞    x     

```

present algorithm is unable to solve it . As far as I understand the algorithm, it is not able to handle oscillating 
stuff due to the properties of these function fields.we know the behaviour of cos at infinity. If we could find a way 
to express the fact that cos(x) is bounded oscillatory as x->oo, gruntz could probably be adapted to compute limits like this. There is some work done on this topic[5].This is based on so called transseries . I am going through book ,It will take some time to understand it.

### Implement some method in present Formal Series

* Convolution

* Composition

   There exists a closed formula for composition of two power series and also to find the coefficients. This link   
    mentions them clearly: http://en.wikipedia.org/wiki/Fa%C3%A0_di_Bruno%27s_formula

* Inversion

  ```
   >>> ps1 = Summation(a(n)*x**n, (n, 0, oo))
   >>> ps1.invert()
       Summation(b(n)*x**n, (n, 0, oo))
       where b(n) = -Summation(a(i)*b(n-i), (i, 0, oo))/a(0)
  ``` 

*Comment - It looks as if you have repeated things. It would be nice if you could club all the information regarding to a certain topic at same place.*

*Comment - You should talk about how you are going to do this, with respect to series.*

* Series Expansion With Assumptions of variable
   Lets take example:
   
   ```
    >>>fps(acos(x),x,1).truncate(2)

              _______   √2⋅ⅈ⋅√x⋅(x - 1)    ⎛       2       ⎞
       √2⋅ⅈ⋅╲╱ x - 1  - ─────────────── + O⎝(x - 1) ; x → 1⎠
                        12                            

     >>> p = Piecewise((acos(x), x>1))
     >>> fps(p,x,1)
       {acos(x)  for x > 1
     >>> 

     ```
   while mathmatica able to solve it:
    Example from mathmatica:
    ```
    >>> Series(p,{x,1,1})
            _____    ⎛                    ⎞
     2⋅ⅈ⋅╲╱ x - 1 + O⎝(x - 1)**3/2 ; x → 1⎠

      
    ```   

 so method can be implemented to resolve the assumption in series.

# Extension:

## Special functions series implementation:
Also I was thinking of having formalSeries made separately for special functions similar to what 
eval_aseries and eval_nseries do. Although this algorithm can find series for error functions, exponential        
integral functions etc, as well, it will be better to implement for them separately.
here list of these special function-

The algorithm has been extended to handle many special functions, in particular orthogonal poly-nomials.list of 
function for which we compute FormalSeries-

1. Fibonacci polynomials Fibonacci(n,x)
2. the Bessel functions BesselJ(n,x), BesselY(n,x), BesselI(n,x), and BesselK(n,x)
3. Hankel functions Hankel1(n,x), and Hankel2(n,x)
4. the Kummer functions KummerM(a,b,x), and KummerU(a,b,x)

other function also there.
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
1. the only precondition which must be met by a function to be covered by the algorithm is that its derivative is defined in terms of functions which also may be handled by our algorithm. 
2. The general derivative of an orthogonal polynomial of degree n can be defined in terms of the orthogonal 
        polynomials of degree n,and n − 1.
3. We can teach our procedure to use this recurrence equation by assigning the table FPSRecursion.The second 
         index specifies the number of arguments of the function family.
4. Derivative Rule -

           ```
            Fn (x).diff(x,1) = (n − 1) * x * Fn (x) + 2 * n * Fn−1 (x) / (x**2+4)
           ```
Step By step Solution for Fibbonacci:
      
      1. solve_DE(Fibbonaci(n,x) , x)
         ```
          (x**2+4) * F(x).diff(x,2) + (n-1) *(n+1) *F(x) + 3*x * F(x).diff(x,1)        
         ```
      2. SolveRE():
       ```
        x = 0: Fn (0) = F n−2 (0)
      
        x=0 as initial point 
       ```
   
      3. Compute_fps(Fibonacci(n,x), x): 
        ```
     Series: (sin(1 / 2*pi*n)**2 * (n-1)*(n-2) * Summation((-1)**k (- 1/2 n + 1/2 + k)! (1/2 n + 1/2 + k)! * x**2k,{ 
                    k, 0 , oo})) / ((n -2*k-1)*(n + 2 k + 1) * (2 k)!) 
                   
        + n*cos(1/2 n Pi)**2 * Summation( (-1)**k (-1/2*n + k)! * (1/2 n + k)! x**(2 k + 1) / (2 k + 1)!,k, 0 , oo}) 
                                                         /  (- 1/2 n)! * (1/2 n)! 

     ```

*Comment - You should write a little about, how you will handle this in the actual code.*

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
We need some method which can combine two(number of variable) individual series first calculate it wrt to one variable then wrt another variable . But this approach only good for till there are two variable . what if more than two variable are there.
step by solution of above example
```
>>> s = fps(sin(x+y),x,0)
>>> s1 = fps(s1,y)
>>> s1
( (y - y**3/6 + O[y]**4) + (1- y**2/2 +O[y]**4)*x + ( -y/2 + y**3/12 + O[y]**4) * x**2 +(-1/6 + y**2 /12 +O[y]**4)+  
      O[x]**4)

```
So it is time to implement it. and it is easy to implement it. [5] as explained about multi-series of Inverse Function. presently I am reading this book, and try to understand algorithm to computing these types of series.

# Unifying the Series and Expansion

After Improvement and Implementation , Same FormalPowerseries Algorithm[1] Can use as unifying the series and 
expansion, new class can be construct to work with all types of series and it's operation.
What exactly idea is FormalPowerSeries ---> series(FormalPowerSeries, TaylorSeries,LaurentSeries, Expansion(truncated series with order term O() )).
#### Basic class structure: <--un_series-->

For Example:
sample Run-
```

>>> s=sin(x).un_series(x,0,Kind="formal")
>>> s
  x + x**3/6 + x**5/120 + ...
  or it can interpreted as 
>>> summation(a(n)*x**n, (n, 0, oo))
>>> s.coefficients(n=5)
[1, 0, 1/6, 0, 1/120]
``` 
Sometime more convenient to obtain asymptotic expansion for some expression or function:

```
>>> s=sin(x).un_series(x,0,kind="formal")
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
>>> s.as_expansion(x,0) + s1.as_expansion(x,0)
1 + x - x**2/2 - x**3/6 + x**4/24 + x**5/120 + O(x**6)
>>> s1.as_expansion(x,6)**2 
1 - x**2 + x**4/3 + O(x**6)
```
Big-O signals to user what precision is and to do not forget terms of orders. Also it help for operations: eats high order terms which is not needed for user:

```
>>> cos(x).as_expansion(x)**2 + 1 + x + x**6 + 777*x**7 + x**8
2 + x - x**2 + x**4/3 + O(x**6)
```

Note:

All Operation that part of FormalPowerSeries can also be performed for un_series( ) .Difference only that while performing operation, un_series( ) should have track about property of function(what is type of series it represent).

## Internal and screen representations
User in above examples can do not suspect of internal representation of series. But really .un_series() method yield the expression of special type.

One difference is internal representation: that PowerSeries track coefficients near ( x^k ) terms, but TaylorSeries 
track coefficients near ( \frac{x^k}{n!} ) ones.
```
>>> s = sin(x).un_series(x,0)
>>> type(s)
<class 'sympy.un_series.FormalPowerSeries'>

>>>a=a.as_expansion(x,0)
>>> type(a)
sin(x).un_series(x,0)
<class 'sympy.un_series.SeriesExpansion'>
```

```

>>> s=sin(x).un_series(x,0,Kind="formal")
>>> s.coefficients(n=5)
[1, 0, 1/6, 0, 1/120]
>>> s=sin(x).un_series(x,0,Kind="taylor")
>>> s
x + x**3/6 + x**5/120 + ...(same as it for formal)
>>> s.coefficients(n=5)
[1, 0, 1, 0, 1]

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

Laurent
```

>>> s = (sin(x)/x**4).series(x)
>>> s
x**(-3) - 1/(6*x) + x/120 - x**3/5040 + x**5/362880 + ...
>>> type(s)
<class 'sympy.series.FormalLaurentSeries'>

>>> s.principalPart()
x**(-3) - 1/(6*x)

>>> (sin(x)/x**4).series(x, kind="taylor")
SeriesError:

````
ClassicalLaurent (infinite only negative powers)

```
>>> s = (exp(1/x)).un_series(x, oo)
>>> s
1 + 1/x +  1/(2*x**2) + 1/(6*x**3) + 1/(24*x**4) + 1/(120*x**5) + ...(if power of x is ClassicalLaurent , we can detect while handling it)
>>> type(s)
<class 'sympy.un_series.ClassicalLaurentSeries'>
>>> s.x0 | s.point
oo
>>> s.principalPart().is_finite
False
>>> s.positivePart().is_finite
True

```

ClassicalLaurent infinite negative end positive powers: >>> s = (exp(x) + exp(1/x)).series(x) ... 1/(6x3) + 1/(2x2) +
 
1/x + 1 + x + x2/2 + x**3/6 + ...

```
Multiplication is not allowed in this case.

>>> s*s
SeriesError:  " Multiplication is not allowed "

In this case may be an annulus must be token into consideration. An *annulus* it is the area between two concentric circles
```
We can distinguish different type of series internally so that user would not worry about , what is result ,and what kind of series any function is going to represent.

## Notes:
I have no other plans in summer and I would dedicate 40 hours a week to complete my work according to my timeline.

Most of the references have pseudo-code given in their paper and I would refer them for my help. I plan to be an active SymPy contributor after GSoC period and continue work on the series module in particular.

## References:
[1] On computing limits in a symbolic manipulation world – Dominik Gruntz

[2] "Formal Power Series" by Dominik Gruntz and Wolfram Koepf

[3] Power Series in Computer Algebra - Wolfram Koepf

[4] "A New Algorithm Computing for Asymptotic Series" by Dominik Gruntz
 
[5] ""On the computation of limsups" by Joris van der Hoeven."

[6] [http://mathworld.wolfram.com/](http://mathworld.wolfram.com/)

[7] [Wikipedia - Formal Power Series](https://en.wikipedia.org/wiki/Formal_power_series)

Relevant group discussions
* [https://groups.google.com/forum/#!topic/sympy/o214NoJ7tJY/discussion](https://groups.google.com/forum/#!topic/sympy/o214NoJ7tJY/discussion)
* [https://groups.google.com/forum/#!topic/sympy/SlWVsSpoN5k/discussion](https://groups.google.com/forum/#!topic/sympy/SlWVsSpoN5k/discussion)