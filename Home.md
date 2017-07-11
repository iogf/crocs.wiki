Welcome to the crocs wiki!

This wiki describes the features and the benefits from using crocs
to implement regex.

The crocs framework is an attempt to achieve a way of implementing
filters rather than using regex syntax.

### The basics

Suppose you have two sets of strings, the first one is:

**Set A**

~~~
Adc adc adc ado aio ano amo Umo 2ni...
~~~

The second one.

**Set B**

~~~
Adc adc adc ado ...
~~~

You want to filter set A to obtain set B. It means
you want a set of strings whose length is 3 and the middle letter is 'd'.

The approach with crocs it would be:

~~~python
from crocs import *

# Define a variable whose scope is all printable chars.
x = X()

# The pattern of the strings in set B have length 3 and the middle letter
# is 'd', so, we define the general format of the desired pattern with:
b = Pattern(x, 'd', x)

# Just test to check how it would like in regex 
# and get an example of input.
b.test()

~~~

Which would output:

~~~
Regex; .d.
Input: 6dp
Group dict: {}
Group 0: 6dp
Groups: ()

~~~


### Sequences/Include/Exclude

The class X stands for a variable that covers all possible chars, sometimes we need
to explicity define a subset of these chars, it uses Seq class for such.

Consider we have the following sets:

**Set A**

~~~
ab
cd
1d
3c
44
.
.
.

~~~

**Set B**

~~~
ab
cd
.
.
.
~~~

We want to get set B from set A, we would do:

~~~python
from crocs import Seq, Pattern

# Define the scope of the data thats a-z.
p0 = Seq('a', 'z')

# Fetch the chunk from the sequence p0.
c0 = Include(p0)

# Fetch the second chunk from all printable chars.
c1 = X()

# Build the set.
set_b = Pattern(c0, c1)
set_b.test()

~~~

Which would output:

~~~
Regex; [a-z].
Input: f4
Group dict: {}
Group 0: f4
Groups: ()
~~~

The usage of **Exclude** has the meaning of fetching a character which is not in the defined
sequence.

Considering the problem above that is obtaining set B from set A, it could be solved with:

~~~python
from crocs import Seq, Pattern

# Define the scope of the data thats a-z.
p0 = Seq('0', '9')

# Fetch anything that is not in the sequence p0.
c0 = Exclude(p0)

# Fetch the second chunk from all printable chars.
c1 = X()

# Build the set.
set_b = Pattern(c0, c1)
set_b.test()

~~~

Which could output:

~~~
Regex; [^0-9].
Input: WC
Group dict: {}
Group 0: WC
Groups: ()

~~~

Notice that one of the possible inputs is 'WC' since we have't fully described set B at all.

### A wider usage of Include/Exclude

The **Include** and **exclude** can accept one or more sequences or even strings.

~~~python
# Fetch a chunk from either a-c or '_*:/'.
c0 = Include(Seq('a', 'c'), '_*;/')

# Fetch a chunk that is not in the following rage a-z or '_*;/')
c1 = Exclude(Seq('a', 'z'), '_*;/')

# Build the set x.
set_x = Pattern(c0, c1)
set_x.test()

~~~

Which could output:

~~~
Regex; [a-c\_\*\;\/][^a-z\_\*\;\/]
Input: *G
Group dict: {}
Group 0: *G
Groups: ()

~~~

The **Include/Exclude** accept more than one arguments, it should accept just strings and Seq's instances.


# Consuming chars

The **Include/Exclude** class can consume just one char, the class **Times** is used to consume
a chunk whose length is greater.

In order to demonstrate the usage of **Times**, consider the problem of getting set B from set A.

**Set A**

~~~
abcd-13
kjldkf-339
oiausoiu-594
AKJHklkjl-82
xn,m-809
sjdlk23-998
9430lksdaouisu-2
~~~

**Set B**

~~~
abcd-13
kjldkf-339
oiausoiu-594
AKJHklkjl-82
~~~

So, we want set B to contain just ascii letters in lower/upper case before the '-'.

In crocs it could be done with:

~~~python
from crocs import Seq, Times, Include

# Define our sequences with the type of chars we need.
p0 = Seq('a', 'z')
p1 = Seq('A', 'Z')

# Fetch one char of the seuences.
c0 = Include(p0, p1)

# Consume one or more chars from the same sequences
# that c0 was consuming just a char.

data0 = Times(c0, 1)

# The second part , the one after the '-'.
p2 = Seq('0', '9')
c1 = Include(p2)

# Fetch the chunks.
data1 = Times(c1, 1)

# Finally we finally build the set.
set_b = Pattern(data0, '-', data1)
set_b.test()


~~~

Which would output:

~~~
Regex; [a-zA-Z]{1,}\-[0-9]{1,}
Input: KRpbBJwqOi-033
Group dict: {}
Group 0: KRpbBJwqOi-033
Groups: ()
~~~

### The ConsumeBack class

The ConsumeBack class is used to retrieve a given substring from a string under a given condition.

Consider the following two sets of strings:

**Set A**

~~~
abc-132
Dje-39283
ooi-1323
lMl-sj3
Ouilkjs-93j
lassll-44
3kl-948
.
.
.
~~~

**Set B**

~~~
abc
Dje
ooi
lassll
.
.
.
~~~

Suppose you need a regex that would extract from 'abc-132' the string 'abc' and could be used
to produce the set B. You could use the ConsumeBack class in crocs as follows:

~~~python

from crocs import *

# We define our char types, we know it is formed by
# by either ascii lower cases or upper cases.
p0 = Seq('a', 'z')
p1 = Seq('A', 'Z')

# Fetch a random char from the above seqs.
c0 = Include(p0, p1)

# Fetch one or more chars from c0.
data0 = Times(c0, 1)

# Define our pattern that is going to be used as
# a condition to extract from the strings the desired chunks.
p2 = Seq('0', '9')

# Get a random char from p2.
c1 = Include(p2)

# Get one or more chars from c1.
data1 = Times(c1, 1)

# Define the general format of the second part thats
# the condition.

data2 = Pattern('-', data1)

# The condition that will warrant the second part after the '-'
# will be formed by just numbers but will not consume it.
# The below statement asserts that data0 will be built
# using the chars from data0 and data2 will be used
# to warrant the second part after the '-' will contain
# just numbers.
cond = ConsumeBack(data0, data2)

pattern = Pattern(cond)
pattern.test()




~~~


Which would output:

~~~
Regex; [a-zA-Z]{1,}(?=\-[0-9]{1,})
Input: NWWagOP-68370273
Group dict: {}
Group 0: NWWagOP
Groups: ()

~~~

Notice the Group 0 thats the string that would be obtained if the regex were matched against 'NWWagOP-68370273' :)

### The ConsumeBack with negation

In order to explain ConsumeBack with a negation(negative look ahead), consider problem of extracting
set B from set A as follows:

**Set A**

~~~
1alphabeta
2alphaBeta
3233alphalsjd
4alphaoiuoisu
~~~

**Set B**

~~~
2alphaBeta
3233alphalsjd
4alphaoiuoisu
~~~

So, your problem is: extract the string '2alpha' from 'Beta' only if it is not 'beta'.
In crocs you would do as follows.

~~~python
from crocs import *

# The string has digits in the beginning.
p0 = Seq('0', '9')
c0 = Include(p0)
data0 = Times(c0, 1)

# Set up the condition, it will match alpha only if it is not
# followed by beta.
cond = ConsumeBack('alpha', 'beta', neg=True)

# Finally set up the pattern.
pattern = Pattern(data0, cond)
pattern.test()

~~~

Which would output:

~~~

Regex; [0-9]{1,}alpha(?!beta)
Input: 9911947alphaP(92
Group dict: {}
Group 0: 9911947alpha
Groups: ()

~~~

Testing the regex:

~~~
>>> from re import search
>>> regx = search('[0-9]{1,}alpha(?!beta)', '3233alphaskljd')
>>> regx.group(0)
'3233alpha'
>>> regx = search('[0-9]{1,}alpha(?!beta)', '3233alphabeta')
>>> regx.group(0)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'NoneType' object has no attribute 'group'
>>> 
~~~

### The ConsumeNext class

It is used to do a lookbehind assertion, the problem next shows its usage.

Suppose you have the string:

**Strings A**

'abc1332abc90809KKKi82938HUAEHA8098shjkabc999alskjd989KK9283abc898'

Then you want to get the list:

**List B**

~~~
['1332', '90809', '999', '898']

~~~

it means that you would catch just the strings that have digits following 'abc'.

In crocs you would do:

~~~python

from crocs import *

# Fetch one random char in 0-9.
c0 = Include(Seq('0', '9'))

# Get more random chars from c0.
fmt0 = Times(c0)

cond = ConsumeNext('abc', fmt0)
cond.test()

~~~

Which would output:

~~~
Regex; (?<=abc)[0-9]{0,}
Input: abc95
Group dict: {}
Group 0: 95
Groups: ()

~~~

Testing it with **re.findall** function:

~~~python
>>> findall('(?<=abc)[0-9]{0,}', 'abc1332abc90809KKKi8293\
8HUAEHA8098shjkabc999alskjd989KK9283abc898')

['1332', '90809', '999', '898']
~~~

Using the negation with **ConsumeNext** it is as follows:

~~~python
from crocs import *

cond = ConsumeNext('abc', 'fgh', neg=True)
cond.test()

~~~


Output:

~~~
Regex; (?<!abc)fgh
Input: zj'fgh
Group dict: {}
Group 0: fgh
Groups: ()

~~~



