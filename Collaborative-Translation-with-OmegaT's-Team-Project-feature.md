OmegaT (http://www.omegat.org/) is a powerful translation memory software.

If you have a github account and want to collaborate on translating LightZone into your language with other users, you can use OmegaT's "team project" feature. Request me (@ktgw0316) to add you as a collaborator on ktgw0316/LightZone-l10n-* repo.

## First time setup
The "team project" feature requires some first time setup:

0. Download and install OmegaT. I recommend "Web start" > "Latest" version on http://www.omegat.org/en/download_selector/selector.php
1. Open OmegaT and select "Project" > "Download Team Project".
2. Select "Git", then enter the repository URL for your language (e.g. https://github.com/ktgw0316/LightZone-l10n-de.git for German) and a local folder in which you want to save downloaded project.
3. Select "Options" > "Team", then enter your user name for github.
4. (Optional) In "Setting" > "Saving and Options", set automatic saving interval 30 minutes or so.
5. Translate some sentences, then "Project" > "Save". After you enter your github username/password, your change will upload to the remote git server.

## Translation
From next time, you only need to open the project file in the local folder. OmegaT will automatically download the latest commit from remote repository.

1. Open OmegaT and select "Project" > "Open..." (Do not use the "Download Team Project").
2. Translate some sentences.
3. "Project" > "Save" to save your change to both the remote git server and local folder.

### Note for dev-team
* source/lightcrafts/help/English/LightZoneTOC.xml need to be translated manually, because OmegaT doesn't recognize its format.
* Folder name of target/lightcrafts/help/English need to be changed appropriate language name before merged into source code.