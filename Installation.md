# Installation

## As a user

<p align="justify">If you are a user then follow these steps to install the latest version of simC:-</p>

1. Install using pip and simC repository's GitHub link:-
```bash
user@programmer~:$ pip install git+https://github.com/cimplec/sim-c
```

<p align="justify">simC will soon be published as a package in pypi.</p>

## As a developer

<p align="justify">If you want to contribute to the simC compiler, then the following steps are for you to install a dev version of simC:-</p>

1. <p align="justify">Clone the repository:-</p>

```bash
user@programmer~:$ git clone https://github.com/cimplec/sim-c
```

2. <p align="justify">Navigate inside sim-c directory:-</p>

```bash
user@programmer~:$ cd sim-c
```

3. <p align="justify">Install simC in editable (dev) mode:-</p>

```bash
user@programmer~:$ pip install -e .
```

4. <p align="justify">Since you will be making changes to the compiler, you need to run the tests to make sure your change does not break any existing feature, you can install simC's test suite:-</p>

```bash
user@programmer~:$ pip install git+https://github.com/cimplec/test-suite
```

<p align="justify">We will be publishing the test suite to pypi soon.</p>