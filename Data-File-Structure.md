This page describes the data file structure to use with the other files in this repository to create the master tables.

Data cannot be stored on GitHub because information uploaded to GitHub is available to the public. The DETECT data is not de-identified and should be stored securely to ensure the participants' privacy.

The cleaned DETECT follow-up interview data is stored on [SharePoint](https://uthtmc.sharepoint.com/sites/SPHDETECT-RPC/Shared%20Documents/Forms/AllItems.aspx?csf=1&web=1&e=FZ7xxt&FolderCTID=0x0120004E8A92AA55795C42852C8A438D043D68&id=%2Fsites%2FSPHDETECT%2DRPC%2FShared%20Documents%2FDETECT%20R01%202018%2F02%20Shared%20Folders%2FDETECT%20Follow%2Dup%20Interview%20Data%20Shared&viewid=37263261%2D85dd%2D48f3%2D9aae%2D93321747db5e). It is stored in a folder named **cleaned_rds_files** folder. The folder contains the cleaned DETECT FU data files stored in RDS format. This is the path to access it:
[DETECT SharePoint > Project Administration > Documents > DETECT R01 2018 > 02 Shared Folders > DETECT Follow-up Interview Data Shared > data > cleaned_rds_files](https://uthtmc.sharepoint.com/sites/SPHDETECT-RPC/Shared%20Documents/Forms/AllItems.aspx?csf=1&web=1&e=FZ7xxt&FolderCTID=0x0120004E8A92AA55795C42852C8A438D043D68&id=%2Fsites%2FSPHDETECT%2DRPC%2FShared%20Documents%2FDETECT%20R01%202018%2F02%20Shared%20Folders%2FDETECT%20Follow%2Dup%20Interview%20Data%20Shared%2Fdata%2Fcleaned%5Frds%5Ffiles&viewid=37263261%2D85dd%2D48f3%2D9aae%2D93321747db5e)

Follow these steps to structure the data files:

* After cloning the repository, add a data folder called "data." As long as you name it "data," it will be ignored by git. 

* Download the **cleaned_rds_files** folder from SharePoint into the data folder created on your local repository clone.