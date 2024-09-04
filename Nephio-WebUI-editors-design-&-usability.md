## Resource editing & saving with Nephio WebUI

### Basic flow

1. Open [Nephio WebUI webpage](http://34.46.139.164/config-as-data).

----

2. Main page lists **package repositories** divided in four different groups. Proceed to **mgmt-staging** repository by clicking on its link. This repository belongs to **Team Blueprints** group which (in general) allows both viewing and making changes to its repositories (read & write access).

![image](https://github.com/user-attachments/assets/b58db351-6798-4dd0-b19b-e88a9ad1ae0a)

----

3. The repository page lists all **packages** which belong to the repository. Packages are versioned sets of resource files; the versions of packages are called **revisions**. The envelope icon in "Status" column marks packages with their latest revision in **Draft** status. Draft revisions can be edited, proposed for publishing, approved, and then published as "stable" revisions.  
Proceed to some package with revision in a **Draft** mode, e.g. `cert-manager`.

![image](https://github.com/user-attachments/assets/72e35757-16b0-4538-92a7-f7621d25d459)

----

4. This page presents contents of latest **Draft** revision of a chosen package. At the moment, the page is in a default "view" mode, which means we can view the resources, but not edit them. You can click on some the resources shown on this page to open a **viewer dialog** which allows to see the resource contents - both in "table" or text (YAML) form.  
In order to enable resource editing, click on an **Edit** button.

![image](https://github.com/user-attachments/assets/64e4aa8d-b583-4eca-9c99-0c273e23d34f)

----

5. 

![image](https://github.com/user-attachments/assets/68af09a9-d1ad-4d5e-a5c6-0c2462ca558e)


## Problems and concerns