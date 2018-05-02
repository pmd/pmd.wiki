# Automated regression tests against real-world projects(GSoC 2018)
## Timeline
### First coding period (May 15, 2018 - June 15, 2018)
* End-of-period goal: Refactoring the [script](https://github.com/djydewang/pmd-regression-tester/blob/master/run.rb) to a gem + getting the original html diff report
* Deliverables: A flexible and easily extensible code organization structure + original html diff report
* Details
  * Week1: Refactoring the [script](https://github.com/djydewang/pmd-regression-tester/blob/master/run.rb) with the gem structure
  * Week2: Adding test cases for every module + Executing system commands more securely( Now I'm just using the backquote in ruby to execute the command )
  * Week3: Adding the ability to upload and download the baseline
  * Week4: Finishing the _mode_ option of the tool + the test cases for the _mode_ option

### Second coding period (June 16, 2018 - July 13, 2018)
* End-of-period goal: Polishing the diff report and generating configuration dynamically
* Deliverables: The polished diff report + The module to generate configuration dynamically
* Details
  * Week1: Adding more details to the diff report e.g. the time spent executing PMD on each project, timestamp and information about base and patch
  * Week2: Generating xref files for the diff report + the test cases for report details module
  * Week3 & Week$: Parsing the changes in PMD + generating configuration dynamically
                    Some complex parsing may be skipped if time is short.