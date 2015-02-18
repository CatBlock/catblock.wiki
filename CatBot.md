CatBot is our bot on [Slack][slack] and IRC (called CatBlock on IRC). This pages explains how to use it.

### RSS ###
CatBot is set up to display RSS feeds from various services such as [Tender][tender] and [Trello][trello]. Slack has direct integration with these services, so they get instant updates, which are not yet possible on IRC, so we only use these RSS feeds on IRC.

### Facts Database ###
CatBot shares a database of "factoids" between Slack and IRC. To access a factoid, type the following:  

On IRC: `CatBlock: factoid_name`  
On Slack: `catbot: factoid_name`

To create a factoid, do one of the following: (using CatBlock, but use catbot on Slack)

	To set, you say:				Response on CatBlock: X
	CatBlock: X is Y				Says: X is Y
	CatBlock: X are Y				Says: X are Y 
	CatBlock: X <reply> Y			Says: Y
	CatBlock: X <action> Y  		Does: /me Y

[tender]: http://support.catblock.tk
[trello]: https://trello.com/b/dNbH3iW8/catblock
[slack]: http://cablock.slack.com