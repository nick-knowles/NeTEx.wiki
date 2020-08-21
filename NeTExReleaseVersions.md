Historically, NeTEx has used an informal  point release system, with major releases indicated by a major number (e.g. v1.0) and interim releases indicated by subnumber e.g. v1.12. A major release has accompanied each CEN version of the specification. Interim releases are mostly small, backwards compatible fixes.  The release number is used in the directory structure so that it is possible to host multiple versions on the same  computer at the same time. 


There is thus a separate set of subdirectories for each release
 
	\GitHub\NeTEx\schema\1.11\...     Jan 2015 Minor corrections to WSDL
	
	\GitHub\NeTEx\schema\1.10\...     August 2018 Version 1 minor changes
	
 	\GitHub\NeTEx\schema\1.00\...     August 2018 Version 1

## Semantic versioning
From September 2020 the  NeTEx schema will follow the more  formal [Semantic Versioning model](https://semver.org/), for version numbers  summarised as follows.

Given a version number MAJOR.MINOR.PATCH, increment the:

 * MAJOR version when you make incompatible API changes, (And also to accompany new versions of the  CEN Specification).
 * MINOR version when you add functionality in a  [[BackwardsCompatibility| Backwards compatibility   ]]  manner,  
 * PATCH version when you make backwards compatible bug fixes.
 