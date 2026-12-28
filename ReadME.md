For check auth;

	gh auth status

For auth login;

	gh auth login

For Change auth;
    
    gh auth swithch [email/name]

For create repo from CLI 
    
    gh repo create [name] --private/public
	
For remote check;

	git remote -v
	
For git config user & email add;
	
	git config --global user.email "abuazamegithub@gmail.com" 
	
	git config --global user.name "Abu Azam"

For check config list 
	
	git config --global --list

For git remote add;
	
	git remote add origin https://github.com/abuazametuhin/gitandgithub

For make branch;

	git branch -M main
	
For add file;

	git add ReadME
	
For add all file;

	git add .
	
For commit file;

	git commit -m "add"
	
For push the git;

	git push -u origin main
	
For create a directory;

	mkdir [directory name]
	
For create a file;
	
	vim [file name]

or;
	
	touch [file name]
	
For check the file 

	cat [file name]
	
For change the file name

	mv [current file] [new file]
	
For change private repo to public repo;

if the file is in local host

	gh repo edit --visibility public --accept-visibility-change-consequences

or; 
    
	gh repo edit OWNER/REPO --visibility public --accept-visibility-change-consequences
	
For change public repo to private repo;

	gh repo edit OWNER/REPO --visibility private --accept-visibility-change-consequences

For check the repo status;

	gh repo view OWNER/REPO --json visibility

For img add; we have to keep them in same folder them 

    ![image alt](folder name/image name)
