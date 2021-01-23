# How to read the codebase?

<p align="justify">This is going to be a short one. So, let's understand how to read the codebase. The best way to get started reading the codebase is to follow the following order:-</p>

1. <a href="https://github.com/cimplec/sim-c/blob/master/simc/simc.py">simc/simc.py</a>
2. <a href="https://github.com/cimplec/sim-c/blob/master/simc/lexical_analyzer.py">simc/lexical_analyzer.py</a>
1. <a href="https://github.com/cimplec/sim-c/blob/master/simc/parser/simc_parser.py">simc/parser/simc_parser.py</a>
4. <a href="https://github.com/cimplec/sim-c/blob/master/simc/compiler.py">compiler.py</a>

<p align="justify">The first file is the entry point of simC compiler, this is where all the core and helper components are instantiated and interacted with. Files from 2 till 4 contain the code of the core components of simC along with usage of the helper components.</p>

<p align="justify">You will find other files in simc/parser directory, and you can for most part ignore these files, as these contain separate parsing functions for the different features of simC. When starting to work on an issue you can go through the relevant parser file, other than that the simc_parser.py should give an idea of how the parser works in general.</p>

<p align="justify">We have tried to make the code as readable as possible, with descriptive comments wherever necessary. If you believe any part of the codebase could be made more readable then do open a feature issue :)</p>