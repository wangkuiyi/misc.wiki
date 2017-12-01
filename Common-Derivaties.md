This [PDF file](http://tutorial.math.lamar.edu/pdf/Common_Derivatives_Integrals.pdf) lists some common derivatives, but without their derivations.  Here I am trying to derive those derivatives as an exercise.  (I examined Khan's Academy, but it doesn't tell all about these derivations.  So I believe this document would be valuable to some high school students.)

### The Power Function

Let us begin by verifying the derivative of the power function:

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{d}{dx}&space;x^a&space;=&space;nx^{n-1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{d}{dx}&space;x^n&space;=&space;nx^{n-1}" title="\frac{d}{dx} x^n = ax^{n-1}" /></a>

According to the definition of the derivative

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{d}{dx}&space;x^a&space;=&space;\lim_{h\to&space;0}&space;\frac{(x&plus;h)^n&space;-&space;x^n}{h}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{d}{dx}&space;x^n&space;=&space;\lim_{h\to&space;0}&space;\frac{(x&plus;h)^n&space;-&space;x^n}{h}" title="\frac{d}{dx} x^n = \lim_{h\to 0} \frac{(x+h)^n - x^n}{h}" /></a>

According to the [Binomial theorem](https://en.wikipedia.org/wiki/Binomial_theorem), we have

<a href="https://www.codecogs.com/eqnedit.php?latex=(x&plus;h)^a&space;=&space;\sum_{k=0}^a&space;C_a^k&space;x^{a-k}&space;h^k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(x&plus;h)^a&space;=&space;\sum_{k=0}^a&space;C_a^k&space;x^{a-k}&space;h^k" title="(x+h)^a = \sum_{k=0}^a C_a^k x^{a-k} h^k" /></a>
