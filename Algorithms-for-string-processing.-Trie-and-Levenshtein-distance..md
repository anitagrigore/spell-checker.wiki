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

A Trie is an ordered tree data structure that has a constant number of children (in this case, 26 represented by the number of letters in the dictionary), ?? where words can be saved, letter by letter, in the depth of it. ?? In my implementation, it supports insertions, deletions and searches of a word given as an argument to the function. Each node in the Trie contains a pointer to the parent node, an array of children and the number of it and a flag, _end_of_word_, that is set when the node is the end of a word from the dictionary.

To insert a word, first I have to check for an existing prefix in the Trie, and then adding (if is necessary) the remaining letters and setting the flag _end_of_word_ on the last letter.

To search for a word in the Trie, it's not enough to search the sequence of letters. For it to really be an existing word, the _end_of_word_ flag has to be set in the last letter of the wanted word. This way, if the word **moment** is already saved in the Trie, with the flag set only on the letter **t** and we search the word **mom**, the function _has_word_ will return false.

Both the insertion and the search have a complexity of O(word_length).

To implement the deletion, I considered 4 cases:
* the word does not exist in the Trie, so there is nothing to delete
* the word has no letter in common with another word, so delete all the nodes
* the word has a prefix with another word, so delete until the _end_of_word_ is set
* the word is a prefix for another word, so just set the _end_of_word_ flag to false

Considering the cases listed above, the complexity varies, but the worst case scenario is, like for the insertion and search, O(word_length).

The main advantage of this data structure that the search is proportionate with the length of the word, in contrast with other data structures where it is proportionate with the number of keys known. Also, another advantage is that this structure can save other types of keys, beside strings, depending on the necessity and the dictionary.

A big disadvantage is the space needed for saving the words in the memory. A Trie saves, even if it's not necessary, 26 children for each node, which is very cost consuming for the memory use. 

## Levenshtein distance

