# 2.1.R basics
## Regular expression (regex)
Example in the Mock quiz:
```{r}
# Q2: Write an R expression that returns all gene names from myIDs that begin a number.
myIDs$name[grep(myIDs$name, pattern = "^[0-9]")]

# Q12": What does this piece of code set mySeq do?
mySeq <- "ABC_12"
mySeq <- gsub("[^a-zA-Z]", "", mySeq)
# Note: ^[0-9] and [^0-9] are different expressions
```
More examples of valid expressions:
```{r}
cat                # matches the literal string "cat"
^cat                # matches "cat" at the beginning of a line
cat$                # matches "cat" at the end of a line
\bcat\b             # matches the whole word "cat"
```

```{r}
\d                 # matches any single digit
[0-9]              # matches any digit (same as \d)
[a-z]              # matches any lowercase letter
[a-zA-Z]           # matches any letter
\w                 # matches letter, digit, or underscore
```

```{r}
\d{3}               # matches exactly three digits
\d+                 # matches one or more digits
\d*                 # matches zero or more digits
\d?                 # matches zero or one digit
```

## Data frame operations
Examples in the Mock quiz:
```{r}
# Q3: return prot with expression greater than 20 in 1+ condition
myIDs$name[which(myIDs$ctrl > 20 | myIDs$stim > 20)]

# Q4: add a new column named "fold_change"
myIDs$fold_change = log(myIDs$stim/myIDs$ctrl, base = 2)

# Q5: return prot with both uID and refID available
myIDs$name[which(!is.na(myIDs$uID) & !is.na(myIDs$refID))]

# Q8: select prot shorter than 2000 residues
tf$name[which(tf$seqLen < 2000)]

# Q9: return the number of prot longer than "Hoxa5"
length(which(tf$seqLen > tf$seqLen[which(tf$name == "Hoxa5")]))

# Q10: return distinct species
unique(tf$species)
```

## Matrix operations
Examples in the Mock quiz:
```{r}
# Given the R code:
m <- matrix(c(0,1,1,2,3,5,8,13,21,34,55,89), byrow = FALSE, ncol = 3, nrow = 4)
# 0  3  21
# 1  5  34
# 1  8  55
# 2  13 89

# Q14: What is the output of:
m[as.integer(TRUE), TRUE]
# Answer: m[1,] 0 3 21

# Q15: What is the output of:
m[nrow(m), ncol(m)]
# Answer: m[4,3] 89

# Q16: What is the output of:
m[1, 2]
# Answer: 3

# Q17: What is the output of:
m[, 2]
# Answer: 3,5,8,13
 
# Q18: What is the output of:
m[ncol(m), nrow(m)]
# Answer: Error

# Q19: By excluding the parameter "byrow" would the answer to the previous question be different?
# Answer: byrow = FALSE is default value for the parameter.
```

## Basic operations in R
Examples in the Mock quiz:
```{r}
# Q6: You get the error: Error in str_pad("DIVMTQSPSS", 15): could not find function "str_pad". What happened?
library("stringr")

# Q7: What is one way this string representation of a sequence can be split into a vector of single characters?
seq <- "mssyfvnsfpngpdy"
unlist(strsplit(seq, split = ""))

# Q11: Given x <- 6:1, for each of the below check true for the R commands that give the result 3.5.
x <- 6:1
mean(x)
mean(x[])
mean(x[c(-1, -6)])
mean(x[c(2,2,5,5)])
sum(x)/length(x)
mean(x[1:6])
mean(6:1)
mean(x[c(TRUE,FALSE,FALSE,FALSE,FALSE,TRUE)])
mean(x[x==3] + 0.5)
mean(x[X>2]) - 1

# Q21: Why does strsplit() need unlist? Couldn't it just return a vector?
# Answer: Because strsplit() is designed to handle a character vector and each string may split into a 
# different-length result, it must return a list, and unlist() is only needed when you know there is a 
# single string and want a flat vector.
```
# 2.2.Bioinformatics basics
## Protein
Examples in the Mock quiz:
```{r}
# Q13: Describe an abstraction to present protein-protein interactions

# Q20: Name the different types of identifiers that can be associated with a protein?
# Answer: uniprot(Q00987), refseq(NP_001138811), ensembl(ENST0000258149), HGNC/Hugo Gene ID(HGNC:6973), 
# MGI(finally recently retired)
```

## Week 2 review file
[Mock Quiz](https://github.com/bcb420-2026/Feiyang_Sun/blob/main/Week2/Lecture2_Mock_Quiz.pdf)