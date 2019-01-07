# Type Hierarchy
Type Hierarchy is a plugin for the IDE developed in the Advanced Programming course in ISCTE. "Pidesco stands for Pedagogical IDE for Software Components and consists of a toy IDE for didactic purposes, useful to exercise component-based software engineering." The Type Hierarchy plugin enables the user to see the opened file (in the Java Editor) in a hierarchy (tree), highlighting it, and also shows the rest of the project's hierarchy. By hierarchy, understand the relations between classes, (Superclass, with a Class child (or multiple) which can have multiple children also, and so on.

Has 1 service:
* HashMap<ClassTreeElement, ArrayList<ClassTreeElement>> getDataFromTree();
   this servire returns the Type Hierarchy main tree data in the form of <Parent, Children> HashMap

And 1 Extension Point:
* run(Composite area,File f, HashMap<ClassTreeElement, ArrayList<ClassTreeElement>> parentsMap)
   the extension point is a sub-area in the plugin area (composite) where the developer may introduce additional information about the File f (opened file), and can use the hierarchy info and add it to the Composite in the form of a List, UML, so on.