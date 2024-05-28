The intention of this program is to allow for the following:

- Create a reproducible environment that can be reused on multiple operating systems
- Manage VapourSynth plugins and packages from a per-project config file
- Allow global installation or VS plugins/packages

----

## Minimum viable product

### Environments

- [] The package must create an environment config file
    - [] It must support local (per-project) configuration files
    - [] It must support global configuration files
- [] Global configurations must be stored in consistent locations depending on where it makes sense for the OS
    - [] Linux
    - [] MacOS
    - [] Windows

### Plugins/Packages

- [] There must be a separate flag for packages/plugins
    - [] (Optional) Figure out other necessary flags
- [] For every plugin/package, there must be a dependency tree
    - [] (Optional) Allow packages/plugins to include their own "vs-dependencies" file that is read instead to determine specific dependencies
    - [] The dependency list must include versions
    - [] Every dependency must have its own feed in the [packages](https://github.com/VapourPackages/packages) repo

----

## Additional planned features

- [] Build system support
    - [] Dependency tree for build scripts
    - [] Read GitHub workflow file if available so we don't have to write our own build scripts
