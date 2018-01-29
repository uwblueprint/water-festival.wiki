Here's how you start contributing to the code base.

e.g. You want to work on ticket 001-Make Title Blue
1. Clone this repo on your local machine: `git clone https://github.com/uwblueprint/water-festival.git`
2. Create a separate branch off master for you to work on without interfering with the main master branch: `git checkout -b 001-make-title-blue`
   - The branch naming convention will be the ticket number followed by `-` and the ticket name in lower case with spaces replaced with `-`
3. Work on your code.
4. Once done, update your branch by pulling from master: `git pull --rebase`
5. Fix any merge conflicts.
6. Run `npm run lint` to ensure that you're adhering to the style guide.
7. Once ensured that app is still working after pulling, create a new pull request (PR) [here](https://github.com/uwblueprint/water-festival/pulls)
8. Go through your changed code and make sure only the files you want to change are in the PR.
9. Assign reviewers to help review your code.
10. Once > 2 reviewers have approved your PR, your ticket can be merged in to master.