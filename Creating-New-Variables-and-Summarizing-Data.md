# Downloading Data

We will be using NHIS survey data from IPUMS. See the previous tutorial for how to cite and download it.

# Step 1

Open up the Rstudio shell and run a quick `git pull` to pull down the latest code from our GitHub

Now you want to merge new code from the master branch into the branch where we are working on code. Simply run `git merge master -m"some comment about what you are mergeing"` to bring the latest code from the master branch into your branch.

If there are conflicts and you can't do it automatically, then type `git status` which will tell you all the files that are having trouble. Go into Rstudio and open each of the files that are listed as having trouble. Look for parts of the code with `>>>>>>`, `======`, and `<<<<<<` these indicate places where there are merge conflicts that need to be sorted about between your branch and the master. Tidy those things up, then save each of those files, then go to the Rstudio shell and run `git add .` now run `git status` to make sure everything is happy. Now you can run `git commit -m "merging new code into my branch"` to commit the changes you made and you should be good to move forward with your day.

# Step 2

Now open up the lesson 4 R file that you just merged into your branch and run the code in it to understand what it does. Follow the commented instructions for places where you should be writing your own code.

# Step 3

There are basically two goals for today: the first is to learn how add new variables to each row of the dataset, the second is to learn how to create new tables by summarizing variables.