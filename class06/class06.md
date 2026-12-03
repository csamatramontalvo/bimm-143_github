# class06
Calista Samatra-Montalvo

- [Quarto](#quarto)

## Quarto

``` r
1 + 1
```

    [1] 2

Q1. Write your first R function: add() Write a first simple function
add() to add numbers together. Make sure to include comments in your
function explaining what it does and why you do things the way you do.

``` r
#this function adds two numbers together.
#x and y are the two numbers that we provide.
# we use + to calculate the sum of the two inputs.
add <- function(x, y) {
  x + y
}
```

``` r
add(4,7)
```

    [1] 11

``` r
#this function can add either two numbers or a single vector.
#if the user gives two inputs, x and y are added together.
#if the user gives only one input, the values in the vector are added together. 
#the if statement allows the function to handle both situations. 
add <- function(x, y = NULL) {
  
  if (is.null(y)) {
    sum(x)
  } else {
    x + y
  }
}
add(c(4,7,10))
```

    [1] 21

``` r
# This function can add any number of inputs.
# The ... (dots) allow the user to provide as many numbers as they want.
# list(...) collects all of the inputs provided by the user.
# unlist() turns those inputs into a single vector.
# sum() then adds all of the numbers together.

add <- function(...) {
  sum(unlist(list(...)))
}
add(1,2,3,-4)
```

    [1] 2

``` r
# This function adds any number of inputs together.
# The ... (dots) allow the user to provide multiple numbers or vectors.
# sum() is used because it can add all of the provided values together.
add <- function(...) {
  sum(...)
}
sum()
```

    [1] 0

> Your first version should return a multi-element vector of single
> character nucleotides. For example generate_dna(6) might return “A”,
> “T”, “T”, “G”, “A”, “C”. \[1 pt\]

``` r
#this function generates a random DNA sequence.
#n is the number of nucleotides the user wants.
#sample() randomly selects nucleotides from A,T,G and C.
#replace = TRUE allows the same nucleotides to be selected more than once. 
generate_dna <- function(len,fasta=FALSE) {
  #Make a multi-element nucleotide vector
 s<- sample(x=c("A","C","G","T"),size=len,replace=TRUE)
 
if(fasta) {
  #Make a single element vector
  s<-paste(s,collapse = "")
  
  ##Add a FASTA > id line
   id <- paste(">length",len,sep = "")
  s<-paste(id,s)
  cat(s)
}
 return(s)
}
```

> 2.  Your second version should optionally be able to return either a
>     multi-element vector of single character nucleotides (as before)
>     or a single character string (not a vector of single letters but a
>     singe vector of multiple letters). For example “AAGGCTG”. \[1 pt\]

``` r
paste(c("A","C","A"), collapse="")
```

    [1] "ACA"

``` r
flag<-FALSE
if(flag){
  cat("Look at me! We are in here")
} else { 
  cat("Nooooooo!")
  }
```

    Nooooooo!

> Finally, create a final version of your function that prints out a
> FASTA format sequence with an id line indicating the sequence length.

``` r
len <-9
paste(">length",len)
```

    [1] ">length 9"

``` r
x <- generate_dna(10,fasta=T)
```

    >length10 TTGACCAGAC

``` r
generate_protein <-function(len,fasta=FALSE) { 
  
  #The 20 standard amino-acids
aa <-c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S",
"T", "W", "Y", "V")

#Multi-element nucleotide vector
s <-sample(x=aa, size=len,replace=TRUE)

if(fasta)
  #Make a single element vector
  s <-paste(s,collapse="")

## Add a FASTA > id line
id <- paste(">length",len,sep = "")
s <-paste(id,s,"\n", sep = "\n")
cat(s)
} 
```

``` r
x<- generate_protein(6,fasta=T)
```

    >length6
    EQCITI

``` r
x <-generate_protein(7,fasta=T)
```

    >length7
    HHMSRQK

``` r
x<- generate_protein(8,fasta=T)
```

    >length8
    RHPGCWYF

``` r
x<- generate_protein(9,fasta=T)
```

    >length9
    KTILGWEID

``` r
x<- generate_protein(10,fasta=T)
```

    >length10
    LNHAKTIDQE

``` r
x<- generate_protein(11,fasta=T)
```

    >length11
    PSSYGNNQYWA

``` r
x<- generate_protein(12,fasta=T)
```

    >length12
    RMMRFSNCRSIS

``` r
x<- generate_protein(13,fasta=T)
```

    >length13
    EMELMLHEPTIRI

``` r
x<- generate_protein(14,fasta=T)
```

    >length14
    ETGVQCNFNMVEKN

``` r
x<- generate_protein(15,fasta=T)
```

    >length15
    FDSDVVVETQDMCHK

We can do this with a ‘for()’ loop:

``` r
for(i in 1:10) {
  cat(i,"\n")
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

| Length | %cov  | %ide  | Unique(Y/N) |
|--------|-------|-------|-------------|
| 6      | 100   | . 100 | . N.        |
| 7\.    | 100   | 100   | . N.        |
| . 8.   | . 100 | 100\. | . N.        |
| . 9.   | . 100 | 88.9  | . Y.        |
| . 10.  | 90\.  | . 100 | Y.          |
| . 11.  | 82\.  | 88.9  | . Y.        |
| 12\.   | . 83. | . 80. | . Y.        |

Then answer the following in 1–3 sentences each: a. At which sequence
length do your randomly generated peptides start to look “unique in
nature” (i.e. no 100% coverage + 100% identity hit)? \[1 pt\] The
randomly generated peptides start to look “unique in nature” at length 9
amino acids, as the best hit no longer has a 100% query coverage and
100% sequence identity. Longer peptides are less likely to match an
existing protein exactly.

2.  Speculate why very short random peptides are almost always found in
    nr, while longer ones typically are not. Your answer should refer
    both to the size of the sequence space (20𝐿 for a peptide of length
    𝐿) and to the size of the known protein universe. \[1 pt\]

Short peptides are always found in the nr database since they have a
small sequence space of 20L so there are fewer possible combinations of
amino acids. As peptide length increases, the number of possible
combinations grows, making it less likely for a random peptide will have
an exact match in the database.

In 3–6 sentences total and using your Q5 data and the reasoning from
Q5b, what do you think this minimum length is and why might it be a bad
design choice for the immune system to present very short peptides?

I think the minimum length for MHC class II presentation is around 9
amino acids, and my Q5 results showed that peptides of length 9 and
longer started to appear unique in nature. Since the number of possible
peptide sequences increase exponentially as 20L, longer peptides are
less likely to match existing proteins exactly. If the immune system
presented short peptides, they would more likely match peptides from the
body’s own proteins, making it harder for the cells to distinguish
between self and foreign proteins, causing the immune system to attack
healthy cells.
