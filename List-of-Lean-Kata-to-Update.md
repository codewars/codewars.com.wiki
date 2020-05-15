Lean v3.11.0 with mathlib [51e2b4c](https://github.com/leanprover-community/mathlib/commit/51e2b4ccef20e49bc24ef86a6afe6e48196abbcf) was added.

The following kata are not compatible.

1. [0.999... = 1? Prove it!](https://www.codewars.com/kata/5ea4167a676dc90033f0b5f3)
    ```
    <ERROR::>/workspace/src/Solution.lean:1:0<:LF:>file 'analysis/complex/exponential' not found in the LEAN_PATH
    ```
1. [A sum of consecutive odd primes is extra composite](https://www.codewars.com/kata/5eb0c7163c435d002f65666e)
    ```
    <ERROR::>/workspace/src/Solution.lean:13:6<:LF:>invalid definition, a declaration named 'nat.add_mod' has already been declared
    <PASSED::>No Forbidden Axioms
    ```
1. [a^2=b^3+11](https://www.codewars.com/kata/5e97af00b13ab700244eaae9)
    ```
    <ERROR::>/workspace/src/Solution.lean:1:0<:LF:>file 'data/zmod/quadratic_reciprocity' not found in the LEAN_PATH
    ```

1. [Easy Fermat](https://www.codewars.com/kata/5e8aa432792ce30025db012e)
    ```
    <ERROR::>/workspace/src/Solution.lean:63:2<:LF:>ambiguous overload, possible interpretations<:LF:>  add_mod<:LF:>  nat.add_mod<:LF:>Additional information:<:LF:>/workspace/src/Solution.lean: context: switched to basic overload resolution where arguments are elaborated without any information about the expected type because expected type was not available<:LF:>state:<:LF:>a b c : ℕ,<:LF:>h : a ^ 3 + b ^ 3 = c ^ 3,<:LF:>hp : (a ^ 3 + b ^ 3) % 9 = c ^ 3 % 9,<:LF:>ha : a ^ 3 % 9 = 1 ∨ a ^ 3 % 9 = 8,<:LF:>hb : b ^ 3 % 9 = 1 ∨ b ^ 3 % 9 = 8,<:LF:>hc : c ^ 3 % 9 = 1 ∨ c ^ 3 % 9 = 8<:LF:>⊢ false
    <ERROR::>/workspace/src/Solution.lean:26:45<:LF:>unknown identifier 'lh'<:LF:>state:<:LF:>a : ℕ,<:LF:>ha : ¬3 ∣ a,<:LF:>ha1 : a % 3 + 3 * (a / 3) = a,<:LF:>ha3 : a % 3 < 3,<:LF:>h : a % 3 = 0<:LF:>⊢ a ^ 3 % 9 = 1 ∨ a ^ 3 % 9 = 8
    ```
1. [Every group of order 4 is commutative](https://www.codewars.com/kata/5e8eb40a802e03001ba0733a)
    ```
    <ERROR::>/workspace/test/SolutionTest.lean:1:0<:LF:>file 'data/fintype' not found in the LEAN_PATH
    ```
1. [Order-preserving bijection from rationals to non-zero rationals](https://www.codewars.com/kata/5e8f2337e8e292002f80a1ca)
    ```
    <ERROR::>/workspace/src/Solution.lean:165:27<:LF:>unknown identifier 'irr_sqrt_two.lt_neg_of_not_lt'
    ```
1. [Powerset monad (Part 1)](https://www.codewars.com/kata/5ebd59422398390033476bc0/lean)
1. [Powerset monad (Part 2)](https://www.codewars.com/kata/5ebdab4b287b83000117f99e/lean)
1. [Real Chebyshev](https://www.codewars.com/kata/5d2bd8e414a6ef001a0421d2)
    ```
    <ERROR::>/workspace/src/Solution.lean:1:0<:LF:>file 'analysis/complex/exponential' not found in the LEAN_PATH
    ```
1. [Sum of Multiples of 3 or 5 Below A Given Number](https://www.codewars.com/kata/5e8dccdb8a011a0028a3f5f8)
    ```
    <ERROR::>/workspace/src/Solution.lean:24:22<:LF:>rewrite tactic failed, did not find instance of the pattern in the target expression<:LF:>  d * ?m_1 = d * ?m_2<:LF:>state:<:LF:>3 goals<:LF:>d : ℕ,<:LF:>hd : ¬d = 0,<:LF:>n a₁ a₂ : ℕ,<:LF:>ha₁ : a₁ ∈ finset.range (nat.succ (n / d)),<:LF:>ha₂ : a₂ ∈ finset.range (nat.succ (n / d)),<:LF:>h : a₁ * d = a₂ * d<:LF:>⊢ a₁ = a₂<:LF:><:LF:>d : ℕ,<:LF:>hd : ¬d = 0,<:LF:>n a₁ a₂ : ℕ,<:LF:>ha₁ : a₁ ∈ finset.range (nat.succ (n / d)),<:LF:>ha₂ : a₂ ∈ finset.range (nat.succ (n / d)),<:LF:>h : a₁ * d = a₂ * d<:LF:>⊢ ℕ<:LF:><:LF:>d : ℕ,<:LF:>hd : ¬d = 0,<:LF:>n a₁ a₂ : ℕ,<:LF:>ha₁ : a₁ ∈ finset.range (nat.succ (n / d)),<:LF:>ha₂ : a₂ ∈ finset.range (nat.succ (n / d)),<:LF:>h : a₁ * d = a₂ * d<:LF:>⊢ ℕ
    ```
1. [Times Three, Plus Five](https://www.codewars.com/kata/5e59626530e9d00028bbe569)
    ```
    <ERROR::>/workspace/src/Solution.lean:55:6<:LF:>unknown identifier 'lh'<:LF:>state:<:LF:>n m : ℕ,<:LF:>hm : times_3_plus_5 m,<:LF:>ihm : decide._match_1 m (m % 5) = tt,<:LF:>hm5 : m % 5 < 5,<:LF:>h : m % 5 = 0<:LF:>⊢ decide._match_1 (m * 3) (m * 3 % 5) = tt
    ```
1. [Uniqueness of limits in a metric space](https://www.codewars.com/kata/5ea1f341014f0c0001ec7c5e)
    - Timeouts