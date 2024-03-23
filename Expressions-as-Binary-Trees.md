Consider the following expression: $$2x^2+x-1$$
We can represent this expression as a binary tree:

![quadratic_example](https://raw.githubusercontent.com/matthew-mccall/Oasis/master/docs/graphs/quadratic_example.svg)

Note that we strictly follow PEMDAS as the same equation can be represented with multiple different trees. As such, we try to follow PEMDAS as strictly as possible to make the tree-matching patterns as simple as possible. Operations done first in PEMDAS are deeper in the tree. Oasis offers a convenient declarative syntax for building expression. The following represents the above expression:

```cpp
Oasis::Subtract {
  Oasis::Add {
    Oasis::Multiply {
      Oasis::Real { 2.0f },
      Oasis::Exponent {
        Oasis::Variable { "x" },
        Oasis::Real { 2.0f }
      }
    },
    Oasis::Variable { "x" }
  },
  Oasis::Real { 1.0f }
};
```