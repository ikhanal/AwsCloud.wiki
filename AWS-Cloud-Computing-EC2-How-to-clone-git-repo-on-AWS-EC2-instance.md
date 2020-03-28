Step 1: First connect AWS EC2 instance from your mac 
Step 2 : Generate ssh key using following command 

Before generating new ssh key, check if there is any existing ssh key by using this command
`$ ls -al ~/.ssh`
`# Lists the files in your .ssh directory, if they exist`

Check the directory listing to see if you already have a public SSH key. By default, the filenames of the public keys are one of the following:

`id_rsa.pub`
`id_ecdsa.pub`
`id_ed25519.pub`

If not then generate the new ssh key by
`$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`

This creates a new ssh key, using the provided email as a label.

> Generating public/private rsa key pair.
When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.

> Enter a file in which to save the key `(/Users/you/.ssh/id_rsa)`: [Press enter]
At the prompt, type a secure passphrase. For more information, see "Working with SSH key passphrases".

> Enter passphrase (empty for no passphrase): [Type a passphrase or press enter if you want to leave no password)
> Enter same passphrase again: [Type passphrase again or press enter if you want to leave no password)


Step 3: Start the ssh-agent in the background.

`$ eval "$(ssh-agent -s)"`
`> Agent pid 59566`

Step 4 : (Optional) Add your SSH private key to the ssh-agent and store your passphrase in the keychain. If you created your key with a different name, or if you are adding an existing key that has a different name, replace id_rsa in the command with the name of your private key file.

$` ssh-add ~/.ssh/id_rsa`

Step 5: Copy the ssh key in clipboard
To copy on clipboard type this command `$ pbcopy < ~/.ssh/id_rsa.pub # copy to clipboard `
or to display on terminal screen type this command `$ cat ~/.ssh/id_rsa.pub # If you prefer appear on screen`

Step 6: Go to your github account and click on settings and then find SSH Key
Create new ssh key by entering any name for e.g. Ohio Ssh key for AWS EC2 and paste your ssh key 

Step 7 : Save and now you can clone the repository from your github by using ssh link but not https link.
