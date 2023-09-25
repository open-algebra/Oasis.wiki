Consider the following quadratic equation: $$2x^2+x-1$$
We can represent this equation as a binary tree:
```mermaid
graph TB
    subgraph sg.Subtract ["#nbsp;"]
      direction TB
      Subtract --> Add
    subgraph sg.Add ["#nbsp;"]
      Add --> Multiply & Variable1[x]
      Multiply --> Real1[2] & Exponent
      Exponent --> Variable2[x] & Real2[2]
    end
    subgraph sg.1 ["#nbsp;"]
      1
    end
    end

```
Note that we strictly follow PEMDAS as the same equation can be represented with multiple different trees. As such, we try to follow PEMDAS as strictly as possible to make the tree-matching patterns as simple as possible. Operations done first in PEMDAS are deeper in the tree. 