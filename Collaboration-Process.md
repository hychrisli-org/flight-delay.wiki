### Setup 

Parent Repo: https://github.com/hychrisli-org/flight-delay

#### Fork (create your own repo copy)

Open master Repo and click fork on top right

https://help.github.com/articles/fork-a-repo/

#### git clone 
Clone the fork to local ( NOT the parent repo )  


https://help.github.com/articles/cloning-a-repository/

if clone by https, you will get password prompt every time you push commits from local to GitHub. So SSH recommended 
1. https://stackoverflow.com/questions/8588768/git-push-username-password-how-to-avoid
2. https://help.github.com/articles/connecting-to-github-with-ssh/


#### (Optional) create branches in your fork
https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/


### Collaboration
#### Merge commits from your fork to parent repo
You will develop within your fork first, and then open a pull request to merge your code to parent repo
https://help.github.com/articles/creating-a-pull-request/

#### Sync with the master branch of the parent repo
Setup the upstream, so when your for is out of sync, you can update your fork easily
https://help.github.com/articles/syncing-a-fork/
    setup: git remote add upstream git@github.com:hychrisli-org/Dish-Order-System.git
 (or https://github.com/hychrisli-org/Dish-Order-System.git)

#### Add Reviewers to your Pull Request
Add reviewers every time you open a pull request. So we all get notified.
https://github.com/blog/2291-introducing-review-requests
