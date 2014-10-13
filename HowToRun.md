## Usage
To use the ClassSupplier, [download](https://github.com/kirillzotkin/ClassSupplier/releases) the it, import to the Eclipse OSGi plug-in's dependencies and satisfy the subsequent ones. 
To use the E4 DI, import **javax.inject** and **org.eclipse.e4.core.di** plug-ins and place the following client code:
  
    @Inject
    ClassSupplier classSupplier;  
    //...  
    Artifact artifact = classSupplier.getWorkspace().createArtifact(dynamicEPackage);
    artifact.eAdapters().add(new SupplyNotifier() {

			@Override
			protected void supplyCompleted(EPackage ePackage) {
                            // TODO implement
                            //...
			}
		});
    artifact.produce(new NullProgressMonitor());


The `ePackage` parameter will contain the generated in runtime EPackage. See also the [sample](https://github.com/kirillzotkin/ClassSupplier/tree/master/org.classupplier.incore).

## Tests
To run the tests, install the JDK8 (or 7) and Eclipse with EMF SDK (maybe with Diagram Editor for Ecore (SDK)) and Plug-in Development Environment. Run Eclipse within workspace contained in the parent folder, because ${../workspace_loc} folder will also be used. Set the Eclipse JRE to JavaSE-7 (or 6) (in Preferences > Java > Installed JREs), open the Git perspective, clone the https://github.com/kirillzotkin/ClassSupplier.git repository, import projects, and launch the JUnit Plug-in Test with Run As... context menu on **org.classupplier.test** project. The progress will be displayed in the Console View.