### Create a Folder
aLM_CORE.TestLab.TestLabFolders.Create("Root", "Dummy1");

### Create a folder path (multiple folders)
aLM_CORE.TestLab.TestLabFolders.CreateNewFolderPath("Root\\Dummy1\\Dummy2\\Dummy3\\Dummy4");

### Find folders under a test lab folder
List&lt;String&gt; list = aLM_CORE.TestLab.TestLabFolders.FindChildFolders("Root\\Dummy1");<br/>
foreach (String folderName in list)<br/>
{<br/>
Console.WriteLine("Folder Under Root\\Dummy\\ : " + folderName);<br/>
}<br/>

### Find testsets under test lab folder
TDAPIOLELib.List tdList = aLM_CORE.TestLab.TestLabFolders.FindTestSets("Root\\Dummy1\\Dummy2\\Dummy3\\Dummy4");<br/>
foreach (TDAPIOLELib.TestSet testSet in tdList)<br/>
{<br/>
Console.WriteLine("TestSets under Root\\Dummy1\\Dummy2\\Dummy3\\Dummy4 : " + testSet.Name);<br/>
}<br/>

### Get test lab folder object using path
TDAPIOLELib.TestSetFolder testSetFolder = aLM_CORE.TestLab.TestLabFolders.GetTestSetFolder("Root\\Dummy1\\Dummy2\\Dummy3\\Dummy4");<br/>
Console.WriteLine("Parent Folder name : " + testSetFolder.Father.Name.ToString());<br/>

### Rename a test lab folder
aLM_CORE.TestLab.TestLabFolders.Rename("Root\\Dummy1\\Dummy2\\Dummy3", "Dummy4", "Renamed Dummy4");

### Delete a test lab folder
aLM_CORE.TestLab.TestLabFolders.Delete("Root\\Dummy1\\Dummy2\\Dummy3", "Renamed Dummy4");
