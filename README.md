Note that my Perl is built with man page generation disabled:

```
❯ perl -MConfig -E 'say "$_: $Config{$_}" for grep { /man[13]/ } sort keys %Config'
installman1dir:
installman3dir:
installsiteman1dir:
installsiteman3dir:
installvendorman1dir:
installvendorman3dir:
man1dir:
man1direxp:
man1ext: 0
man3dir:
man3direxp:
man3ext: 0
siteman1dir:
siteman1direxp:
siteman3dir:
siteman3direxp:
vendorman1dir:
vendorman1direxp:
vendorman3dir:
vendorman3direxp:
```

Then we see `WARNING: Can't figure out install path for types: bindoc libdoc` with Dist::Build:

```
❯ perl Build.PL
Creating new 'Build' script for 'Foo' version '0.01'

❯ ./Build
mkdir blib/lib
mkdir blib/arch
mkdir blib/bindoc
mkdir blib/libdoc
mkdir blib/script
mkdir blib/bin
cp lib/Foo.pm blib/lib/Foo.pm
manify lib/Foo.pm blib/libdoc/Foo.0 0

❯ ./Build install
WARNING: Can't figure out install path for types: libdoc bindoc
Files will not be installed.
install install_map HASH(0xc65cb9480)
Installing /Users/skaji/env/perl/versions/5.42.0/lib/site_perl/5.42.0/Foo.pm
```

I think Dist::Build should not generate man pages for such Perls.
