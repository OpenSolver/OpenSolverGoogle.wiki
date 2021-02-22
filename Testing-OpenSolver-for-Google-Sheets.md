To run available tests for OpenSolver for Google Sheets, navigate to the Apps Script project for OpenSolver [here.](https://script.google.com/d/1WbF0M_2wg5k5d1Mf3XjAkIPM7K_MyP4UQB9it6n3geFiDaptoiylYfOb/edit)

Open the file `testRunner.gs` and click on the 'run' button. This causes the tests to run in the background - no dialogs should appear.
To view the test output, go to the top left-hand menu and click on `Menu > Logs`. This should open the outputs for these tests and ought to look like this:

![](http://opensolver.org/opensolverwordpress2/wp-content/uploads/2021/02/testoutputsSheets.png)

As of commit [7a9b28b](https://github.com/OpenSolver/OpenSolverGoogle/commit/7a9b28b9fa9243e909e63edd44a109960819652c) tests 3 and 57 should fail - these tests were created expecting `==` as the symbol for an equality constraint - however, this has since been updated to `=`. Thus, the failure of these two tests related to `==` is acceptable.

You can read [here](https://github.com/huan/gast#gast---google-apps-script-testing-framework) more information about the framework used to test OpenSolver for Google Sheets. 