Git Workflow Guide For Team Reciprocity

Each task should be broken down into the smallest piece possible and assigned as a separate issue.
If the task belongs to the MVP the issue will consistently begin with the letter M.   
If it is a stretch goal it will consistently begin with the letter S. Stretch goals should NOT be broken down to smaller issues until the MVP goals are finished.

Each of the goals will be assigned a number following the capital designator (e.g., "M12".    
If it turns out the issue is too big it will be broken down into smaller issues referencing the original issue.

With four team members, major issues will be assigned to one pair to work on together. Pairs can switch as issues are completed as convenient.

The whole team will be having a minimum of 2 big group meetings per day to discuss plans, roadblocks, concerns, and achievements.  Once in the morning and once at end of day we have a collective, controlled merge. 

Branch system Master>Development>Issue branches.


Git Flow:

1) Select an issue form the git issue list and assign it to yourself.   
2) git checkout -b M#  (branch name will be the same as issue name)
3) Begin work.  When something is working: Add and commit.
4) When an issue is complete ACP
5) Create a pull request. (NO ONE SHOULD MERGE THEIR OWN BRANCH)  
6) Repeat steps 1-5 until group has 5 total pull requests.

Teams will commit what they have and begin merging standing pull requests to the development branch as a group.   All merge conflicts will be handled with the person who is merging the branch and the person who wrote the code.  The person who merges will close the closed issues.   At the afternoon switch  or any meetings we will discuss issue assessment and the status of the project.  

The group will pull the new development branch and begin with issues again off of a clean base.


If there ends up being a divergent head situation with someone we will fire bomb their repository and pull down fresh.  