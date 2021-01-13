### Adding a New Test

To create a new framework you can start the new test initialization wizard with the command:

```
tfb --new
```

This will walk you through the scaffolding process. You will still need to follow the steps in [Additional Information](#additional-information) below.

### Adding a New Test Without the Installation Wizard

When adding a new framework or new test to an existing framework, please follow 
these steps:

* Add/Update a [test docker file](./Codebase-Framework-Files#test-docker-file).
* Add/Update a [benchmark_config.json](./Codebase-Framework-Files#test-docker-file#benchmark-config-file).
* Implement at least one [test](https://github.com/TechEmpower/FrameworkBenchmarks/wiki/Project-Information-Framework-Tests-Overview#test-types) 
(we'd be even happier with six completed tests). When creating a database test, 
use the table/collection `hello_world`. Our database setup scripts are stored 
inside the `config/` folder if you need to see the database schema.
* Add/Update a [README](./Development-Readme-Formats#language-readmes) for your 
framework.
* Add/Update a [README](./Development-Readme-Formats#framework-readmes) for your
language.

### Additional Information

* Make sure that *any* packages/dependencies you are using or any git source repositories you are pulling in are locked down to specific version numbers or releases.
* [Test your framework](./Development-Testing-and-Debugging) appropriately.
    * Ensure the framework tests implemented pass in your local environment.
    * GitHub Actions will test the framework when a pull request is opened. _Tip: Use your own [GitHub Actions](https://github.com/TechEmpower/FrameworkBenchmarks/actions) queue and know the outcome of the tests before you submit a merge request. See [GitHub Actions Tips and Tricks](https://github.com/TechEmpower/FrameworkBenchmarks/wiki/Project-Information-GitHub-Actions#tricks-and-tips-for-github-actions) for more details._
* When all tests are passing, submit a pull request following the 
[pull request procedure](./Development-Contributing-Guide#github-pull-request-procedure).

### Tuning By Environment

Our official round results come from two different [environments](./Project-Information-Environment). If you'd like to
tune your tests based on those environments, you can make use of the `BENCHMARK_ENV` environment variable. To do that,
add the following line to your test's dockerfile:

```
ARG BENCHMARK_ENV
```

Then you'll have access to the `$BENCHMARK_ENV` variable throughout your dockerfile and scripts. See the [environments](./Project-Information-Environment)
section for the values of that variable on each environment.

To change this value during local testing, use the `--results-environment` flag.

Example:

```
tfb --test gemini --results-environment Local
```
