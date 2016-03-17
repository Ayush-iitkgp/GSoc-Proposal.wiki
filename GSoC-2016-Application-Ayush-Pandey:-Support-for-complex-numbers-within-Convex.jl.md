
# GSoC 2016 Application Ayush Pandey: Support for complex Semidefinite Programming within Convex.jl

# About Me

## Username and Contact Information

**Name**            :   Ayush Pandey

**University**      :   [Indian Institute of Technology (IIT), Kharagpur](http://iitkgp.ac.in)

**email**           :   ayushpandey.iitkg@gmail.com

**IRC Handle**      :   KrishnaKanhaiya at freenode.net

**github username** :   [Ayush-iitkgp](https://github.com/Ayush-iitkgp)


## Personal Background

Hello, I am Ayush Pandey, a 4th year undergraduate student pursuing an Integrated Master of Science(MS) degree in Mathematics and Computing Sciences with micro-specialization in Optimization Theory and Applications
at IIT Kharagpur, India.  I'm proficient in C, C++, Java and Python. I would rate my proficiency level as moderate in Julia.

## Previous Experience

My first encounter with the field of optimization and operation research was during my 3rd year in the college when I took a course in Operation Research. As a part of the course, we were asked to code the Linear Programming methods ([source code](https://github.com/Ayush-iitkgp/Linear-Programming)). I enjoyed the course a lot and since then have been reading optimzation. I was also chosen to be a part of the IIT Kharagpur's contingent in [4th InterIIT TechMeet](http://interiittech.com/) where IIT Kharagpur won gold medal in Portfolio Optimization Event in which we were required to present the solution of the Cardinality Contrained Efficient Frontier which we solved using 3 heuristic methods namely Genetic Algorithm, Tabu Search and Simulated Annealing ([source code](https://github.com/Ayush-iitkgp/InterIIT-TechMeet)).

## Relevant Courses 
* Operation Research (Theory and Lab)
* Non-Linear Programming (ongoing)
* Convex Optimization (ongoing)
* Linear Algebra, Probability& Statitics, Group Theory

## Contribution to Open-Source Projects
* (**Merged**) `Added solution Unconstrained Markowitz Efficient Frontier example.`[#128](https://github.com/JuliaOpt/Convex.jl/pull/128)


* (**Open**) `Added sdp examples.`[#129](https://github.com/JuliaOpt/Convex.jl/pull/129)


* (**merged**) `Corrected Pass to solver: stuff matrices objective function.`[#9](https://github.com/JuliaCon/presentations/pull/9)

## Experience with Julia
I have been using Julia for last one and half month. In terms of functionality, I like Julia because of its **multiple dispatch** feature as it lets me override operator with a lot of ease than other programming languages.

But the most anstonishing feature of Julia is that its empowering. In other high-level languages, the users can not be developers becuase developing new packages in those language require the users to know the intricacies of low-level language whereas in Julia, users can develop packages for their needs in Julia itself without compromising with the speed.  

# The Project

## The Problem and Motivations
The aim of the project is to add the support for solving complex semidefinite programs (SDP) in Convex.jl (a Julia package for Disciplined Convex Programming).

Many problems in applied sciences are posed as optimization problems over the complex field such as Phase retrieval from sparse signals, designing an FIR filter given a desired frequency response etc.

The present approach is to manually convert the complex-domain problems to real-domain problems ([example](http://nbviewer.jupyter.org/github/cvxgrp/cvxpy/blob/master/examples/notebooks/WWW/fir_chebychev_design.ipynb)) and pass to solvers. This process can be time consuming and non-intuitive sometimes. The correct approach to such problem is to make our existing packages deal with complex-domain problems. Thus, during this summer I aim to implement the above functionality in Convex.jl.









# The Plan
I propose to implement required functionality in Convex.jl so that it could accept and solve the complex-domain problems(mainly SDP) without having the users to explicitly convert the complex SDPs to real SDPs.

## Mathematical Formulation

### Definitions

** Hermitian Matrix -** A matrix $X \in \mathbf{C}^{n \times n}$ is hermitian if $X = X^*$ where $X^*$ is the conjugate transpose of the $X$.


**Complex Positive Semidefinite Matrix - ** A matrix $X \in \mathbf{C}^{n \times n}$ is positive semidefinite, we write as 
$X \succeq 0$ if for all column vectors $\alpha \in \mathbf{C}^n$, we have 

$\alpha^T X \alpha \geq$ 0

** Notation -** The innner product of two complex matrixces (let X,Y) is represented as < X,Y >.

**Note -** The inner product of two hermitian matrices < A,B > = Tr(B$^*$A) = Tr(AB) and is always real.

## Complex Semidifinite Program
In a complex semidefinite programming, we maximize or minimize for an objective matrix $C$ which is Hermitian matrix subject to linear constraints on $X$ and the constraint that $X$ is cpmplex postive semidefinite.

The canonical form of the Complex Semidefinite Programming is:

>>> ** minimize**     

>>>> < $C,X$ >

>>> **subject to **

>>>> $X$ is Hermitian matrix

>>>> $X$ $\succeq 0$

>>>> < $A_i,X$ >  &nbsp; $\leq b_i$,     &nbsp; &nbsp; &nbsp; &nbsp;i = 1,2,.... m



where $A_1, A_2,....,A_m \in \mathbf{C}^{n \times n}$ and $C \in \mathbf{C}^{n \times n}$ are known Hemitian matrices, $b_1,....b_m \in \mathbf{R}$ are known numbers and $X \in \mathbf {C}^{n \times n}$ is the variable Hermitian matrix.

# Execution

The problem of complex optimization can be tackled using the bijective transformation $\tau $ from the ${C}^{n \times n}$ space to the ${R}^{2n \times 2n}$ space.

There is an reduction from complex semi-definite programs to semidefinite programs involving real matrices as 
a complex matrix $ X \in {C}^{n \times n}$ defines a real matrix 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$\tau(X) = \left[\begin{array}{ccc}{Real}(X)&{-Imaginary}(X)\\{Imaginary}(X)&{Real}(X)\end{array}\right]$

where ${Real}(X) \in {R}^{n \times n}$ and ${Imaginary}(X) \in{R}^{n \times n}$ are the real and the imaginary parts of $X$.


**Note -** For two hermitian matrices $A,B$

< $\tau(B), \tau(B) > = Tr( \left[\begin{array}{ccc}{Real}(B)&{-Imaginary}(B)\\{Imaginary}(B)&{Real}(B)\end{array}\right]$$\left[\begin{array}{ccc}{Real}(A)&{-Imaginary}(A)\\{Imaginary}(A)&{Real}(A)\end{array}\right]) = 2 < A,B$ >


After the tranformation $\tau$, the properties of being Hermitian and complex positive semi-definite translate into symmetric and real positive semidefinite. 

**Thus we have the corresponding SDP:**

>>> **minimize**

>>>> < $\tau(C),Y$ >

>>> **subject to **

>>>> $Y$ is symmetric matrix of order $2n$

>>>> $Y \succeq 0$

>>>> $< \tau(A_i), Y >$ &nbsp; $\leq b_i$ &nbsp; &nbsp; &nbsp; &nbsp;i = 1,2,.... m

>>>> $< \left[\begin{array}{ccc}E_{ij}&0\\0&-E{ij}\end{array}\right],Y >= 0$; &nbsp; &nbsp; &nbsp; &nbsp;i,j = 1,2,.... n, &nbsp; &nbsp; i < j


>>>> $< \left[\begin{array}{ccc}0&E_{ij}\\E_{ij}&\end{array}\right],Y >= 0$; &nbsp; &nbsp; &nbsp; &nbsp;i,j = 1,2,.... n, &nbsp; &nbsp; i < j

where $e_{i}$ is the unit column vector with ith element as 1 and $E_{ij} = e_{i}e_{j}^T + e_{j}e_{i}^T$ (that is matrix E has a 1 in position ($i,j$) and ($j,$i) and zeroes elsewhere)   


**Note- ** $\tau(Y) = X$, thus if $Y$ is feasible solution for the real SDP, then $\tau^{-1}(Y)= X$ is the feasible solution for the complex SDP and the **value objective function of complex SDP is half that of real SDP**.

**Hence solving the complex SDP is equivalent to solving the corresponsing real SDP and transforming the value to complex domain**.

I propose a 6 step procedure to implement complex SDPs within Convex.jl
1. Support complex variable and complex SDP in Convex.jl 
2. Provide the users of the package with the option to express complex SDP in user-friendly language
3. Implement the infrastructure to convert the complex SDP to real SDP internally
4. Solve the real SDP using already existing backend solvers using MathProgBase interface
5. Convert the solution of the real SDP into corresponding complex SDP
6. Output the complex domain solution to the user


## 1. Support complex variable and complex SDP in Convex.jl 
On the lines of the existing variable system in Convex.jl, I would implement 3 new variables for supporting complex scalar, vector and positive semidefinite complex matrix. This would require me to append new variable type to variable.jl which would be a subtype of AstractExpr.


```julia
# Add a new complex variable

z = ComplexVariable()

ComplexVariable of
:head: complex
:size: (1, 1)
:sign: NotDefined
:vexity: Convex.AffineVexity()

c = ComplexVariable(n)        # n is the number of elements in complex vector
C = ComplexSemidefinite(n)    # n is the order the complex positive semi-definite matrix
```

## 2. Provide the users of the package with the option to express complex SDP in user-friendly language

Since the objective function in complex SDP involves **inner product** operation, I would implement an innerproduct operator whose arguments would be two Hermitian matrices. I would also need to expand the present API for expressing real SDPs to complex SDPs such that methods it becomes easy for users to express SDPs in Convex.jl






```julia
C = [1 -im;im 1] # Initialized a Hermitian matrix
n = 2
Z = ComplexSemiDefinite(n)    #Created a complex positive semidefinite matrix 
objective = inner_product(Z,C)

A = [2 -im;im 1]
b = 5
c1 = inner_product(Z,A) <= b
c2 = (Z in :ComplexSDP)

p = minimize(objective,c1,c2)
```

## 3. Implement the infrastructure to convert the complex SDP to real SDP internally

## 4. Solve the real SDP using already existing backend solvers using MathProgBase interface

## 5. Convert the solution of the real SDP into corresponding complex SDP

## 6. Output the complex domain solution to the user

# Timeline

# References
1. Approximation algorithms for MAX-3 CUT and other problems via complex semidefinite programming.
2. Invariant Semidefinite Programs