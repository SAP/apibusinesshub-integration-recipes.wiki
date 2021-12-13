## Introduction
This is not a place for wikis, blogs, or end-to-end scenarios. This repo focuses on code snippets. Each recipe is 'task sized'. It can be any routine coding task that an Integration Developer needs to perform.

⚠️ ⚠️ Any Intellectual Property (or Business Secret) relevant material should __**not**__ be posted here. All commits are in the "public domain". If your best practice gets merged to the repo after a review by our governance team, you will be credited. You can also be a part of this governance team to ensure only the best get on this repo, [know more](https://github.com/SAP-samples/cloud-integration-flow/wiki/Things-to-do-on-this-repo#lead).

### Ensure the following before your start...
1. Ensure Intellectual Property safety (yes it's getting repetitive, but is important). Be sure to publish original content that does not belong to or have references to intellectual property belonging to your employer, customer, partner or anyone else. It's okay if you have already published your original content before on another platform in the public domain. Also have a read of our [licence](https://github.com/SAP-samples/cloud-integration-flow/blob/master/LICENSE.txt)

1. Ensure you have read [Integration Flow Design Guidelines on help.sap.com](https://help.sap.com/viewer/368c481cd6954bdfa5d0435479fd4eaf/Cloud/en-US/6803389050a0487ca16d534583414d2b.html ) and your sample code complies with these guidelines.

### You will need...
1. A topic, which could be:
    1. A frequent question with code as an answer.
    1. A blog you wrote with code in it. (*tip: a typical end to end scenario blog will yield 2 to 5 recipes*)
    1. A topic requested by the community in the [issues](https://github.com/SAP-samples/cloud-integration-flow/issues)
2. A git hub user. If you don't have one, please [sign up](https://github.com/join)
3. A git client. This is useful if you would like to make changes on your local system then submit it into the github repo. We recommend installing [Git Hub Desktop](https://desktop.github.com/) for its simplicity.

## Recipe for writing recipes
Step|Action|Description
----|----|----
Fork the repo | [how to fork a repo?](https://help.github.com/en/articles/fork-a-repo) | Forking the repo creates a copy of the repo in your account. You have full control over this forked repo. Changes to the forked repo can be pulled into the original repo.
Create recipe folder |  Folder path should be '_cloud-integration-flow/Recipes/for/**do-some-code-thing**/_' | In your forked repo, create a folder to put all content relating to the recipe. *(Tip: Best folder names that look like \<verb\>-\<object\> )*  |
Copy all supporting artifacts | | Copy everything that you need for your recipe in the folder. Some files you should consider uploading are integration flow zip files, sample input or output files, screenshots (of integration flow layout (the BPMN diagram), input screen, output screen, code snippets) etc. *(Tip: you can always come back and add more files if you forgot some.)* |
Unzip all zip files | | _**Legal Requirement**_  You need to unzip all zip files in folders with same name as the zip file in your recipe folder |
Create readme.md | Copy [readme.md template](https://github.com/SAP-samples/cloud-integration-flow/wiki/%5BTemplate%5D-Readme.md) and save to file named readme.md | All recipes need to have a readme.md with a similar format. The template reduces the effort by pre-writing the markdown code, you only need to add your content. *(Tip:  most editors have a markdown previewer where you can see how your recipe will look while you update the readme.md; for Atom use CTRL+SHIFT+M to invoke previewer )*  |
Give the readme.md a title | Search for '**title- do-some-code-thing**' and replace with your recipe name in readme.md;| You should get 1 hit. The readme.md now has a title in line 1|
Update Menu links | Search for '**escaped-do-some-code-thing-%20**' and replace with the recipes name but *without* any spaces; please use '-' or '%20' in place of spaces. | In line 3 you have customized links for users to raise enhancement, bug fix, documentation fix requests on your recipe. With this step, any issue a user raises via this page will automatically identify this recipe. The text that you replace is the identifier so please chose this text carefully.|
Enter your details as an author | Search for '**author-name**' and replace with your name; Search for '**author-profile**' replace with your github.com profile | You will have 2 hits on each search term. On line 5 of the readme.md, your profile picture and your name will now be displayed. *( Tip: upload your picture on your GitHub profile and it will reflect on each recipe you post)* |
Fill out the recipe as per template| | The rest of the template is self descriptive. Some general rules to follow, **any-text-like-this** is meant to be replaced with your content. Please *do not duplicate headings or sections* (line starting with \#). Please *do not change the sequence* of any content.  You can have multiple instances of any single template line (except headings) as needed. |
Commit, Push| | Submit content into your forked repo|
Submit a pull request | [creating a pull request from a forked repo](https://help.github.com/en/articles/creating-a-pull-request-from-a-fork) | |
Keep your fork synced | [Keep your fork updated with master](https://help.github.com/en/articles/fork-a-repo#keep-your-fork-synced) | If you need to update your recipes at a later date, it helps to keep your fork synced so that you can submit without any merge conflicts.
