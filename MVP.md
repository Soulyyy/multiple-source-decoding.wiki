## **Overview**

This document is not completed. Fundamental changes might still occur.

The purpose of this document is to describe the first iteration of multiple source decoding.

On a general level, this project will be a command line application that would take a binary input as a String value and apply convolutional encoding + Viterbi decoding to the input. This application will only use the 5,7 matrix for convolutional encoding and use Viterbi via Trellis.

## **Termins**

A 5,7 matrix is a binary matrix in the form of:

1,0,1

1,1,1


Convolutional encoding - https://en.wikipedia.org/wiki/Convolutional_code

Viterbi decoding - https://en.wikipedia.org/wiki/Viterbi_decoder

## **Scenarios**

**Scenario 1:**
Ivan is a cellar autist, who for some really obscure reason likes to see how 5,7 convolutionally encoded data looks like and wants to see the log of how it's decryped using Viterbi. However, sometimes he only cares about the convolutional encoding, sometimes he wants to just check whether the input he gives yields the correct result.

Ivan is quite tech savy, as he is capable of runnin java -jar <path-to-jar> <input> to see this data.

## **Non Goals**

This version is not going to support the following:

* using a different convulution matrix
* reading file input