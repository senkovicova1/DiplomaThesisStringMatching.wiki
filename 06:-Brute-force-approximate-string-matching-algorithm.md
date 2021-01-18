Here we discuss approximate string matching. As the name suggest, valid shifts are not only those where the pattern matches a part of the text exactly, but also those who somewhat match a part of the text. We call this "somewhat" edit distance. It is the number of changes* made to a pattern to create a string that matches a part of the text exactly. 

We calculate edit distance using the Levenshtein distance formula. In our code, we will calculate it using dynamic programming - that is, we create a matrix and every entry is defined by entries before.

*changes such as deleting, inserting or substituting a letter