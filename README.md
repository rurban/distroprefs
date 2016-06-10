distroprefs
===========
A collection of various distroprefs configs and patches (mostly by Andy Koenig and me). You almost certainly need these if you want to use CPAN with cperl.

The contents of this repo belong in `~/.cpan/`. For a practical example `how to get started quickly` see [the DBIx::Class CI setup](https://github.com/dbsrgits/dbix-class/blob/64d48e1/maint/travis-ci_scripts/30_before_script.bash#L14-L25).

See [`perldoc CPAN`](https://p3rl.org/CPAN#Configuration-for-individual-distributions-Distroprefs) for more details.

Install
=======

    cd ~
    git clone https://github.com/rurban/distroprefs
    mv distroprefs/* ~/.cpan/
    mv distroprefs/.git* ~/.cpan/

Optionally:

    cd ~/.cpan
    ln -s sources/authors/id/R/RU/RURBAN/patches patches

Policy
======
* Keep patches as subdir of authors. E.g. `sources/authors/id/R/RU/RURBAN/patches`
  * Keep them for older releases
* yml name: `<AUTHOR>.<DISTRO>.yml`
  * Delete outdated ymls
* No way yet to handle and merge distroprefs from multiple sources.
  git fork and merge?
* Either the patch or the yml should keep the CPAN RT ticket number,
  e.g. [CPAN #nnnnnn]

Sources
=======
*  https://github.com/rurban/distroprefs
*  http://ftp.nc.debian.org/CPAN/modules/by-module/Devel/ANDK/patches/
*  https://github.com/andk/cpanpm/tree/master/patches
*  http://rt.cpan.org/
