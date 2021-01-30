# GSoC'21 Projects List

Welcome to the projects page for GSoC 2021.

<strong>Note</strong>:- You can propose your project idea too.

## Important Links

1. <a href="https://cimplec/github.io/docs">Official documentation</a>
2. <a href="https://github.com/cimplec/sim-c/wiki/">simC wiki</a>
3. <a href="https://forms.gle/fE1Wv9qS1ySbokvy6">Request to join simC slack worspace</a>

## Projects

### 1. simC Web Compiler

<p align="justify">You might have used (or heard of) online compilers/interpreters like <a href="https://repl.it">repl.it</a> and <a href="https://www.onlinegdb.com">online gdb</a>. These provide compilers or interpreters for various programming languages as a web application, so that users do not have to install anything on their local machine.</p>

<p align="justify">Though installing simC is quite easy - 'pip install simc', but it requires one to have python installed in their system. This is the primary motivation to create a web compiler for simC.</p>

#### Existing solution

<p align="justify">We have a very simple web compiler for simC ready and hosted in Heroku.</p>

- <a href="https://github.com/cimplec/text-editor">Web compiler source code</a>
- <a href="https://simc-editor.herokuapp.com">Hosted web compiler</a>

<p align="justify">This basic web app uses HTML, CSS, JS and jQuery as front end and Flask as backend. This simply takes the user's source code from a &lt;textarea&gt; element and this code is passed using an AJAX request to the Flask backend, which runs the simC compiler and compiles the code, and returns the C code in the AJAX request as a response.</p>

#### What we are looking for in the new version

1. A better front end (based on Vue.js or React.js - you can choose either technology, whichever you are most comfortable with).
2. Replace Flask backend with a Node.js backend.
3. Introduce MongoDB as a database.
4. Allow users to create accounts and share their codes with one another.
5. Save user's code in AWS S3 (URI can be saved in DB), so that he/she can come back to their old code.
6. Create an admin portal, that shows a simple dashboard of weekly user signup and code compiler. This will also contain information about the current version of simC installed in the web compiler, and the option to upgrade to later versions of simC.

<strong>Note</strong>: You are free to add more ideas to this list if you believe it can increase the usability of the web compiler.

<strong>Mentors</strong>: <a href="https://github.com/dhairyaj">Dhairya Jain</a>, <a href="https://github.com/Farhad1234">Farhad Bharucha</a>

### 2. simC Optimizer and Garbage Collector

<p align="justify">If you have a high-level idea of what simC is (if you don't have, then I would suggest getting to know simC a bit in the <a href="https://github.com/cimplec/sim-c/wiki">wiki</a>), you might be wondering where exactly does an optimizer fit in. simC does not run the user's code, then what might be the use of this optimizer? Is this referring to the optimization of simC compiler's code?</p>

<p align="justify">Well, this optimizer is for the code generation stage - the compilation to C code. The code that is generated currently is simply what the user writes, and that will run pretty fast as the final code is C code, but we believe that generating more optimized code will result in even faster C code.</p>

#### What optimizations can be done?

1. Eliminating functions, variables, structures that are defined but never used.
2. Unrolling loops 
3. Evaluating constant expressions ahead of compilation.
4. Making function inline if the number of calls is lower (only one or two calls to the function).

<strong>Note</strong>: You are free to add more ideas to this list if you believe it can potentially speed up the resulting C code.

#### Resources

These are some resources to read more about the code optimization problem in compilers:-

1. <a href="https://www.geeksforgeeks.org/code-optimization-in-compiler-design/">GeeksForGeeks - Code Optimization in Compiler Design</a>
2. <a href="https://www.tutorialspoint.com/compiler_design/compiler_design_code_optimization.htm">TutorialsPoint - Compiler Design - Code Optimization</a>
3. <a href="https://www.sciencedirect.com/topics/computer-science/code-optimization">Paper - Code Optimization</a>

<strong>Mentors</strong>: <a href="https://github.com/ShashankPandey152">Shashank Pandey</a>, <a href="https://github.com/frankhart2018">Siddhartha Dhar Choudhury</a>

## Final Words

We would like to reiterate that choosing one out of these two projects is not mandatory and we welcome your project ideas. The following points are required in your project idea:-

1. Overview of the idea.
2. How does it improve simC?
3. How do you plan to implement the project?
4. Tech stack.
5. Any resource that might help us to understand the intricacies of the project idea.
