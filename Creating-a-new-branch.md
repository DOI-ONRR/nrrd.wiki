Branches are where we make changes to a specific part of the website before committing the changes to dev. These are the steps you need to take to create and commit branches in Github before [preparing a pull request](https://github.com/ONRR/nrrd/wiki/How-to-prepare-and-review-pull-requests).

1. Open Github Desktop and set the current repository to the one you are updating.
![image](https://user-images.githubusercontent.com/115593715/210671384-2afbd008-9368-413c-a8ce-9d42d698b4ab.png)

2. Set the current branch to dev. 
3. Pull origin. You can do this by either hitting the Pull Origin button or clicking the down arrow next to Pull Origin. The button and the down arrow will only display if there are commits in dev that you don’t currently have on your machine. If there is anything available for you to click on that says pull origin – do it before proceeding.
4. Create a new branch in by opening the current branch menu and hitting ‘New branch.’ 
![image](https://user-images.githubusercontent.com/115593715/210671483-9b581087-cdfd-4a84-9209-ce46197c3ed8.png)
5. Enter a branch name into the text box that says ‘name’, then hit Create branch. Make sure your branch name is brief and explains what it’s for. The name is case sensitive and is what will go into the preview URL for the pull request.  
![image](https://user-images.githubusercontent.com/115593715/210671523-3ce4354c-0758-45e4-8281-3a9701370357.png)
6. With the new branch open in Github Desktop, open Atom on your machine. Go to File-Open Folder and Select the repository you are working with. 
![image](https://user-images.githubusercontent.com/115593715/210671548-4d9e7d57-87be-49b2-875d-e5f33dd4d362.png)
7. Make sure the lower left corner is set to your branch. It should show your branch name and if you have pulled origin before opened Atom, there should be no number or pulls listed. It should just say Fetch. If it shows something other than the branch you just created, click on the branch name and choose yours from the drop down. 
![image](https://user-images.githubusercontent.com/115593715/210671587-6cc24b93-e9d1-43e8-a778-46552f9ec8c6.png)
8. Make your changes in Atom and save.
9. Return to Github Desktop. Your changes will be listed on the left. Make sure that the boxes next to all your changes are checked. 
10. Enter the summary. No need to add a description, but make the summary detailed enough so that someone else looking at this commit knows what to look for. 
![image](https://user-images.githubusercontent.com/115593715/210671657-c02b3cf2-c150-4056-9b94-60b48130e067.png)
11. Hit the blue “Commit to [branch name]” button.
12. Now the Publish Branch button will display in Github. Use that to initiate creating a pull request and follow the instructions on the [How to prepare and review pull requests page.](https://github.com/ONRR/nrrd/wiki/How-to-prepare-and-review-pull-requests)
