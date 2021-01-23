# Running tests

<p align="justify">Tests make sure that your change to the compiler does not break any existing functionality, so make sure you run the tests before submitting a PR (if you don't know what this means then be patient, it will be mentioned in a later page).</p>

<p align="justify">To follow the below commands, you need to have simC's test-suite installed, if you don't then install it using the directions given in <a href="https://github.com/cimplec/sim-c/wiki/Installation">Installation</a>.</p>

<p align="justify">The following steps can be followed to run the tests:-</p>

1. Run all tests:-

```bash
user@programmer~:$ simc-test
```

2. Run only unittests:-

```bash
user@programmer~:$ simc-test --unit
```

3. Run only codetests:-

```bash
user@programmer~:$ simc-test --code
```

<p align="justify">In some cases tests might fail as there have been changes either in implementation of the core components or updates in simC's syntax, and only in that case should you raise an issue in <a href="https://github.com/cimplec/test-suite/issues">simC test-suite issues</a>. Before submitting an issue there, please make sure whether the tests are failing due to error in your code or not.</p>