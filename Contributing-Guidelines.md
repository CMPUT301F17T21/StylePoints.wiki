## Code style

https://source.android.com/source/code-style#java-style-rules

## Workflow

### Setting up local copy
1. In terminal, navigate to directory to store project. e.g., `~\documents\CMPUT301\`
1. Clone the repo: `git clone https://github.com/CMPUT301F17T21/StylePoints.git`
1. `cd StylePoints`
1. Doing `git remote -v` should produce: 
   - origin  https://github.com/CMPUT301F17T21/StylePoints.git (fetch)
   - origin  https://github.com/CMPUT301F17T21/StylePoints.git (push)
1. Open the `HabitTracker` folder in Android Studio, not the StylePoints folder

### Working on a new feature
1. Create a new branch on github
1. `git fetch`
1. `git checkout new-branch`
1. Work on changes, commiting to your branch
1. `git push` to upload changes to github
1. On github, make a pull request from `new-branch` to `master`
1. Select someone to review your code
1. Reviewer checks that code is correct, follows correct style, etc.
1. Fix problems (if any) found by the review, then merge to master