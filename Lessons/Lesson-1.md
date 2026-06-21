# Commands in Claude

> <Note>
> If you will save the .md file in the folder .claude (created at your user profile - the skills will apply globally.)
> 
> C:\Users\ibrah\.claude\commands
>
> Note
> But if you will create the folder inside your project then it will apply only to your project. 
> 
> For example: in Cursor under project RIFFATWYNE > .claude\commands
>
> ## To create skills/commands inside your project in Cursor:
>
> In claude code (in Cursor) open terminal > change the terminal to command prommpt
> 
> Enter mkdir -p .claude/commands
>
> This will create a folder in cursor under your project. 
>
> Create a text file > rename extension as check-api-doc.md
>
> Ensure that when you launch terminal - the terminal is set to command prommpt and not powershell. 
> 
> To change the terminal > click on + drop down menu on the terminal and change it. 
>
> To change model in terminal enter /model
>
> To create a skill-creator tool we need to install a plug-in:
> /plugin install skill-creator@claude-plugins-official
>you should get a message that it is installed. To use or manage plugins > use /plugin
After installing you can /reload-plugins
> To use /skill-creator