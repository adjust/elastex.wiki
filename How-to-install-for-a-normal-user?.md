Of course as with Perl in general, [TIMTOWDI](https://en.wikipedia.org/wiki/There's_more_than_one_way_to_do_it), but these are the recommended steps to install elastex for your current user without needing superuser privileges.

On Mac OS X, the following two preparation steps are needed:

 1. install [homebrew](http://brew.sh/): `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
 1. install cpanm with homebrew: `brew install cpanm`

From this point, these are the general installation steps:

 1. run `cpanm --local-lib=~/perl5 local::lib && eval $(perl -I ~/perl5/lib/perl5/ -Mlocal::lib)`
 1. add `eval $(perl -I ~/perl5/lib/perl5/ -Mlocal::lib)` to your shell's automatically sourced file:
  - detect your shell with: `echo $SHELL`, then:
    - if BASH: `echo "eval $(perl -I ~/perl5/lib/perl5/ -Mlocal::lib)" >> ~/.bash_profile`
    - if ZSH: `echo "eval $(perl -I ~/perl5/lib/perl5/ -Mlocal::lib)" >> ~/.zshrc`
 1. install Dist::Zilla with cpanm: `cpanm Dist::Zilla`
 1. clone elastex git repo: `git clone https://github.com/adjust/elastex.git`
 1. change into the cloned directory: `cd elastex`
 1. install dependencies: `dzil authordeps --missing | cpanm`
 1. install elastex: `dzil install`