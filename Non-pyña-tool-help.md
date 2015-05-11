# Non-pyña tool help

Using pyña could introduce you to a significant set of tools. Here are some pointers so that you know where to look for help with various aspects of what you're doing.

### Keeping your pyña installation up-to-date

* Change into your pyña directory and run `git pull`
* If there's a problem, I may have moved something to another package. If so, check the README.md file for the list of requirements, or look for a CHANGES.requirements file in the main directory.

### Making plots

We don't directly make any plots. You're probably using `matplotlib` for that, and should search for help based on that.

### Data structures

Very few data structures are our own; for the most part, everything is accessible using `pandas` data structures. Check the `pandas` documentation for details.