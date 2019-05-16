I thought it would be useful to assemble a few notes on coding style and conventions.  The main thing here is to prioritise clarity and readability in your code over succinctness.  Some coders enjoy the challenge of writing code in as few characters as possible; please, please, do not do this here.    As far as possible, please try and code so that it will be comprehensible to someone who is relatively new to coding.  Here are a few specific points to note:

**Use Verbose, Self Explanatory Variable and Function Names**

The savings in typing time and storage space are utterly negligible compared to the potential for lost time in confusion.  Longer, descriptive names for variables and functions will make it easier for other people to understand your code.

**Only Write Numbers when Declaring Variables**

This is a classic coding tip.  Suppose we wanted to calculate annual quantities from daily quantities.  We could just write:
```python
x_annual = 365 * x_daily
```


**Do not Compress Your Code**

Instead of, for example:
```python
x_array = np.linspace(0,100,100)
```
it's much better to write:
```python
x_min = 0.0
x_max = 100.0
x_N = 100
x_array=np.linspace(x_min,x_max,x_N)
```
Why is this so much better? The main advantage is that in the second version, it's more self-evident what's going on.  A bonus of this approach is that we might need to use `x_min`, `x_max` and `x_N` elsewhere in the code, and it's useful to have them declared explicitly.

**Conventions**