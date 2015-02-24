This is a document for recording the confusions introduced by/questions not answered by the chef docs.

##Knife

- The docs at learn.chef.io tell us to download the client keys & knife config into chef-repo. But other parts of the docs suggest that they ought to be at `~/.chef`

For now, I symlinked `~/.chef` -> `chef-repo/.chef` but this feels like a hack.

- The README file in the chef-repo still says that knife upload is the way to manage cookbooks

Don't remember where the chef-repo came from (clone from github?), but this conflicts with the Berkshelf way of doing things.