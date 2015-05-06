# Developer Guide

## Development Environment

The following list contains recommendations for a convenient DDS development environment: 

- POSIX oriented operating system (Mac OS X, Linux, ...)
- git
- Scala
- SBT
- Intellij + Scala plugin
- Chrome (especially the developer tools)  
- Python + jsbeautifier (in case you want to automatically format your JavaScript code)

You do not have to use the stuff mentioned there but then things might not be as smooth as they could be :suspect:.

## Development Cycle

1. Grab an issue (talk to @FRosner for suggestions)
2. Create an issue branch (`git checkout -b issue/<issueNo>`)
3. Develop your feature there
4. Rebase against master often (you can push a new branch for each rebase, e.g. issue/1337-2, issue/1337-3 etc.)
5. Once you are done, drop a message in the issue mentioning @FRosner and requesting a review (maybe create a pull request as well)
6. React to the reviewer comments and go back to 3. if needed
7. Wait for the branch to be merged