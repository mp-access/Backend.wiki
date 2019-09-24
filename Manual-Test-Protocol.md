On DO instance with both users:
- student@test.uzh.ch
- assistant@test.uzh.ch

### Login
There should be a single course -> https://github.com/mp-access/Mock-Course

### Click on 'Take course'
Can view the overview of assignments
- As `student@test.uzh.ch` can see 2 assignments:
    - 1 expired
    - 1 still open
- As `assistant@test.uzh.ch` can see 3 assignments:
    - 1 expired
    - 1 still open
    - 1 not published

## Exercises
- Check if `isDirty` modal works on all exercises
- Check if using all attempts leads to not be able to submit again
    - Last attempt should show a warning dialog

### Click on expired assignment
- No exercise should be submittable
- For coding exercises it should still be possible to do test runs

### Click on open exercise
- It should be possible to submit
- Check that points are given
- Check max scores corresponds to configuration

#### Code & CodeSnippet exercises
- test `Test & Run`
- test `Submit`
    - For submissions should receive points

#### Text exercises
- test empty string
- test wrong answer
- test right answer

#### Single choice exercises
- test no selection
- test wrong answer
- test right answer

#### Multiple choice exercises
- test no option
- test *first* option
- test 1 option
- test 2 options
- test 3 options
- test all selection
- test correct answer

### Export
As `assistant@test.uzh.ch` check if can export results from assignments overview.
Check that results are correct.
- User `dont-use-user-results-export@test.uzh.ch` should have no submissions -> check that there is any entry for each assignment and scores are `0`

As `student@test.uzh.ch` check that export button is not visible.