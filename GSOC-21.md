# GSoC'21 Projects List

Welcome to the projects page for GSoC 2021.

<strong>Note</strong>:- You can propose your project idea too.

## Important Links

1. <a href="https://cimplec/github.io/docs">Official documentation</a>
2. <a href="https://github.com/cimplec/sim-c/wiki/">simC wiki</a>
3. <a href="https://forms.gle/fE1Wv9qS1ySbokvy6">Request to join simC slack worspace</a>

## Projects

### simC Web Compiler

<p align="justify">You might have used (or heard of) online compilers/interpreters like <a href="https://repl.it">repl.it</a> and <a href="https://www.onlinegdb.com">online gdb</a>. These provide compilers or interpreters for various programming languages as a web application, so that users do not have to install anything on their local machine.</p>

<p align="justify">Though installing simC is quite easy - 'pip install simc', but it requires one to have python installed in their system. This is the primary motivation to create a web compiler for simC.</p>

### Existing solution

<p align="justify">We have a very simple web compiler for simC ready and hosted in <a href="https://heroku.com">Heroku</a>.</p>

- <a href="https://github.com/cimplec/text-editor">Web compiler source code</a>
- <a href="https://simc-editor.herokuapp.com">Hosted web compiler</a>

<p align="justify">This basic web app uses HTML, CSS, JS and jQuery as front end and Flask as backend. This simply takes user's source code from a &lt;textarea&gt; element and this code is passed using an AJAX request to the Flask backend, which runs the simC compiler and compiles the code and returns the C code in the AJAX request as a response.</p>

### What we are looking for in the new version

1. A better front end (based on Vue.js or React.js - you can choose either technology, whichever you are most comfortable with).
2. Replace Flask backend to a Node.js backend.
3. Introduce MongoDB as a database.
4. Allow users to create account and share their code with one another.
5. Save user's code in AWS S3 (URI can be saved in DB), so that he/she can come back to their old code.
6. Create an admin portal, that shows a simple dashboard of weekly user signup and code compiler. This will also contain information about the current version of simC installed in the web compiler, and option to upgrade to later versions of simC.

<strong>Mentor</strong>: <a href="https://github.com/dhairyaj">Dhairya Jain</a>