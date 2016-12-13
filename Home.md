# Welcome to the sage-guess (GuessingFormulasForSequences) WIKI!

## Installation Instructions 

I'm still in the process of creating a new experimental Sage package to install the `guess` package with the normal Sage source code. Until then, the following instructions can be used to install the package using `git`: 
 1. From your favorite command line, run `$ git clone https://github.com/maxieds/sage-guess.git`
 2. Change directories by running `$ cd sage-guess`
 3. Open `sage` to start running the examples below: `$ sage`

## Summary of the sage-guess Package Files

| **File Number:** | **Source File:**                    | **Description:** | **Included Repo Test Files:**        |
|:------------------:|:-----------------------------------:|------------------|:-------------------------------:|
| 1                  | `ColorizeString.py`                 | Defines print functions for ANSI-formatted printing to a terminal. | `test-colorize-printing.sage`   |
| 2                  | `GuessConfig.py`                    | Package constants and a few small shared utility functions. |                                 |
| 3                  | `GuessingFormulasForSequences.py`   | Python wrappers around the `FriCAS` GuessingFormulasForSequences package. |                                 |
| 4                  | `Guess.py`                          | Definitions of the colaborative sequence formula guessing routines in Sage (and some newly added routines to handle factors of otherwise difficult to recognize special sequences). | `test-guess.sage`               |
| 5                  | `SearchSequenceFactors.py`          | Implements a data structure for factorization-based searches of special factors of an (a sequence of) integer (integers). |                                 |
| 6                  | `SequenceElement.py`                | Implements classes for sequence elements, sequence generators, and related utility classes. |                                 |
| 7                  | `SpecialSequences.py`               | Implements several well-known triangular sequences in two indices and a couple of other special function forms that are still not stock in Sage. Also defines the `SeqGen_*` objects used to denote special sequence factors in the main guessing routine in `Guess.py`. |                                 |

## Approach to Writing the Package

The idea in writing the main package `guess(sequence, ...)` routine was to identify difficult to recognize special sequences factors by factorization-based searches and then pass the comparatively simpler remaining sequence elements into existing packages that are already suited to guess formulas for them. This approach is similar to the factorization-based approach used in the polynomial sequence formula recognition package for Sage and Mathematica described [here](https://arxiv.org/abs/1609.07301). In other words, we define wrapper functions around existing sequence recognition packages and functions from FriCAS and Sage to parse the "remainder sequences" and implemented a new set of integer-factorization-based searches for user-specified special sequence factors in the input sequence. 
The next sections explain the usage of both the wrapper functions around the existing software and the usage of the new `guess(sequence, ...)` functionality in our package by example. 

# Wrappers Around Existing Packages and Guessing Functions

## The FriCAS GuessingFormulasForSequences Package

The `sage-guess` package provides wrappers around the FriCAS sequence formula [guessing package](http://axiom-wiki.newsynthesis.org/GuessingFormulasForSequences) which bundle and handle translating FriCAS types to Sage types. We provide an example below to document the usage of these wrapper functions in Python: 

```sage
    sage: from GuessingFormulasForSequences import *
    sage: sm = GuessingFormulasForSeqs.guess([1, 4, 9, 16, 25, 36, 49])
    sage: sm[0].print_summary()
       >> Sequence Formula:  n^2 + 2*n + 1
    sage: func = sm[0].get_functor()
    sage: n = var('n'); factor(func(n))
    (n + 1)^2
    sage: func(3)
    16
``` 

## Searching the OEIS Database in Sage

We also make use of the built-in Sage function `oeis` by defining the wrapper function 
`guess_oeis_formula(sequence)`. Using this wrapper function, we can, for example, 
find matches in the OEIS database for the first few triangular numbers: 

```sage
     sage: seqnums = guess_oeis_formula([1, 3, 6, 10, 15, 21])
     sage: map(lambda sm: sm.print_summary(), seqnums)
        >> A000217: Triangular numbers: a(n) = binomial(n+1,2) = n(n+1)/2 = 0 + 1 + 2 + ... + n.
        >> First Sequence Values:  [0, 1, 3, 6, 10, 15, 21, 28, 36, 45]
        >> A037123: a(n) = a(n-1) + Sum of digits of n.
        >> First Sequence Values:  [0, 1, 3, 6, 10, 15, 21, 28, 36, 45]
     [None, None]
```

## Guessing Rational Generating Functions for a Sequence

The package defines a wrapper around the rational generating function capability of the built-in Sage
module `CFiniteSequences` by the function `guess_generating_function(sequence)`. 
We can guess a generating function for particular columns of 
special triangular sequences. In this example, we guess a generating 
function for the third column of the Stirling numbers of the 
second kind: 

```sage
     sage: from SpecialSequences import *
     sage: s2seq = [S2(n, 3) for n in range(3, 12)]
     sage: print s2seq
     [1, 6, 25, 90, 301, 966, 3025, 9330, 28501]
     sage: guess_generating_function(s2seq)[0].print_summary()
        >> Sequence OGF:  1/(-6*x^3 + 11*x^2 - 6*x + 1)  =  1 + 6*x + 25*x^2 + 90*x^3 + O(x^4)
        >> Recurrence:  Homogenous linear recurrence with constant coefficients of degree 3: a(n+3) = 6*a(n+2) - 11*a(n+1) + 6*a(n), starting a(0...) = [1, 6, 25]
```
     
Compare with the corresponding result returned from a match in the OEIS database: 

```sage
     sage: guess_oeis_formula(s2seq)[0].print_summary()
        >> A000392: Stirling numbers of second kind S(n,3).
        >> First Sequence Values:  [0, 0, 0, 1, 6, 25, 90, 301, 966, 3025]
```

Note that the corresponding exponential generating function of the 
sequence, despite having a well-known closed-form expression, is 
not found so readily by these functions. 

# Examples of the New Guess Package Routines 

## Recognizing Several Initial Example Sequences

We provide multiple examples to document the current functionality of the 
guessing package routines. Let's first load packages and then 
define the following helper function for the ANSI formatted pretty 
printing of our formula results: 

```sage
     sage: from Guess import *
     sage: from SpecialSequences import *
     sage: from ColorizeString import print_color_string
     
     sage: def print_match_summary(fmatches): 
     ....:      for (fidx, fmatch) in enumerate(fmatches): 
     ....:           header_string = " ==== Formula Match # %d / %d ==== " % \
     ....:                           (fidx + 1, len(fmatches))
     ....:           print_color_string(header_string, 
     ....:                              opts = ['FGWHITE', 'BGBLACK', 'BOLD', 'UL'])
     ....:           print ""
     ....:           fmatch.print_summary()
     ....:      print "\n"
```

To begin with, let's guess a formula for a 
sequence that is already easily handled by existing software: 

```sage
     sage: sm = guess([0, 1, 4, 9, 16, 25, 36], spseq_factors = [])
     sage: print_match_summary(sm) 
      ==== Formula Match # 1 / 2 ==== 
         >> Sequence Formula:  n^2 + 2*n + 1
      ==== Formula Match # 2 / 2 ==== 
         >> Sequence Formula:  n^2 + 2*n + 1
```

Another example: 

```sage     
     sage: seq = [2**m for m in range(2, 10)]
     sage: print seq 
     [4, 8, 16, 32, 64, 128, 256, 512]
     sage: sm = guess(seq, spseq_factors = [])
     sage: sm[0].print_summary()
        >> Sequence Formula:  4*2^n
```

Let's demonstrate another couple of options to the guess function 
before moving on. First, we consider the usage of the ``expected_factors`` 
option used to remove noisy special factors when we preprocess the 
sequence: 

```sage     
     sage: noise = [1, 11, 3, 17, 19, 18, 2, 10, 1]
     sage: seq = [(3**n) * noise[n] for n in range(0, len(noise))]
     sage: sm = guess(seq, spseq_factors = [], expected_factors = noise)
     sage: sm[0].print_summary()
        >> Sequence Formula:  3^n
```

We can also define more predictable expected factors of the input 
sequence by defining a user guess function: 

```sage
     sage: user_guess_func = lambda n: Rational(3 * (2**n)) / factorial(n)
     sage: seq = [3 * user_guess_func(n) * Binom2(n+3, 3) for n in range(0, 8)]
     sage: print seq 
     [9, 288, 1800, 4800, 7350, 37632/5, 28224/5, 23040/7]
     sage: sm = guess(seq, user_guess_func = user_guess_func, 
     ....:            spseq_factors = [SeqGen_Binomial, SeqGen_BinomialSquared])
     sage: print_match_summary(sm)
      ==== Formula Match # 1 / 10 ==== 
        >> Sequence Formula:  1/12*n^6 + n^5 + 29/6*n^4 + 12*n^3 + 193/12*n^2 + 11*n + 3
      ==== Formula Match # 2 / 10 ==== 
        >> Sequence Formula:  1/12*n^6 + n^5 + 29/6*n^4 + 12*n^3 + 193/12*n^2 + 11*n + 3
      ==== Formula Match # 3 / 10 ==== 
        >> Factors Formula:     Binom(3, 1) * RemSeq(n)
        >> Remaining Sequence:  [1, 16, 100, 400, 1225, 3136, 7056, 14400]
        >> Remaining Sequence Formula(s):  [1/36*n^6 + 1/3*n^5 + 29/18*n^4 + 4*n^3 + 193/36*n^2 + 11/3*n + 1, 1/36*n^6 + 1/3*n^5 + 29/18*n^4 + 4*n^3 + 193/36*n^2 + 11/3*n + 1]
      ==== Formula Match # 4 / 10 ==== 
        >> Factors Formula:     Binom(3, 2) * RemSeq(n)
        >> Remaining Sequence:  [1, 16, 100, 400, 1225, 3136, 7056, 14400]
        >> Remaining Sequence Formula(s):  [1/36*n^6 + 1/3*n^5 + 29/18*n^4 + 4*n^3 + 193/36*n^2 + 11/3*n + 1, 1/36*n^6 + 1/3*n^5 + 29/18*n^4 + 4*n^3 + 193/36*n^2 + 11/3*n + 1]
      ==== Formula Match # 5 / 10 ==== 
        >> Factors Formula:     Binom(n + 3, 1) * RemSeq(n)
        >> Remaining Sequence:  [1, 12, 60, 200, 525, 1176, 2352, 4320]
        >> Remaining Sequence Formula(s):  [1/12*n^5 + 3/4*n^4 + 31/12*n^3 + 17/4*n^2 + 10/3*n + 1, 1/12*n^5 + 3/4*n^4 + 31/12*n^3 + 17/4*n^2 + 10/3*n + 1]
      ==== Formula Match # 6 / 10 ==== 
        >> Factors Formula:     Binom(n + 3, 2) * RemSeq(n)
        >> Remaining Sequence:  [1, 8, 30, 80, 175, 336, 588, 960]
        >> Remaining Sequence Formula(s):  [1/6*n^4 + 7/6*n^3 + 17/6*n^2 + 17/6*n + 1, 1/6*n^4 + 7/6*n^3 + 17/6*n^2 + 17/6*n + 1]
      ==== Formula Match # 7 / 10 ==== 
        >> Factors Formula:     Binom(n + 3, n + 1) * RemSeq(n)
        >> Remaining Sequence:  [1, 8, 30, 80, 175, 336, 588, 960]
        >> Remaining Sequence Formula(s):  [1/6*n^4 + 7/6*n^3 + 17/6*n^2 + 17/6*n + 1, 1/6*n^4 + 7/6*n^3 + 17/6*n^2 + 17/6*n + 1]
      ==== Formula Match # 8 / 10 ==== 
        >> Factors Formula:     Binom(n + 3, n + 2) * RemSeq(n)
        >> Remaining Sequence:  [1, 12, 60, 200, 525, 1176, 2352, 4320]
        >> Remaining Sequence Formula(s):  [1/12*n^5 + 3/4*n^4 + 31/12*n^3 + 17/4*n^2 + 10/3*n + 1, 1/12*n^5 + 3/4*n^4 + 31/12*n^3 + 17/4*n^2 + 10/3*n + 1]
      ==== Formula Match # 9 / 10 ==== 
        >> Factors Formula:     Binom2(n + 3, n) * RemSeq(n)
        >> Remaining Sequence:  [3, 3, 3, 3, 3, 3, 3, 3]
        >> Remaining Sequence Formula(s):  [3]
      ==== Formula Match # 10 / 10 ==== 
        >> Factors Formula:     Binom2(n + 3, 3) * RemSeq(n)
        >> Remaining Sequence:  [3, 3, 3, 3, 3, 3, 3, 3]
        >> Remaining Sequence Formula(s):  [3]
```

## Normalized First-Order Harmonic Numbers

Next, lets define an input sequence involving the factorial normalized 
first-order harmonic numbers. This sequence arises as cases of at least 
three of the default special sequence factors, so this example 
should generate some additional results for comparison: 

```sage
     sage: seq = [factorial(n+1) * harmonic_number(n+1, 1) for n in range(0, 8)]
     sage: spseq_factors = [SeqGen_FirstOrderHarmonic, SeqGen_StirlingS1]
     sage: sm = guess(seq, spseq_factors = spseq_factors, num_seq_factors = 1)
     sage: print_match_summary(sm)
      ==== Formula Match # 1 / 2 ==== 
        >> Factors Formula:     NormalizedH1Number(n + 1) * RemSeq(n)
        >> Remaining Sequence:  [1, 1, 1, 1, 1, 1, 1, 1]
        >> Remaining Sequence Formula(s):  [1]
      ==== Formula Match # 2 / 2 ==== 
        >> Factors Formula:     StirlingS1(n + 2, 2) * RemSeq(n)
        >> Remaining Sequence:  [1, 1, 1, 1, 1, 1, 1, 1]
        >> Remaining Sequence Formula(s):  [1]
```

Similarly, we can repeat the same search except with index inputs to the 
sequence shifted from n+1 -> 2n+1: 

```sage
     sage: seq = [factorial(2*n+1) * harmonic_number(2*n+1, 1) for n in range(0, 8)]
     sage: sm = guess(seq, spseq_factors = spseq_factors, num_seq_factors = 1)
     sage: print_match_summary(sm)
      ==== Formula Match # 1 / 2 ==== 
        >> Factors Formula:     NormalizedH1Number(2 * n + 1) * RemSeq(n)
        >> Remaining Sequence:  [1, 1, 1, 1, 1, 1, 1, 1]
        >> Remaining Sequence Formula(s):  [1]
      ==== Formula Match # 2 / 2 ==== 
        >> Factors Formula:     StirlingS1(2 * n + 2, 2) * RemSeq(n)
        >> Remaining Sequence:  [1, 1, 1, 1, 1, 1, 1, 1]
        >> Remaining Sequence Formula(s):  [1]
```

Another related sequence case is formed by the second column of the 
Stirling numbers of the first kind with S1(n, 2) = (n-1)! H_{n-1}, 
where H_n denotes the sequence of first-order harmonic numbers 
corresponding to the sequence of partial sums of the divergent 
harmonic series: 

```sage     
     sage: seq = [S1(3*n+1, 2) for n in range(0, 6)]
     sage: sm = guess(seq, spseq_factors = [SeqGen_StirlingS1, 
     ....:                                  SeqGen_FirstOrderHarmonic])
     sage: print_match_summary(sm)
      ==== Formula Match # 1 / 2 ==== 
        >> Factors Formula:     StirlingS1(3 * n + 4, 2) * RemSeq(n)
        >> Remaining Sequence:  [1, 1, 1, 1, 1]
        >> Remaining Sequence Formula(s):  [1]
      ==== Formula Match # 2 / 2 ==== 
        >> Factors Formula:     NormalizedH1Number(3 * n + 3) * RemSeq(n)
        >> Remaining Sequence:  [1, 1, 1, 1, 1]
        >> Remaining Sequence Formula(s):  [1] 
```

## A Special Sequence Involving Stirling Numbers

An example where the special sequence factor identified is not an 
exact match for the sequence, and is thus non-trivially passed into the 
guess_remaining_sequence function for inspection: 

```sage
     sage: seq = [13 * n * S1(3*n+1, 2*n+2) for n in range(1, 8)]
     sage: print seq 
     [13, 546, 33930, 2900040, 318475430, 42883563996, 6851359865350]
     sage: sm = guess(seq, spseq_factors = [SeqGen_StirlingS1])
     sage: print_match_summary(sm)
      ==== Formula Match # 1 / 1 ==== 
         >> Factors Formula:     StirlingS1(3 * n + 4, 2 * n + 4) * RemSeq(n)
         >> Remaining Sequence:  [13, 26, 39, 52, 65, 78, 91]
         >> Remaining Sequence Formula(s):  [13*n + 13, 13*n + 13]
```

## Generating the Negative-Order Polylogarithm Series (Eulerian Numbers)

The numerators of the negative order polylogarithm series are 
expanded by the first-order Eulerian number triangle. We can compute 
formulas for sequences of the coefficients of these numerator functions 
in the following way: 

```sage
     sage: n, z = var('n, z')
     sage: scf = 3
     sage: getseq_func = lambda gf, z, scf: \
     ....:               expand(numerator(factor(gf))).coefficient(z, scf)
     sage: seq = [int(getseq_func(sum((n**k) * (z**n), n, 1, infinity), z, scf)) \
     ....:        for k in range(scf, 8 + scf)]
     sage: sm = guess(seq, spseq_factors = [SeqGen_EulerianE1])
     sage: print_match_summary(sm) 
      ==== Formula Match # 1 / 2 ==== 
        >> Factors Formula:     EulerianE1(n + 3, n) * RemSeq(n)
        >> Remaining Sequence:  [1, -1, 1, -1, 1, -1, 1, -1]
        >> Remaining Sequence Formula(s):  [-1, binomial(-1, n)]
      ==== Formula Match # 2 / 2 ==== 
        >> Factors Formula:     EulerianE1(n + 3, 2) * RemSeq(n)
        >> Remaining Sequence:  [1, -1, 1, -1, 1, -1, 1, -1]
        >> Remaining Sequence Formula(s):  [-1, binomial(-1, n)]
```

## A Double Factor Special Sequence

Finally, we conclude the examples in this short section by producing 
a working, but still semi-toy, mocked example of an input 
sequence with factors of not one, but two special sequences: 
     
```sage
     sage: seq = [S1(2*n, n) * S2(n+3, 3) for n in range(1, 8)]
     sage: sm = guess(seq, num_seq_factors = 2, \
     ....:            spseq_factors = [SeqGen_StirlingS1, SeqGen_StirlingS2])
     sage: print_match_summary(sm)
      ==== Formula Match # 1 / 1 ==== 
        >> Factors Formula:     StirlingS2(n + 4, 3) * StirlingS1(2 * n + 2, n + 1) * RemSeq(n)
        >> Remaining Sequence:  [1, 1, 1, 1, 1, 1, 1]
        >> Remaining Sequence Formula(s):  [1]
```

# Misc Notes / TODOs / Future Features

     * The FriCAS package returns an incorrect formula on the sequence 
       input of [1, -1, 1, -1, 1, -1, 1, -1]
     * In the tutorial, need to add more non-toy examples of special sequences 
       arising in applications 
     * Would like to add polynomial sequence recognition to the package 
     * Add the GFun.py routines which include many sequence (generating
       function) transformations to try out on the input sequences 
     * For logistical purposes, we only handle special sequences with 
       domain dimensions of 1 or 2. These two cases should cover almost all 
       non-parameterized special sequence cases which are not polynomial in 
       one or more indeterminates, x. 
     * Note that the input sequences are indexed starting from n >= 0, not 
       n >= 1 which is more convenient in some applications. 
     * Need to make sure the input sequence to the guess* routines are 
       integer-valued 
