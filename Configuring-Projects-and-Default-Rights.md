## Creating or updating a data Project
Creating a new data Project has to be done by an admin of the metamodel Project (osais.meta). Updating it as well, unless the Project Resource's rights have been setup differently using the Rights API.

To **create** a data Project using the Playground (ex. myproject_0), the easiest way is to copy an existing one whose governance policy (configuration & default rights) is the closest to the wished one:
- select the Project to be copied in the top project dropdown. The Projet Portal is displayed in the Playground.
- click on the Project Resource (first link, ex. poi_0) to get it
- click on the "edit" button of the Playground
- click in the Playground URL bar and remove the project name (in order to prepare a POST but also to allow "undo" later), so that it reads ``/dc/type/dcmp:Project_0``
- select the oasis.meta Project in the top project dropdown, so it'll be the current one (required to update it)
- click in the Playground URL bar and type CTRL-Z, so the URL reverts to ``/dc/type/dcmp:Project_0`` again
- remove the "o:version" line in the Project Resource (required for creating a new project)
- replace all occurrences in the Project Resource of the name (versioned ex. poi_0, unversioned ex. poi) and major version (ex. 0) of the project by the new ones (ex. resp. myproject_0, myproject, 0)
- do other changes in the Project Resource as wished (see tips below)
- click on POST

To **update** a data Project using the Playground, it's the same, only that obviously that's the Project to be updated that has to be selected and that the name has not to be replaced, and more importantly in the Project Resource the current "o:version" line must not be removed.

## Examples of common default (Rights) setups in Projects

