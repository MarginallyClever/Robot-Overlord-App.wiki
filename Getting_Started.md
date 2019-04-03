h1. How to get started coding on the Robot Overlord project

h3. Technical Requirements for Robot Overlord Java Application 

* "Java Development Kit [version 8+]":http://www.oracle.com/technetwork/java/javase/downloads/index.html

h4. IDE and build tools notes

Robot Overlord uses Apache Maven for dependency management and build artifact configuration. In order to easily build the source code, you might want either an IDE with Maven support, or have Maven installed as a standalone executable accessible on the command line. An operating system agnostic Maven "wrapper" executable is also provided to get you started as soon as possible, see the "Quick start":https://github.com/i-make-robots/Robot-Overlord/wiki#quick-start section for more details.


h5. IDEs known to be used by project contributors 
* "Eclipse IDE for Java Developers [Indigo and up, 3.7+]*see note below":https://www.eclipse.org/downloads/
* "IntelliJ IDEA":https://www.jetbrains.com/idea/download/

**Note** If your Eclipse is older than Indigo, you still have the option of using it. You will just need to provide Maven integration via the m2e Eclipse plugin. Versions 3.7+ contain the m2e plugin in the download for "Eclipse IDE for Java Developers" whereas previous versions did not.

h5. Standalone Maven
* "Apache Maven [version 2.2.1+, 3.3.3 recommended]":http://maven.apache.org/download.cgi

h4. Quick start

@git clone https://github.com/i-make-robots/Robot-Overlord.git --branch dev ~/Robot-Overlord@
the above snippet is all one command, GitHub/textile formatting is splitting it onto two lines.
@cd ~/Robot-Overlord@
@script/bootstrap@

The previous command line snippets will clone the latest development branch to your home directory, change directory into your newly cloned git repository, and run the bootstrap script that downloads an Apache Maven wrapper, downloads project dependencies and installs the project into your local Maven repository.

h4. Setup Steps

# If you don't already have it, clone the "Robot Overlord dev branch":https://github.com/i-make-robots/Robot-Overlord/tree/dev to a folder on your computer.
    @git clone https://github.com/MarginallyClever/Makelangelo.git --branch dev ~/Robot-Overlord @
    Note: the above snippet is all one command, GitHub/textile formatting is splitting it onto two lines.
    Also Note: ~/Robot-Overlord directory can be a path of your choice.
# Read the "IDE Specific Steps":https://github.com/i-make-robots/Robot-Overlord/wiki#ide-specific-steps to learn how to configure your IDE for Robot Overlord development.
# "Install kabeja":http://kabeja.sourceforge.net/docs/user/install.html

h4. IDE Specific Steps

h5. Eclipse 

# Start Eclipse, then choose File > Import > Maven > Existing Maven Projects > Select root directory > Browse > _find where you cloned github/Robot-Overlord_ > Ok > _uncheck "Copy projects into workspace_ > Finish
# Choose Package Explorer > Right click on Robot Overlord > Maven > Update project.  Wait while it downloads and configures dependencies
# Select Right click on Robot Overlord > Run As > Java Application.

Robot Overlord should run!  Make changes to the code and run again to see the effect.

h5. IntelliJ

Instructions for IntelliJ have not yet been written.

h4. Exporting a jar file

"See Instructions for exporting a jar file for release.":https://github.com/i-make-robots/Robot-Overlord/wiki/Exporting-a-jar-file-for-Release

h5. Further reading for exporting a jar in Maven
* "http://www.mkyong.com/maven/how-to-create-a-jar-file-with-maven/":http://www.mkyong.com/maven/how-to-create-a-jar-file-with-maven/

h3. API documentation

"The API documentation is available on github.io":http://marginallyclever.github.io/Robot-Overlord-App/

h3. Contributing

When you are ready to share you changes, send us a "pull request.":https://help.github.com/articles/creating-a-pull-request/  

Don't forget to check our "issues list":https://github.com/i-make-robots/Robot-Overlord/issues to see the roadmap and our list of current challenges.

h2. Help

Please visit "the marginallyclever.com support forums":https://www.marginallyclever.com/forums/

h3. Thanks

Thank you to Chris Mills for contributing these instructions.