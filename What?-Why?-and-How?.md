# Expressions As Trees
Consider the following expression: $$2x^2+x-1$$
We can represent this expression as a binary tree:

![quadratic_example](https://raw.githubusercontent.com/open-algebra/Oasis/master/docs/graphs/quadratic_example.svg)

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

# The Evolution of Oasis
Ok, great but what does this look like behind the scenes? First, let us consider a simpler case: $$2x+3x$$. Which in code, might look like the following:

```cpp
Oasis::Add {
  Oasis::Multiply {
    Oasis::Real { 2 },
    Oasis::Variable { "x" },
  },
  Oasis::Multiply {
    Oasis::Real { 3 },
    Oasis::Variable { "x" }
  }
}
```
Now, a good starting point for storing this in a tree data structure might be:
```cpp
enum class ExpressionType {
  Add,
  Multiply,
  Variable,
  Real
};

struct Expression {
  virtual auto Simplify() -> std::unique_ptr<Expression> = 0;
  virtual ~Expression() = default;
  ExpressionType type;
};

struct BinaryExpression : public Expression
{
  std::unique_ptr<Expression> left, right;
}

struct Add final : public BinaryExpression { 
  auto Simplify() -> std::unique_ptr<Expression> override;
};

struct Multiply final : public BinaryExpression { 
  auto Simplify() -> std::unique_ptr<Expression> override;
};

struct Variable final : public Expression { 
  auto Simplify() -> std::unique_ptr<Expression> override;
  std::string name;
};

struct Real final : public Expression { 
  auto Simplify() -> std::unique_ptr<Expression> override;
  float value;
};
```
Now let's look at a possible implementation of `Add::Simplify`. Keep in mind it should trivially follow that to simplify a larger expression tree, we call simply on a given expression's children first and then operate on those results. For the sake of brevity, We will assume the addition of two first order polynomial terms is the only case possible.
```cpp
auto Add::Simplify() -> std::unique_ptr<Expression> {
  if (left->type == ExpressionType::Multiply && right->type == ExpressionType::Multiply) {
    auto leftMultiply = dynamic_cast<Multiply>(*leftMultiply);
    auto rightMultiply = dynamic_cast<Multiply>(*rightMultiply);

    if (leftMultiply.left->type == ExpressionType::Real && leftMultiply.right->type == ExpressionType::Variable)
     && rightMultiply.left->type == ExpressionType::Real && rightMultiply.right->type == ExpressionType::Variable) {
      auto leftCoefficient = dynamic_cast<Real>(*left.left);
      auto leftVariable = dynamic_cast<Variable>(*left.right);
      auto rightCoefficient = dynamic_cast<Real>(*right.left);
      auto rightVariable = dynamic_cast<Real>(*right.right);

      if (leftVariable.name == rightVariable.name) {
        auto result = /* construct result */;
        return result;
      }
    }
  }
  return std::make_unique<Add>(*this);
}
```
Phew! That was a mouthful for just for one case, much less hundreds. Wouldn't it be nice if we could just `Real coefficient = multiply.left` instead of checking and dynamic casting everywhere? We could achieve this by templating `BinaryExpression`
```cpp
template<typename LeftT, typename RightT>
struct BinaryExpression : public Expression
{
  std::unique_ptr<LeftT> left;
  std::unique_ptr<RightT> right;
}

template<typename LeftT, typename RightT = LeftT>
struct Add final : public BinaryExpression<LeftT, RightT> { 
  auto Simplify() -> std::unique_ptr<Expression> override;
};

template<typename LeftT, typename RightT = LeftT>
struct Multiply final : public BinaryExpression<LeftT, RightT> { 
  auto Simplify() -> std::unique_ptr<Expression> override;
};
```
Note we have to keep `std::unique_ptr` around because `LeftT` or `RightT` could still be, and often is, `Expression`. But now, if we had a variable of type `Add<Multiply<Real, Variable>>`, `Add::Simply` could simply be:
```cpp
auto Add<Multiply<Real,Variable>>::Simplify() -> std::unique_ptr<Expression> {
  Real leftCoefficient = *left->left;
  Variable leftVariable = *left->right;
  Real rightCoefficient = *right->left;
  Variable rightVariable = *right->right;

  if (leftVariable.name == rightVariable.name) {
    auto result = /* construct result */;
    return result;
  }

  return std::make_unique<Add>(*this);
}
```
However, if we have `Add<Expression>`, then we still need to check and convert `std::unique_ptr<Expression>` to `Multiply<Real, Variable`. Thankfully, `Oasis::RecursiveCast<T>()` does this for us. Again, keep in mind we would in practice call `left.Simplify()` and `right.Simplify()` first which returns `std::unique_ptr<Expression>` hence the following.
```cpp
auto Add<Expression>::Simplify() -> std::unique_ptr<Expression> {
  auto leftTerm = RecursiveCast<Multiply<Real, Variable>>(*left);
  auto rightTerm = RecursiveCast<Multiply<Real, Variable>>(*right);
  
  Real leftCoefficient  = leftTerm.left;
  Variable leftVariable = leftTerm.right;

  Real rightCoefficient  = rightTerm.left;
  Variable rightVariable = rightTerm.right;

  if (leftVariable.name == rightVariable.name) {
    auto result = /* construct result */;
    return result;
  }

  return std::make_unique<Add>(*this);
}
```
We're making progress now. However, while we cannot avoid the sheer number of cases we must handle, we can introduce one final helper, `MatchCast` to declaratively list cases rather than having a long chain of if-statements.
```cpp
static constexpr auto match_cast = MatchCast<Expression>()
                                           .Case(
                                               [](const Exponent<Expression, Real>& zeroCase) -> bool {
                                                   const Real& power = zeroCase.GetLeastSigOp();
                                                   return power.GetValue() == 0.0;
                                               },
                                               [](const Exponent<Expression, Real>&, const void*) -> std::expected<gsl::not_null<std::unique_ptr<Expression>>, std::string_view> {
                                                   return gsl::make_not_null(std::make_unique<Real>(1.0));
                                               })
                                           .Case(
                                               [](const Exponent<Real, Expression>& zeroCase) -> bool {
                                                   const Real& base = zeroCase.GetMostSigOp();
                                                   return base.GetValue() == 0.0;
                                               },
                                               [](const Exponent<Real, Expression>&, const void*) -> std::expected<gsl::not_null<std::unique_ptr<Expression>>, std::string_view> {
                                                   return gsl::make_not_null(std::make_unique<Real>(0.0));
                                               });

auto matchResult = match_cast.Execute(simplifiedExponent, nullptr).value();
```
Here, each call to `Case` takes a lambda which performs the check for the case - and a transformer lambda, which given the check passed, produces the resulting simplification. Under the hood, `MatchCast` orchestrates calling `RecursiveCast` and moving on to the next case for you. Multiple `Case`s are simply chained. Now the only thing left to do is to add more cases than just first order polynomial terms - perhaps support for subtraction, division, maybe even somehow derivatives, and down the rabbit hole of computer algebra you go! Welcome to OASIS.