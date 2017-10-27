## Documentation available at : [http://denkbar.io/documentation/step/](http://denkbar.io/documentation/step/)

## Official Website : [http://step.exense.ch](http://step.exense.ch)

## Roadmap 2018


### Additional DevOps-oriented functionality

* Introduction of a common format for test plans (with translation between Java code and persisted plans in the web app) to enable wider cross-practice collaboration
* Introduction of new client classes providing client-side triggers, remote test plan execution and remote keyword execution to provide developers with more flexibility, facilitate integration with build processes and allow developers to commit test plans as part of their projects

### Mobile testing support

* Support of both native mobile applications and mobile-based browsers (as a simulation and on real devices)
* Integration with popular mobile testing frameworks, preferably based on the WebDriver API such as Appium (Selendroid a possibility)

### Avanced HTTP Plugins

* Support of HAR replays
* Custom script generation
* Out of the box support of SSL contexts
* Possible integration with additional HTTP frameworks such as Gatling (to complete the existing library: JMeter, Grinder and SoapUI)

### Easier keyword development

* Exposure of frequently used Helper classes for keyword input / output management and error handling
* API refactoring (including the replacement the javax json library)
* Publication of starter kits and examples of best practices for the most common types of projects
* Publication of detailed Javadocs and source jars

### Easier test plan development

* Introduction of generic keywords for the most common technical use cases and out-of-the-box support of standard protocols (htttp/s, ftp/s, etc) without having to use any plugins (grinder, jmeter, etc)
* Introduction of test plan templates for the most common use cases (data-driven, load and monitoring scenarios)
* Refactoring of key artefacts such as "Set", "Composite" KWs or "CallFunction" and introduction of new artefacts in order to enhance test plan modularity and reusability
* Automatic access to previous keyword outputs for finer linkage
* Addition of various Init/Pre and Exit/Post hooks, destined to be used primarily in parallel artefacts (For, ForEach, ThreadGroup), as a first step toward the support of a jointpoint-style Test plan API

### New operational features

* Introduction of one-click import and export for most objects (in particular Test plans and Executions)
* Introduction of data retention strategies
* Enhancements in the admin view to publish all of the internal technical information (controller + agents)
* Self-monitoring (at system, middleware and client code levels)

### Misc.

* Migration, refactoring and update of the documentation
* Improved project status on github (nightly buildwidget)
* Direct artefact publication to the Maven Central repo
