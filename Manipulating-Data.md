# Downloading Data

We will be using survey data from IPUMS. It is in the cohort's google drive folder entitled "tutiorial_health_data.csv"

If you want to see all of the available variables I could have downloaded about health, click [this link.](https://nhis.ipums.org/nhis-action/variables/group) When we use this data in research. We are required to cite it as explained at [this link.](https://nhis.ipums.org/nhis/citation.shtml)

# Step 1

Download the data to your computer from our google drive to some folder other than the "Oeconomica-Health-Cohort" file that our code lives in. Data files tend to be large, so we can't sync them up and down using GitHub.

Once the data is downloaded, go into Rstudio and create a new R file called "data.R" in the "Oeconomica-Health-Cohort" file folder on your computer that was created when you created the R project for our cohort in the last tutorial. You just want to put the following single line of code in this file telling R where to look for your data:

`ddir <- "C:/Users/erict/OneDrive/School Life/Oeconomica - Health Cohort"`

Clearly, your version of this will be different from mine because your file structure is differnt

# Step 2

Open up the Rstudio shell and run a quick `git pull` to pull down the latest code from our GitHub

Open the lesson 3 manipulating data file and follow along in there

To run code, simply highlight it with your cursor and click command and enter or control and enter depending on if you are on a mac or a PC. Code that starts with a '#' symbol is a comment, so R will not attempt to run it, this is just a mechanism for letting collaborators know what a particular bit of code is meant to do.

# Step 3

There are basically three goals for today: the first is to learn how to select subsets of the data, the second is to learn how to recode variables, the third is to learn how to compute some summary statistics in simple ways and then in more complex ways