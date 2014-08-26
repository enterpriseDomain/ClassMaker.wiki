## Usage
To use the ClassSupplier, [download](https://github.com/kirillzotkin/ClassSupplier/releases) it, import to the Eclipse OSGi plug-in's dependencies and satisfy the subsequent ones. 
To use the E4 DI, import **javax.inject**, **org.eclipse.e4.core.di** and **org.eclipse.e4.core.contexts** plug-ins and place the following client code:
  
    @Inject
    ClassSupplier fieldName;  
    //...  
    EPackage result = fieldName.supply(model);  

The `result` varible will contain generated EPackage. See also [the sample](https://github.com/kirillzotkin/ClassSupplier/tree/master/org.classupplier.incore).

## Tests
To run the tests, install the JDK7 (or 6) and Eclipse with EMF SDK (maybe with Diagram Editor for Ecore (SDK)), EMF Model Query SDK and m2e. Run Eclipse within workspace contained in the parent folder, because ${../workspace_loc} folder will also be used. Set the Eclipse JRE to JavaSE-7 (or 6) (in Preferences > Java > Installed JREs), clone the https://github.com/kirillzotkin/ClassSupplier.git repository importing projects, and launch the JUnit Plug-in Test with Run As... context menu on /org.classupplier.test/src/org/classupplier/test/ClassSupplierTests.java file. You will see the progress in console.