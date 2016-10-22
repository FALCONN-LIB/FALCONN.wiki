* Check-out a fresh copy of master
* Run `make run_all_cpp_tests` to run all the tests for the C++ part
* Run `make random_benchmark` followed by `./random_benchmark` to check that running times are sane
* Run `make python_package_install` within a fresh environment to check that the Python package builds and installs smoothly
* Go to `src/python/test` and run `py.test` in there
* Go to `src/python/benchmark` and run `python random_benchmark.py` to check that the Python running times are sane (for the linear scan performance, having NumPy being tied with a good BLAS implementation is crucial)
* 
* Create a release on GitHub
* Create a release on PyPi using [this link](http://peterdowns.com/posts/first-time-with-pypi.html)