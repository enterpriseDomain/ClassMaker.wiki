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
To run the tests, install the JDK and Eclipse. Run Eclipse within workspace contained in the parent folder, because ${../workspace_loc} folder will also be used. Open the Git perspective, clone the https://github.com/kyrillzotkin/ClassSupplier.git repository, import projects, and launch the JUnit Plug-in Test with Run As... context menu on **org.classupplier.tests** project. The progress will be displayed in the Console View.