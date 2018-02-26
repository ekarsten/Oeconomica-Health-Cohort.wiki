Now you probably have a fairly good grasp of how to do a lot of things in R. Below are a running list of challenges for you to try out your skills. Have fun!

To make this more exciting: elegant solutions to any of these problems are redeemable for full-sized snickers bars (or an equivalent candy bar should your preferences preclude you from consuming chocolate or nuts).

## A CS Classic

Create a script in R which will create a database that has in one column the numbers 1 through 100 and in the second column "Fizz" if the number is a multiple of 3, "Buzz" if the number is a multiple of 5. If the number is a multiple of both 3 and 5, then the column should read "FizzBuzz." If the number meets none of the above conditions, simply return the number itself in the second column. There are many ways to do this, so try to do it in the most efficient and elegant way possible.

Also consider how scalability of your solution: is it easy for you to make it work for the numbers 1 through 1,000,000? What about if I wanted to make it display "Fuzz" for multiples of 7 (and the associated compound words for multiples of 7 and 3 as well as of 5 and 7)? You quickly see how your first approach to this problem may not end up being the most elegant.

## A mini Research Project

Download the IPUMS ACS survey data for 2000 through 2010. Perform appropriate data cleaning steps. Produce figures plotting employment over time by state broken down by race. Talk about an interesting trend and perform a statistical test to estimate the significance and magnitude of this trend in more precise terms.

## A Pig Latin Challenge

Write a function that takes in any string, for example "the dog goes moo" and returns that phrase in pig latin. [Pig Latin Rules Found Here](http://web.ics.purdue.edu/~morelanj/RAO/prepare2.html) The above phrase would become: "ethay ogday oesgay oomay." This can get quite messy because the phrase can be any number of words long. My hint for approaching this problem is to have part of your function turn the phrase into a dataframe.

To make it more fun: here are some scalability challenges: What if I gave you a whole bunch of phrases, how would your function handle them? What about if I wanted to change the rules of pig latin? What if I wanted to translate every other word into pig latin? What if I only wanted words ending in consonants to be translated into pig latin? Can you make your code follow standard english rules for capitalization in the output?