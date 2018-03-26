### Creating a Folder
TDAPIOLELib.TestFolder parent = aLM_CORE.TestPlan.TestFolders.Create("Subject", "Dummy1");

### Creating Mutiple folders
aLM_CORE.TestPlan.TestFolders.CreateNewFolderPath("Subject\\Dummy1\\Dummy2\\Dummy3");

### Find Child Folder Names
List<String> list = aLM_CORE.TestPlan.TestFolders.GetChildFolderNames("Subject\\Dummy1");<br/>
foreach (String folderName in list) <br/>
{<br/>
       Console.WriteLine("Folder Found under Subject\\Dummy1 : " + folderName);<br/>
}<br/>

### Get TestFolder Object using Folder path
parent = aLM_CORE.TestPlan.TestFolders.GetFolderObject("Subject\\Dummy1\\Dummy6");<br/>
Console.WriteLine("Count of folders under this folder is : " + parent.TestFolderFactory.NewList("").Count);<br/>

### Find Tests Under a Folder
TDAPIOLELib.List Tdlist = aLM_CORE.TestPlan.TestFolders.GetTests("Subject\\Dummy1\\Dummy6");<br/>
foreach (TDAPIOLELib.Test test in Tdlist)<br/>
{<br/>
Console.WriteLine("Test Found under Subject\\Dummy1\\Dummy6 : " + test.Name);<br/>
}<br/>

### Rename a Folder
aLM_CORE.TestPlan.TestFolders.Rename("Subject\\Dummy1\\Dummy6\\Dummy7", "Renamed7"); //Dummy7 Folder will be renamed ro Renamed7<br/>

### Find All tests recursively (Including tests under any child folders)
TDAPIOLELib.List Tdlist = aLM_CORE.TestPlan.TestFolders.GetTestsRecurcively("Subject\\Dummy1\\Dummy6");<br/>
foreach (TDAPIOLELib.Test test in Tdlist)<br/>
{<br/>
Console.WriteLine("After Renaming Folder Test Found Name : " + test.Name + ", Path : " + aLM_CORE.TestPlan.Test.GetPath(test));<br/>
}<br/>

### Delete a folder
aLM_CORE.TestPlan.TestFolders.Delete("Subject\\Dummy1\\Dummy6\\Renamed7", true);//Delete the folder and move tests to unattached
