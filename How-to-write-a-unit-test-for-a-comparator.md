This is a small print of how to  write a unit test for a comparator and what we have to consider.

Before we write a unit test we have to know what the expected result should look like.

Point to consider:

- null check
- test case of the compare of equal objects should return 0
- test case smaller object should return a value smaller then 0 ( returnValue < 0)
- test case bigger object should return a value greater then 0 ( returnValue > 0);
- test the sort order if it is as expected with a list

This should give a test code coverage of 100% for a comparator
