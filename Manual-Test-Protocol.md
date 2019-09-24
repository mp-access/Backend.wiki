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
- Check if isDirty modal works on all exercises
- Check if using all attempts leads to not be able to submit again

### Click on expired assignment
- No exercise should be submittable
- For coding exercises it should still be possible to do test runs

### Click on open exercise
- It should be possible to submit
- Check that points are given
- Check max scores corresponds to configuration

#### Code & CodeSnippet exercises
- test 'test run'
- test submission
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
- test no selection
- test 1 selection
- test 2 selection
- test 3 selection
- test all selection

