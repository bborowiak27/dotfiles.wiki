Some things that I have found useful to keep handy when it comes to dealing with terminal, git and rspec.

RSPEC

A couple tricks that I found, that you may or may not ever use but took me a bit to track down when I first started….

1.	`find(‘img[title=“Edit this Alert”]’).click`
	
	Use this when trying to click something that isn’t a button and isn’t a link.

2.	`page.driver.browser.switch_to_alert.accept`

	Use this to switch to a different pop-up window

3.	`page.execute_script”window.close();”`
	
	I *think* if I remember properly this uses a custom method… but still good to have if you’re in the same repo


TERMINAL/VIM

`command`			meaning

`u`			undo

`diw`			delete word

`di’`			delete in ‘quote’

`ciw`			delete and insert word

`:%s/find/replace/gc`	find and replace in file

`highlight + gc`		comment block (g = global, c = ask me)

`&&`			join/run two commands at once

`rspec --only-failures`	run only the tests that just failed

`“+y`			copy to system clipboard

`“+p`			paste from system clipboard

`mv oldThing newThing`	rename file

`rm thing`		delete file

`rm -r directoryName`	delete the directory and everything in it

`source ~/.bashrc`	run this after any/all changes made to .bashrc file

`gUiw`			capitalize current word	

`pbcopy < ~/.ssh/id_rsa.pub` copy your ssh key

GIT 

Standard flow of how I typically work is as follows:

1. git status
2. Be on master			`git checkout master`
3. Pull down latest changes	`git pull origin master`
4. create a new branch		`git checkout -b new_branch_name`

5. DO ALL THE THINGS		`code till your heart’s content`

6. Add all your changes**	`git add -p`

7. Commit your changes		`git commit -m ‘write what you did. If you paired, add initials like this p:BB’`
8. Push your changes		`git push origin branch_name`
9. Create pull request (in github)
10. Have someone review your changes, merge your branch and then delete the branch.


** `git add` is needed if you have new files to add. `git add -p` should be what you use when just making changes or adding things to existing files. It will prompt you for each change so that there’s no doubt about what you are committing. 

GIT CONTINUED

`git branch --no-merged master`

`git branch --merged master`

`git branch --remotes --merged origin/master`