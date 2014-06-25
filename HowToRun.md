To use the ClasSupplier, [download](https://github.com/kirillzotkin/ClasSupplier/releases) it, import to the Eclipse OSGi plug-in's dependencies and satisfy the subsequent ones. 
To use the E4 DI, import **javax.inject**, **org.eclipse.e4.core.di** and **org.eclipse.e4.core.contexts** plug-ins and place the following client code:
  
    @Inject
    ClasSupplier fieldName;  
    //...  
    EPackage result = fieldName.supply(model);  

The `result` varible will contain generated EPackage. See also [the sample](https://github.com/kirillzotkin/ClasSupplier/tree/master/org.classupplier.incore).

To run the tests, install the JDK7 (or 6) and Eclipse with EMF SDK (Diagram Editor for Ecore (SDK) is also recommended), EMF Model Query SDK and m2e. Run Eclipse within workspace contained in the parent folder, because ${../workspace_loc} folder will also be used. Set the Eclipse JRE to JavaSE-7 (or 6) (in Preferences > Java > Installed JREs), clone the https://github.com/kirillzotkin/ClasSupplier.git repository importing projects, and launch the JUnit Plug-in Test with Run As... context menu on /org.classupplier.test/src/org/classupplier/test/ClasSupplierTests.java file. You will see the progress in console.