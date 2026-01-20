# R basics
## Regular expression
Example in the Mock quiz:
```{r}
# Q2: Write an R expression that returns all gene names from myIDs that begin a number.
myIDs$name[grep(myIDs$name, pattern = "^[0-9]")]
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

# Bioinformatics basics