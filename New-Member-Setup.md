
## Prerequisites
While you can develop on Windows, I *highly* recommend using mac/linux to make your life easier. If you're on windows, WSL is a great tool, but it's limited for serial connections, which means you'll have to find workarounds. It's worth setting up a VM.

## Software install

- git
  - install from your package manager
- 
- editor and debugger
  - Up to you, anything you're comfortable with. Some recommendations:
    - vim + gdb
    - clion (super nice C/C++/Rust IDE, friendly debugger, free for students, i.e. you)
    - vscode (tried and true, though built-in debugging is a bit meh)
- flash tools
  - JLink
  - Ozone
- runtimes/compilers
  - python
  - rust (cargo)
  - lib-arm-eac-gcc-none whatever TODO
- docker

## software setup

### set up an SSH key and add it to your github account

$`ssh-keygen`

follow the prompts, just accept the defaults. you don't need to add a password unless you want to

$`cat ~/.ssh/id_rsa.pub`

copy this output, go to your github settings > SSH and GPG Keys > Add SSH Key, paste the whole thing

$`git config --global user.name "[YOUR GITHUB USERNAME]"`

go back to your github settings > Emails, under primary email address there will be a generated email address. your email is private by default, this is just used to identify commits. copy that email

$`git config --global user.email "[EMAIL ADDRESS YOU COPIED]"`

### clone a repository

### TODO
