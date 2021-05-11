Here is a quick breakdown of how to contribute to the project as a project member:


* Choose an issue to work on from the issues page.


* Add yourself as an assignee to that issue.


* If you haven't yet cloned the repository, run the following commands:
```bash
git clone git@github.com:hansbecc/geo_cem.git
```

* Create a new local branch to work on. It is strongly recommended that you do NOT commit to the local master branch
```bash
# For example, if you're going to work on issue #4, create a branch named issues/i4
git checkout -b issues/i4
```

* Repeat the next steps as many times as needed:

   * Do your work.
   * Implement tests for your work.
   * Make sure it works.
   * Code review your own code.
   * Commit (follow basic and commonly used commit guidelines)



* (Optional) Configure SSH keys to push to Github without entering your username and password.


* Push your code to a matching remote branch:

```bash
# This command assumes the github remote is called "main".
git push main issues/i4:issues/i4
```

* Create a Merge Request using the Github


* Wait for code review on your patch.


* Repeat the next steps as many times as needed:

* Fix your patch according to the code review.
* Commit
* Push



Wait for your patch to be merged on master by the project maintainer.