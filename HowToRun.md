
## Build locally
Install [eclipse](http://www.eclipse.org/downloads/eclipse-packages/), for example a [package for RCP and RAP Developers](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/neonr) for your platform.


Launch it with the workspace contained in the parent folder (see [below](../wiki/HowToRun#tests)) and open the **Git** perspective with the menu **Window > Perspective > Open Perspective > Other...**.


Click **Clone a Git repository**. If in the wizard page **Select Repository Source** there are no **GitHub** entry, see below or [install](../wiki/HowToInstallSoftwareInEclipse) **Eclipse GitHub integration with task focused interface** feature from current release train update site. On the next page **Search** the GitHub for repository by name, i.e. _ClassSupplier_. On the next page, select the branch, and then choose the destination directory. Click **Finish**.


Alternatively, on the first page of **Clone Git Repository** wizard you can select a **Clone URI** and paste the https://github.com/kyrillzotkin/ClassSupplier.git URL. Following steps are the same.


Right click on the newly cloned repository on the **Git Repositories** view and select the **Import Projects...** menu item. Select the root of Working Tree. On the next page you can choose specific projects. Select the leaf projects. **org.classupplier** from **bundles** folder and **org.classupplier.target** from **releng** are required to run the build.


**org.classupplier.tests** are also neccessary if you want to run tests.


***

Open **org.classupplier.target.target** file in **org.classupplier.target** project and click the "Set as Target Platform" link.

Next steps are the same as in the following sections.

## Usage
To use the ClassSupplier, [download it](https://github.com/kyrillzotkin/ClassSupplier/releases), import to the Eclipse OSGi plug-in's dependencies and satisfy the subsequent ones. 


To use the E4 DI, import **javax.inject** and **org.eclipse.e4.core.di** plug-ins and place the following client code:
  
    @Inject
    ClassSupplier classSupplier;  
    //...  
    Contribution contribution = classSupplier.getWorkspace().createContribution(
				dynamicEPackage);
    Future<? extends EPackage> result = contribution
    		.construct(new NullProgressMonitor());
    EPackage ePackage = result.get();
    
The `ePackage` variable soon will contain the EPackage generated in runtime. See also the [sample](https://github.com/kyrillzotkin/ClassSupplier/tree/master/examples/org.classupplier.sample).

## Tests
To run the tests, install the JDK and Eclipse. Run Eclipse within workspace contained in the parent folder, because ${../workspace_loc} folder will also be used.


Open the Git perspective, clone the https://github.com/kyrillzotkin/ClassSupplier.git repository, import projects, and launch the **JUnit Plug-in Test** with **Run As...** context menu on **org.classupplier.tests** project.


The progress will be displayed in the **Console** View.

## Headless build
If you want to run a build without launching the Eclipse UI, maybe the Ant CLI will be suffice. It uses Eclipse SDK to run PDE Build and launches **org.eclipse.ant.core.antRunner** application.

First, in Eclipse right-click the `org.classupplier/plugin.xml`, choose **Plug-in Tools > Create Ant Build File**.
 
Then go to http://download.eclipse.org/eclipse/downloads/. Choose version, preferrably the latest stable release. Download the "Eclipse SDK" for your platform and extract to directory. Open the command line `cd` to this dir and execute:


`java -jar eclipse/plugins/org.eclipse.equinox.launcher_<version> -application org.eclipse.ant.core.antRunner -buildfile <path to ClassSupplier repo>/bundles/org.classupplier/build.xml`.


The results of the build should be in `org.classupplier/@dot` folder.

## Troubleshooting
If in the **Console** appears exception like `org.osgi.framework.BundleException: Could not resolve module`, open the **Run Configurations**, select your launch configuration, go to **Plug-ins** tab, and in drop-down list **Launch with** select "plug-ins selected below only" instead of "all workspace and enabled target plug-ins". Then press the **Deselect All** button, check your plug-in and press the **Add Required Plug-ins** button. Press **Apply**.