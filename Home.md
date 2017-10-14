# Introduction

Binah is a tool for statically verifying information flow policies across Yesod and a SQL database using Liquid Haskell's decidable refinement types. It accomplishes this by augmenting the syntax allowed in Yesod's models file to specify both refinements and policies.

## Example

Consider the following models file:
```
Blob
  xVal Int
  yVal Int
```

Let's add some invariants to our database model! Suppose we want the `xVal` to be positive and `yVal` to be at least as large as the `xVal`. We can express that using familiar Liquid Haskell syntax:
```
Blob
  xVal {v:Int | v >= 0}
  yVal {v:Int | v >= blobYVal}
```

Using the refined database library, we can guarantee that any data we select will satisfy these invariants, and it will only allow us to update our database with values that satisfy these invariants. To accomplish this, Binah will generate two files from your refined-models file:
  1. A Yesod-Compliant models file
  2. A list of Liquid Haskell assumptions to use during verification.