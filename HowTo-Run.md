To use the library, import it to the Eclipse OSGi plug-in's dependencies and satisfy the subsequent ones. Launch the plug-in in workspace with some parent folder.
To use the E4 DI import javax.inject plug-in and place the following code:
  
    @Inject
    ClassSupplier fieldName;  
    //...  
    EPackage result = fieldName.supply(model);  

The result varible will contain generated EPackage. See also [the sample](https://github.com/kirillzotkin/ClassSupplier/tree/master/org.classupplier.incore).

To run the test, install the JDK7 and Eclipse Modeling EPP, Xtend, m2e. Run Eclipse with workspace contained in the parent folder, because the ${../workspace_loc} folder will also be used. Set the Eclipse JRE to JavaSE-7 (in Preferences > Java > Installed JREs), clone the https://github.com/kirillzotkin/ClassSupplier.git repository importing all existing projects, and launch the JUnit Plug-in Test (JUnit version is 4) with Run As... context menu on ClassSupplierTests.java file.