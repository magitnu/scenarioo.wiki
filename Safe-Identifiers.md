The following fields are used as identifiers:

* branch name
* build name
* use case name
* scenario name
* page name
* object type
* object name

This means, that they can also be part of a URL. And because of that, the following characters are not allowed in identifiers:
* /
* \
* ? (currently still allowed, but will be disallowed in the future, see #346)

If you are writing a new API, we recommend to even reduce the set of allowed characters in identifiers to a small set. A good set could be what is allowed in [Labels](Labels).