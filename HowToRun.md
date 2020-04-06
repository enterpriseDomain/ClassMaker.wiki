
## Usage
To use the ClassMaker, [install](http://www.vogella.com/tutorials/EclipseTargetPlatform/article.html) it from the [update site](https://dl.bintray.com/enterprisedomain/ClassMaker/) and import to the Eclipse OSGi plug-in's dependencies. 


To use the E4 DI, import **javax.inject** and **org.eclipse.e4.core.di** plug-ins and place the following client code to injected class:
  
    @Inject
    ClassMakerService classMaker;  
    //...  
    EPackage result = (EPackage) classMaker.make(dynamicEPackage, progressMonitor);

    
The `result` variable will contain the EPackage generated in runtime. See also the [sample](https://github.com/enterpriseDomain/ClassMaker/tree/master/examples/org.enterprisedomain.sample/).


In case, if client class is not injected, `ClassMakerService` could be imported like any ordinary OSGi service.
See, for example, [Lars Vogel's tutorial](http://www.vogella.com/tutorials/OSGiServices/article.html) on how to do it.

## Build locally
Install [eclipse](https://www.eclipse.org/downloads/packages/), for example a package for RCP and RAP Developers for your platform. In **Help > Install New Software...** dialog paste the [DSL Target Platform Generator update site URL](http://download.eclipse.org/cbi/tpd/3.0.0-SNAPSHOT/) and install all. 


Launch it with the workspace contained in the parent folder (see [below](../wiki/HowToRun#tests)) and open the **Git** perspective with the menu **Window > Perspective > Open Perspective > Other...**.


Click **Clone a Git repository**. If in the wizard page **Select Repository Source** there are no **GitHub** entry, see below or install **Eclipse GitHub integration with task focused interface** feature from the [EGit GitHub update site](http://download.eclipse.org/egit/github/updates). On the next page **Search** the GitHub for repository by name, i.e. _ClassMaker_. On the next page, select the branch, and then choose the destination directory. Click **Finish**.


Alternatively, on the first page of **Clone Git Repository** wizard you can select a **Clone URI** and paste the https://github.com/enterpriseDomain/ClassMaker.git URL. The following steps are the same.


Right click on the newly cloned repository on the **Git Repositories** view and select the **Import Projects...** menu item. Select the root of Working Tree. On the next page you can choose specific projects. Select the leaf projects. **org.enterprisedomain.classmaker** from **bundles** folder and **org.enterprisedomain.classmaker.target** from **releng** are required to run the build.

Also [install Tycho](https://o7planning.org/en/10139/install-tycho-into-eclipse).

**org.enterprisedomain.classmaker.tests** are also neccessary if you want to run tests.


***

Please, install the Target Platform DSL https://github.com/eclipse-cbi/targetplatform-dsl.

Find the **org.enterprisedomain.target.tpd** file in **org.enterprisedomain.target** project and select "Set as Target Platform" in it's context menu.

Next steps are the same as in other sections.


## Tests
To run the tests, just install the JDK and Eclipse. Better, run Eclipse within workspace contained in the parent folder, because the ${../workspace_loc} folder will also be used (for junit-workspace).


Open the Git perspective, clone the https://github.com/enterpriseDomain/ClassMaker.git repository, import projects, and launch the **JUnit Plug-in Test** with **Run As...** context menu on **org.enterprisedomain.classmaker.tests** project.


The progress will be displayed in a **Console** View.


## Headless build
If you want to run a build without launching the Eclipse UI, maybe the Ant CLI will be suffice. It uses Eclipse SDK to run PDE Build and launches **org.eclipse.ant.core.antRunner** application.

First, in Eclipse right-click the `org.enterprisedomain.classmaker/plugin.xml`, choose **Plug-in Tools > Create Ant Build File**.
 
Then go to http://download.eclipse.org/eclipse/downloads/. Choose version, preferrably the latest stable release. Download the "Eclipse SDK" for your platform and extract to directory. Open the command line `cd` to this dir and execute:


`java -jar eclipse/plugins/org.eclipse.equinox.launcher_<version> -application org.eclipse.ant.core.antRunner -buildfile <path to ClassMaker repo>/bundles/org.enterprisedomain.classmaker/build.xml`.


The results of the build should be in `org.enterprisedomain.classmaker/@dot` folder.


## Troubleshooting
If an exception like `org.osgi.framework.BundleException: Could not resolve module` appears in the **Console**, open the **Run Configurations**, select your launch configuration, go to **Plug-ins** tab, and in drop-down list **Launch with** select "plug-ins selected below only" instead of "all workspace and enabled target plug-ins". Then press the **Deselect All** button, check your plug-in and press the **Add Required Plug-ins** button. Press **Apply**.