# Introduction
This guide steps-through how you can version-control SQL code within the Git and Azure DevOps technology stack.

Through using Visual Studio, you will be able to employ the same method of version-controlling R code, but with SQL code instead.

This guide is a work in progress. Any suggestions or questions can be raised to [Avision Ho](mailto:a_vision@hotmail.co.uk).

[[_TOC_]]

# Can I use Git Bash?
Note, the integrated Git version-control functionality within Visual Studio is not as comprehensive as Git.
*e.g. cannot `git stash` your changes for instances where you have accidentally made changes directly on the `master` branch*

You may prefer to use Git Bash to utilise the full version-control functionality as such. To do so, follow the instructions provided in this [link](http://nickberardi.com/adding-git-command-line-to-visual-studio/) together Git Bash working with Visual Studio.

***

# Step-by-Step Guide
This guide assumes a working knowledge of the version-control system, [Git](https://git-scm.com/) and this [Git style guide](https://github.com/avisionh/Preference-Allocation/wiki/Git-Guidelines).

## Setting up the project
1. Open up Visual Studio.

1. On the **Tabular Model/Solution Explorer/Team Explorer/Class View** pane to the right of the window, choose the **Team Explorer** tab and select the `Manage Connections` green plug icon at the top of the pane. (*See Figure 1*)  
![Image001.jpg](/.attachments/Image001-cba7a8bf-928f-4fbd-a277-b5dea6da3234.jpg)
**Figure 1**

1. In the `Local Git Repositories (1)` section, click on `Clone` (*Figure 1*) and enter the URL to the repository that you wish to clone. Also enter the folder location where you wish to store the SQL objects. (*Figure 2*)
 ![Image002.jpg](/.attachments/Image002-9c8218ba-f3b0-48db-94fd-db4b7d0268f5.jpg)
**Figure 2**

## Basing your database objects for version-control
1. Click on `Tools -> SQL Server -> New Schema Comparison...`. This opens a *SqlSchemaCompare* tab. Choose a `Source`and enter the relevant details to choose the `[MA_AM_S_DEV]` database. 

1. Choose a `Target` by clicking the right  and choose the name of the `.sln` project you want to track changes to. 
    - In this instance, we are choosing the `FARA.sln` project.

1. In the top-left of the *SqlSchemaCompare* tab, click `Compare` to contrast the SQL objects in **[MA_AM_S_DEV]** against the SQL files in your project.
    - Expect to see all your database objects being highlighted. This is normal.

1. Click `Update` to transfer the database objects to your project files.

1. Click on the `Home` white house icon at the top of **Team Explorer** pane, and select `Changes` to `git commit` your changes. Enter your commit message in the text box at the top of the pane and click `Commit`.

## Version-controlling SQL code
1. Once you have cloned the relevant repository for the SQL code, click the `Home` white house icon at the top of the pane. This then takes you to the main area which you will use to access most **git** functionality such as `git fetch`, `git pull`, `git checkout -b <branch_name>`, `git add <file_name>`, `git commit -m "<message>` and `git push -u origin <branch_name>`. (*Figure 3*)
 ![Image003.jpg](/.attachments/Image003-82f10f36-3991-47dd-87a0-d2c8c898b68e.jpg)
**Figure 3**

1. Double-click the `<file_name>.sln` file to open the project that you cloned from. (*Figure 3*) This takes you to the **Solution Explorer** tab within this pane where you can see all the SQL objects within the project you just cloned from.

1. As you wish to make a change to the SQL code, you will need to create a new branch. Thus, return to the **Team Explorer** tab and on the `Project` section, click on `Branches`. (*Figure 3*)

1. Right-click the `master` branch, and select the `New Local Branch From...` option to create a new branch off of `master`. (*Figure 4*)
 ![Image004.jpg](/.attachments/Image004-57e3d00e-d044-4da9-82b0-45e32cf2ede2.jpg)
**Figure 4**

1. Open **SQL Server Management Studio**, access the `[<dev_database>]` database and make the change to the relevant SQL object you wish to change. 
    - *In this instance, we are adding a comment to the [Temp].[vw_RandomSampleSeed] View (Figure 5*)
 ![Image005.jpg](/.attachments/Image005-fce871e4-7480-4eaf-a60c-2d9f460ec7df.jpg)
**Figure 5**

1. Dip into **Visual Studio** again, and at the top of the window, click on `Tools -> SQL Server -> New Schema Comparison...`. This opens a *SqlSchemaCompare* tab. Choose a `Source`(*Figure 6, pink box*) and enter the relevant details to choose the `[<dev_database>]` database. 
 ![Image006.jpg](/.attachments/Image006-eb9862be-8167-40a4-ac72-6e705566acd5.jpg)
**Figure 6**

1. Choose a `Target` by clicking the right (*Figure 6, pink box*) and choose the name of the `.sln` project you want to track changes to. 
    - In this instance, we are choosing the `<file_name>.sln` project.

1. In the top-left of the *SqlSchemaCompare* tab, click `Compare` (*Figure 6, pink box*) to contrast the SQL objects in **[<dev_database>]** against the SQL files in your project.
    - Here, we see that there is one file with changes, and the changes we made earlier (adding comments) are helpfully highlighted in yellow and red across the respective sub-windows that displays code in the left and right-hand sides.

1. Check that you are happy with the changes you made in **[<dev_database>]** are pulling through into Visual Studio correctly, and then `Update` (*Figure 6, green box*) your project files with the changes you made in **[<dev_database>]**.

1. Click on the `Home` white house icon at the top of **Team Explorer** pane, and select `Changes` to `git commit` your changes. (*Figure 3*) Enter your commit message in the text box at the top of the pane and click `Commit`. (*Figure 7*)
 ![Image007.jpg](/.attachments/Image007-f8d04c61-a97c-412e-99c9-76e5ce597842.jpg)
**Figure 7**

## Working collaboratively on Azure DevOps
1. Following on from earlier, click on the `Home` white house icon at the top of **Team Explorer** pane, and select `Sync` to `git push -u` your changes. (*Figure 3*) Under `Outgoing Commits (1)` click on `Push` to transfer the changes you made locally on your project files to the server/`remote`. (*Figure 8*)
    - Note that if this is the first time you are *pushing* your local project files to the server/`remote`, you will have the `Push` option greyed out and have a `Publish` option available to click. **Click this**. This is because we need to push the changes upstream to the server/`remote` by first establishing a connection to it from your local branch. `Publish` does this, whereas `Push` does not.
 ![Image008.jpg](/.attachments/Image008-febc4c81-6ca8-450a-84cc-2905a3b7ffd5.jpg)
**Figure 8**

1. Navigate to your repo on [Azure DevOps](https://avisionh.visualstudio.com/), and check the **Commits** section to confirm that you're changes have been pushed to the server/`remote`. (*Figure 9*)
 ![Image009.jpg](/.attachments/Image009-f1bdc75b-9a43-4956-99e3-b6bb105765d4.jpg)
**Figure 9** 

1. Open a **Pull Request** on [Azure DevOps](https://avisionh.visualstudio.com/) for your colleagues to review the changes you made. (*Figure 10*)
 ![Image011.jpg](/.attachments/Image011-5f87c3f3-3880-4a16-bfd9-39727c1474cd.jpg)
**Figure 10**

1. Your colleague can now `fetch` and `pull` the changes you made from the server/`remote` branch, and review these changes. (*Figure 11*)
 ![Image010.jpg](/.attachments/Image010-41905a4f-6238-4f01-917c-c5d3c9b34401.jpg)
**Figure 11**

## Stacking up changes
1. When doing new development work whilst previous work is still going through a review in a **Pull Request**, then you need to `git rebase` the branch in the **Pull Request** onto your new development work branch. 
   - Doing so allows you to resolve any conflicts between the previous development work branch and the `master` branch which you have just branched off. This means that when you merge this new branch into the `master` branch, then you will have less work to do in resolving code conflicts across the `master` branch and your new development work branch. 

1. Set up a new branch to do your development work by right-clicking the `master` branch, and select the `New Local Branch From...` option. (*Figure 12*)
 ![Image004.jpg](/.attachments/Image004-57e3d00e-d044-4da9-82b0-45e32cf2ede2.jpg)
**Figure 12**

1. In the current **Team Explorer - Branches** pane, right-click your newly-created branch, `feature/combined-indicator-view-change`, and select the `Rebase Onto...` option. (*Figure 12*)

1. On the `Onto branch:` select the branch, `feature/max-risk-value` which you have done previous work on but is still going through a review in a **Pull Request**, and then click `Rebase`.

***

# Future Developments

## Current Process
Currently, this version-control process follows the high-level outline:
1. Make SQL code changes in our Development environment/database in **SQL Server Management Studio**, **[<dev_database>]**.
   *e.g. `CREATE VIEW...`, `ALTER PROCEDURE...`, `DROP TABLE...`*
1. Dip into **Visual Studio**, and create a new `branch` to track the changes you have made. 
1. Click on `Tools -> SQL Server -> New Schema Comparison...`, press the `Compare` icon then once you're happy with the differences between **[<dev_database>]** and your project files, then press the `Update` icon to transfer the changes in **[<dev_database>]** into your project files. 
1. `commit` the change, ensuring your write a message to explain what the change you made was.
1. `publish/push` the commit you just made onto the `remote` branch.
1. Create a **Pull Request** so that your colleagues can review the changes you have made.
1. Pending discussions over improvements/bugfixes, the **Pull Request** then gets approved and the branch you created is automatically merged into the `master` branch.
1. Once the changes are merged into the `master` branch, you manually copy the code changes made from **[<dev_database>]** to **[<preprod_database>]** and **[<prod_database>]**.

## Next Steps
The manual element of the *Current Process* of copying code changes from **[<dev_database>]** to **[<preprod_database>]** and **[<prod_database>]** will be replaced. Instead, a [continuous integration and deployment](https://codeship.com/continuous-integration-essentials) will be established so that once the **Pull Request** is approved so that the branch where the changes were made to the code gets `merged` into the `master` branch, then the **[<preprod_database>]** and **[<prod_database>]** databases are update automatically.

Work on this is ongoing.

