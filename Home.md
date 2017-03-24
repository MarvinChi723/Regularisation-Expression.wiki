# Regular Expression

## Definition: A sequence of characters that define a search pattern. This pattern is then used by string searching algorithms for "find" or "find and replace" operations on strings.

## 1. What is it?
 regex: a regular expression is a pattern describing a certain amount of text.

## 2. Why is it?
* Very powerful and quite cryptic
* Fun once you understand them
* Regular expressions are a language unto themselves
* A language of "marker characters" - programming with characters
* It is kind of an "old school" language - compact

## 3. How to use it?
### Regular Expression Quick Guide:
* ^        Matches the beginning of a line
* $        Matches the end of the line
* .        Matches any character
* \s       Matches whitespace
* \S       Matches any non-whitespace character
* *        Repeats a character zero or more times
* *?       Repeats a character zero or more times (non-greedy)
* +        Repeats a chracter one or more times
* +?       Repeats a character one or more times (non-greedy)
* [aeiou]  Matches a single character in the listed set
* [^XYZ]   Matches a single character not in the listed set
* [a-z0-9] The set of characters can include a range
* (        Indicates where string extraction is to start
* )        Indicates where string extraction is to end

 [Cheat Sheet for python](https://www.debuggex.com/cheatsheet/regex/python)
