Follow the [Bazaar Tutorial](https://ubuntu-za.org/bazaar-tutorial.html) on the [ubuntu-za website](https://ubuntu-za.org/) or use the following quick guide as an alternative to get started.

# Prerequisites

## Packages to install
    $ sudo aptitude install bzr git libxml2-dev libxslt1-dev python-dateutil python-dev python-pygments python-virtualenv zlib1g-dev qbzr 

## Initial Setup

### [pyenv install instructions](https://github.com/alanorth/nairobilug.or.ke/blob/9e8ec6fb9240b03dea74dada1a6d3a0af752057b/README.md)

    $ git clone https://github.com/yyuu/pyenv.git ~/.pyenv
    $ git clone https://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv

### Use editor of your choice to add following lines to end of ~/.bashrc
    # Enable pyenv
    # See: https://github.com/yyuu/pyenv#basic-github-checkout
    if [[ -d ~/.pyenv ]]; then
      export PYENV_ROOT="$HOME/.pyenv"
      export PATH="$PYENV_ROOT/bin:$PATH"
     
      eval "$(pyenv init -)"
      # optionally enable pyenv-virtualenv
      # See: https://github.com/yyuu/pyenv-virtualenv
      if [[ -d ~/.pyenv/plugins/pyenv-virtualenv ]]; then
        eval "$(pyenv virtualenv-init -)"
      fi
    fi

### Read and execute commands from modified ~/.bashrc 
    $ source ~/.bashrc

### Setup Projects folder and nikola environment
    $ pyenv virtualenv Nikola
    $ pyenv activate Nikola
    $ pip install --upgrade nikola
    $ pip install webassets
    $ nikola version

### Initialise bzr environment
    $ bzr whoami "MyName MySurname <MyEmail@address.com>"
    $ bzr launchpad-login MyLaunchPadID
    $ bzr launchpad-login

#Project Checkout and Testing

## Checkout latest code and test with Nikola
    $ mkdir ~/Projects && cd ~/Projects
    $ pyenv activate Nikola
    $ bzr init-repo ubuntu-za
    $ cd ~/Projects/ubuntu-za
    $ bzr co lp:ubuntu-za trunk
    $ cd ~/Projects/ubuntu-za/trunk/
    $ nikola build && nikola serve

## Branching, Pushing, Proposing, Merging & Updating

### Create your own Branch 

    $ cd ~/Projects/ubuntu-za
    $ bzr branch trunk new-feature-page
    $ cd new-feature-page

### Make your edits

    $ vim pages/new-feature.rst
    $ bzr add
    adding pages/new-feature.rst

### Commit your edits

    $ bzr commit -m "Added a new-feature page"
    Committing to: ~/Projects/ubuntu-za/new-feature-page/
    added pages/new-feature.rst
    Committed revision ##.

## Push a Branch

    $ bzr push lp:~MyLaunchPadID/ubuntu-za/new-feature-page
    Using default stacking branch /+branch-id/######## at chroot-#####:///~MyLaunchPadID/ubuntu-za/
    Created new stacked branch referring to /+branch-id/########.

## Propose a Merge

Go to your code page on Launchpad at https://code.launchpad.net/~MyLaunchPadID or to the main [Ubuntu-ZA Site](https://code.launchpad.net/ubuntu-za) code to propose a merge or ask others to review your code before requesting a merge.

## Merging

**Note**: Merging into trunk is done by the core developers. If you are not a core developer, you won't be able to commit to trunk.

## Update your local copy with changes made by others

    $ bzr update

