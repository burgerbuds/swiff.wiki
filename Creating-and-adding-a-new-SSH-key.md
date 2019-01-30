## Creating and adding a SSH key ##

For the Database task in Swiff, a PEM format SSH key is required.
Read about [macOs now generates ssh keys in a different format](https://serverfault.com/questions/939909/ssh-keygen-does-not-create-rsa-private-key).

You can create a new SSH key that works with Swiff by:

1. Create a new PEM key (empty passphrase) with ssh-keygen:<br>
`ssh-keygen -m PEM -b 4096 -f /Users/[your-user]/.ssh/[new-key-filename]`<br>

2. Then add the key to the server:<br>
`ssh-copy-id /Users/[your-user]/.ssh/[new-key-filename] [username@host]`

3. Then specify the custom SSH key path in your project .env file with:<br>
`SWIFF_CUSTOM_KEY="/Users/[your-user]/.ssh/[new-key-filename]"`

4. And you're done - run `swiff --database` to download the database from the remote server