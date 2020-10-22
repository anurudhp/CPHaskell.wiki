Let's look at basic IO, and solve some simple problems.

Basic Setup
-----------
I'll be using the [setup from Brent Yorgey's tutorial](https://byorgey.wordpress.com/2019/04/24/competitive-programming-in-haskell-basic-setup/).

```haskell
main :: IO ()
main = interact $ ...
```

Program 1: greet a user
-----------------------
Read a name, and say hello!
```haskell
greetUser :: String -> String
greetUser name = "Hello, " + name + "!"
```

Now our main:
```
main = interact $ greetUser
```

Is there some issue? Well, turns out name also contains the newline. Let's get rid of it by using `lines`.
```haskell
main = interact $ greetUser . head . lines -- take the first line
```

Function application is right to left, which might make it hard to read sometimes. Let's use the `>>>` operator, which is the flipped version of `.`
```haskell
import Control.Arrow -- has (>>>)

main = interact $ lines >>> head >>> greetUser -- much easier to read!
```

### Simplifying `greetUser`
We can rewrite the function `greetUser` in steps:
```haskell
greetUser'   name =  (++ "!")  (("Hello, " ++)  name)
greetUser''  name = ((++ "!") . ("Hello, " ++)) name    -- use function composition
greetUser'''      =  (++ "!") . ("Hello, " ++)          -- Eta reduce: remove argument
```
We apply one argument to the binary operator `++`, giving us a function `String -> String`. So much more elegant!  
Note: All three definitions above are equivalent and can be substituted for each other freely 