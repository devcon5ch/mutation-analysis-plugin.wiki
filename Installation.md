The plugin is installable via the SonarQube Marketplace in the Administration settings.

For a manual installation copy the plugin jar into `extensions/plugin` directory and restart the server.

Setup
-----

### General Settings

_These steps are optional_

Under _Administration_ > _Configuration_ > _Mutation Analyis_ you may configure:

- _Active Pitest Sensor_ - turn the sensor on or off (default: `on`)
- _Effort Factor: Missing Coverage_ - configure the factor for calculating tbe total effort to add more coverage (default is `1.0`)
- _Effort Factor:  Survived Mutant_ - configure the factor for calculating tbe total effort to kill a survived mutant (default is `1.0`)
- _Effort: Kill a mutant_ - configure the base effort to kill a mutant (default is `15min`)
- _Enable Experimental Features_ - Some of the newer features are in experimental state and are disabled by default. These feature are not yet fully
tested both in automated tests and practice. Activating these feature _might_ break the analysis but may also provide additional insights into your code.
- _Output directory for the PIT reports_ the subdirectory of a maven project where the pitest report is located (default: `target/pit-reports`)

The effort settings are used to calculate the effort to decrease the technical debt. The default values are arbitrary and are not based on
any empirical research.

### Quality Profile

_In order to run a Mutation Analysis a profile with mutation analysis specific rules enable must be used._

The plugin contains a built-in quality profile, that contains all mutator-specific rules. 

If you're using custom profile, you may activate the Mutation Capabilities by adding the mutator rules to the profile:

0. Optional: Create a new custom profile or create a copy of an existing profile  
1. Edit your profile
2. In the rules box, click on "Activate More"
3. In the search:
   1. Select Repository _Mutation Analysis_
   2. Select Tag _mutation-operator_ (maybe you have to search for it)
   3. Click on _Bulk change_
   4. Activate in your profile
