# Introduction

## Describing the problem

In a world dominated by technology, strings and characters are everywhere: text messages sent online, searches made on different browsers and even in out own organism, where the DNA sequences are considered string of different symbols with a well known meaning.

This is why the need for powerful algorithms for string processing has appeared in the recent years.

Some of the real-life necessities are, for example, the spell-checking programs implemented by almost every text editor on the market or even the auto complete system offered by every online browser.

Another example, one that is not so well known but is very important in the science world and in the development of it, is the sequence alignment. In bioinformatics, this represents a way of arranging the sequences of DNA, RNA, or protein to identify regions of similarity that may be a consequence of functional, structural, or evolutionary relationships between the sequences. Aligned sequences of nucleotide or amino acid residues are typically represented as rows within a matrix. Gaps are inserted between the residues so that identical or similar characters are aligned in successive columns. 

## Solutions

To solve the problems presented above, I chose the data structure Trie and an edit distance algorithm called Levenshtein distance. In this paper, I will compare this algorithm with others, like Hamming distance, but only to quantify the efficiency of it.

### Trie

A Trie is an ordered tree data structure used to store a dynamic set or associative array where the keys are usually strings. The root is empty and every child is represented by a letter from a previously declared alphabet. To store a string in a Trie, a depth search started from the child corresponding the wanted letter is needed. Because of this implementation, the program uses less memory (in most cases). That is because instead of saving all the words individually, we just add the needed letters to the already existing prefixes.

A common use of the Trie is found in the search engines to offer suggestions based on the characters you already written. For example, if you would search the word "tree" in a search engine, you can get suggestions like "tree of life" or "treehouse".

### Levenshtein distance

The Levenshtein distance computes the difference of characters between two strings. This is computed using a mathematical formula witch works for deleting, inserting and replacing a character.
The mathematical formula for computing Levenshtein distance is:

// TODO

## Criteria for evaluating the solutions

To evaluate and analyze the solutions proposed by me, I created two types of tests. To check the correctness of the code, I used unit tests of general cases, but also for edge cases and to check e efficiency of the algorithm, I wrote benchmarks.

The unit tests are written with the sole purpose of checking the functionality of the Trie, without taking into account the performance of the algorithm. But, because the accuracy of the benchmarks shouldn't be influenced by the use of RAM memory, all the code is optimized from this point of view.

For the performance of the operations supported by the Trie, I created benchmarks using the American English dictionary. The size of the dictionary inserted in a Trie instance is about 4.5MB. The file is processed to obtain and compare the insertion, deletion and the search of words in the Trie. The words are inserted in random order.

For the Levenshtein distance, I wrote two different implementations, one that uses a Trie and another that uses an array to store the dictionary. I will compare the results given by the both implementations using an unit test and the performance with benchmarks that test the search of suggestions for correcting a misspelled word with words from the dictionary.

# Presenting the solutions

## Trie

