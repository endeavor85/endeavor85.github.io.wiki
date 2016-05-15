### Multiple GitHub user accounts in Windows

These instructions will assume the GitHub user accounts are named `user1` and `user2`.

In Windows git shell:

#### Generate ssh keys for both accounts.

> GitHub for Windows will automatically configure the first account for you.  If you aren't using GitHub for Windows you will need to generate the ssh key yourself for both accounts.

```sh
ssh-keygen -t rsa -b 4096 -C "user1@example.com"
```

Save the key to `~/.ssh/github_user1_rsa`, the passphrase isn't required.

#### Upload the ssh public keys to GitHub

https://github.com/settings/keys

Paste the contents of `~/.ssh/github_user#_rsa.pub` into the appropriate field in the browser.

#### Configure ssh for git in Windows

Create the file: `~/.ssh/config` with the following contents:

```
# GitHub user1
Host github-user1
    HostName github.com
    PreferredAuthentications publickey
    User git
    IdentityFile /c/Users/steel/.ssh/user1_github_rsa

# GitHub user2
Host github-user2
    HostName github.com
    PreferredAuthentications publickey
    User git
    IdentityFile /c/Users/steel/.ssh/user2_github_rsa
```

Now, to clone a repository with `user1`

```sh
git clone git@github-user1:the/repo.git
```

And with `user2`

```sh
git clone git@github-user2:the/repo.git
```