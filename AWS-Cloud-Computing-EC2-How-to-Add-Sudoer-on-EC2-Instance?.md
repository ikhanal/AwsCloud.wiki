# How to add Sudoer on EC2 Instance

# Step1: First log in as root user

# Step2 Run the visudo to edit the `/etc/sudoers` file. This file defines the policies applied by the sudo command.
`$ visudo`
# Step 3 Find the lines in the file that grant sudo access to users in the group wheel when enabled.
`## Allows people in group wheel to run all commands`
`# %wheel        ALL=(ALL)       ALL`
# Step4 Remove the comment character (#) at the start of the second line. This enables the configuration option.
# Step 5Save your changes and exit the editor.
# Step 6 Add the user you created to the wheel group using the usermod command.
`$ usermod -aG wheel USERNAME`
# Step 7 Test that the updated configuration allows the user you created to run commands using sudo.
*  Use the su to switch to the new user account that you created.
`$ su USERNAME -`
* Use the groups to verify that the user is in the wheel group.
$ groups
`USERNAME wheel`
* Use the sudo command to run the whoami command. As this is the first time you have run a command using sudo from this user account the banner message will be displayed. You will be also be prompted to enter the password for the user account.
