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