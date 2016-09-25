#Dotfiles
Home of Matthew Wahner's Linux dotfiles. Idea for this repository came from [here](https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/). A shortened explanation on how to create, update, and checkout a repository will be explained below.
##Create
First create a new repository on GitHub to hold your dotfiles. Then clone into it, making sure it is bare, its working directory is your $HOME, and that it is created in an appropriate directory.  
`git clone --bare <git repo url> $HOME/.dot-cfg`  
Next, create an alias to communicate to the new git repository.  
`alias config='/usr/bin/git --git-dir=$HOME/.dot-cfg/ --work-tree=$HOME`  
Ensure only added files are tracked.  
`config config --local status.showUntrackedFiles no`  
Add this line to your .bashrc so you can always use the config alias.  
`alias config='/usr/bin/git --git-dir=$HOME/.dot-cfg/ --work-tree=$HOME'`  
##Install On A New System
Create the config alias.  
`alias config='/usr/bin/git --git-dir=$HOME/.dot-cfg/ --work-tree=$HOME`  
Now clone the repository.  
`git clone --bare <git repo url> $HOME/.dot-cfg`  
Ensure only added files are tracked.  
`config config --local status.showUntrackedFiles no`  
Now checkout the dotfiles.  
`config checkout`  
This step might fail, you must either backup or remove any existing dotfiles that the repository is trying to add to your $HOME directory.  
Run this to automatically clone the dotfiles.  
`curl https://gist.githubusercontent.com/pehnquihn/180acd902e2b66d2366fd36fab5d2ae0/raw/f66890a094d53ee1ab294c99dc828acf22419b6d/install.sh | /bin/bash`