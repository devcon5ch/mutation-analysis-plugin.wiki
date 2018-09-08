The plugin is installable via the SonarQube Marketplace in the Administration settings.

For a manual installation copy the plugin jar into `extensions/plugin` directory and restart the server.

Setup
-----

### General Settings

_These steps are optional_

Under _Administration_ > _Configuration_ > _Mutation Analyis_ you may configure:

- _Active Pitest Java Sensor_ - turn the sensor for Java files on or off (default: `on`)
- _Active Pitest Kotlin Sensor_ - turn the sensor for Kotlin files on or off (default: `on`)
- _Effort Factor: Missing Coverage_ - configure the factor for calculating tbe total effort to add more coverage (default is `2.0` based on the assumption, that it requires more effort to write a new test than to extend an existing one)
- _Effort Factor:  Survived Mutant_ - configure the factor for calculating tbe total effort to kill a survived mutant (default is `1.0`)
- _Effort: Kill a mutant_ - configure the base effort to kill a mutant (default is `5min`). The effective effort is calculated by adding a base effort (`7min`) with the effort to kill a mutant (`5min`) multiplied by the effort factor for either missing coverage or surviving mutant. The values are based on experience and observations and have to be adjusted to match a projects individual situations.
- _Enable Experimental Features_ - Some of the newer features are in experimental state and are disabled by default. These feature are not yet fully
tested both in automated tests and practice. Activating these feature _might_ break the analysis but may also provide additional insights into your code.
- _Force Missing Coverage to Zero_ - If enabled, when there is no mutation information available, either because a class was not mutated or no mutation analysis was run at all, the coverage value is forced to 0. When you define a quality gate based on the mutation score, enabling this switch will fail the quality gate (with 0%) when no mutation analysis is run. (Default is `disabled`)
- _Output directory for the PIT reports_ the subdirectory of a maven project where the pitest report is located (default: `target/pit-reports`)

The effort settings are used to calculate the effort to decrease the technical debt. The default values are arbitrary and are not based on
any empirical research.

### Quality Profile

_In order to run a Mutation Analysis a profile with mutation analysis specific rules enable must be used._

You have to configure the rules for Java and Kotlin independently as there are separate profiles for both languages! 
The steps to do this and the rules are the same for both languages but they are in different rules repositories.

The plugin contains a built-in quality profile, that contains all mutator-specific rules. 

If you're using custom profile, you may activate the Mutation Capabilities by adding the mutator rules to the profile:

0. Optional: Create a new custom profile or create a copy of an existing profile  
1. Edit your profile
   1. Optional set an existing profile as parent (i.e. SonarWay)
2. In the rules box, click on "Activate More"
3. In the search:
   1. Select Repository _Mutation Analysis_
   2. Select Tag _mutation-operator_ (maybe you have to search for it)
   3. Click on _Bulk change_
   4. Activate in your profile
4. Activate your Quality Profile
   * Either set it as default
   * Or assign it explicitly to your analysis project




