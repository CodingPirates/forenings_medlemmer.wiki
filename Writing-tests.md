# Writing tests: 
The system supports both unit tests and functional tests through selenium. 

## Unit tests
They are located in the root of the [test folder][unit_tests]. 
The unit tests should cover all model functions with both negative and positive tests. 
To populate the test database you can either create the data manually in the setUp function 
or you can use the [factories][factories] to create data. 
Be aware that the factories do not live up to real world constraints, for instance a parent can be 
older than their child 

For examples of unit tests see 
* [Test_dump_data][test_dump_data] uses factories. 
* [Test_model_address][test_model_address] creates data inline. 


## Functional tests
Functional tests are located in a [subfolder in the test directory][functional_tests]. 
Start your functional test with a doctoring that outlines the flow of the tests. 
Use inline comments to describe the individual steps. 
Each test should end with writing a screenshot to disk, they make it easier to debug regressions. 

You can use [test_create_family][test_create_family] as an example. 

[test_create_family]: https://github.com/CodingPirates/forenings_medlemmer/blob/master/members/tests/test_functional/test_create_family.py
[functional_tests]: https://github.com/CodingPirates/forenings_medlemmer/tree/master/members/tests/test_functional
[test_model_address]: https://github.com/CodingPirates/forenings_medlemmer/blob/master/members/tests/test_model_address.py
[test_dump_data]: https://github.com/CodingPirates/forenings_medlemmer/blob/master/members/tests/test_dump_data.py
[unit_tests]: https://github.com/CodingPirates/forenings_medlemmer/tree/master/members/tests
[factories]: https://github.com/CodingPirates/forenings_medlemmer/blob/master/members/tests/factories.py