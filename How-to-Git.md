### To Make a Feature

* Make sure your local master is up to date
```
git checkout master
git pull
```

* Create a new branch for your feature
```
git checkout -b <username>/<feature>
```

* Write some code and commit it 
```
git add <files>
git commit -m "made some new code lolz"
```

* Repeat previous step until the feature is done

* Push commits from your branch to origin (github)
```
git push origin HEAD
``` 

* Go to the GitHub UI and notice the yellow "new branch" thing. Click "Make Pull Request"

* Ppl review your awesome new code. Sometimes you'll have to make changes when your colleagues suggest them. This basically means repeating the committing + pushing steps.

* Once everyone agrees your feature is dope, Click "Merge" in the Github PR page. Then delete the branch from there

* Back in the terminal, leave the branch and pull the merged master
```
git checkout master
git pull
```

### Tips
* At any point, you can use `git status` to see changes and staged changes.  
* Before you've added files with `git add` you can use `git diff` to see the changes between the state of the repo now and the last commit
* If you accidentally `git add` some things you don't want, you can `git reset` to un-add them
* If you accidentally commit things you don't want, you can `git reset --hard HEAD~` to remove the last commit

### Oh no, I accidentally committed to master instead making a new feature branch!
```
git checkout -b <username>/<feature>
git checkout master
git reset --hard HEAD~N (N is the number of commits you added to master)
```

### Oh no, everything is fucked!
This is basically the nuclear option:
```
cd .. (get out of the repo)
rm -rf <repo name>
git clone <repo url>
```