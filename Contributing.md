Any contributions are welcome (code, tests, documentation, bug reports & fixes, features, feature-requests, ... ).

Coding Rules / Development Guidelines
-------------------------------------
It would be nice if you follow the [SonarQube Developer Guidelines](https://github.com/SonarSource/sonar-developer-toolset#code-style) or stick close to them.

All tests must be passing.

Branchs and Pull Requests (PRs)
-------------------------------
There are two main branches in the project: master and development. 

Any contributions from external contributors / forked repositories must be pull-requested into the _development_ branch, not the master. This is because SonarCloud analysis is not supported for external PRs and therefore have to be merged into _development_ first. Committers / Code Reviewers have to ensure the contribution has sufficent quality and passes the quality gates.

Committers with write permission on the repository may open _internal_ PRs from custom branches on _this_ repository (non-forked) to be merged into the _master_ branch.

So there are two paths into master branch:

- FROM: forked repository 
  - -> PR into _development_ (from fork) -> PR into _master_ (from _development_)
- FROM: this repository / branch 
  - -> PR into _development_ (from _branch_) -> PR into _master_ (from _development_)
  - -> PR into _master_ (from _branch_)

PRs for the master branch have to be reviewed and approved by one of the commiters, all checks must pass.

Copyright
---------
Copyright owner of the plugin is [DevCon5 GmbH, Switzerland](https://www.devcon5.ch/en/). 

By committing a code change or opening a pull request, the authors of a change agrees to transfer the copyright to DevCon5 GmbH. If you do not agree to this, don't open a pull request or commit a change!

The main reason is to stay in control of the code and not end up with a patchwork of different copyrights.

DevCon5 is commited to keep this plugin open source, licensed under LGPL v3. 
The right to create a dual-licensed version for commercial purposes is reserved.