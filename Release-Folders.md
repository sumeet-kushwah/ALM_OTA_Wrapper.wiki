### Create a folder
TDAPIOLELib.ReleaseFolder releaseFolder = aLM_CORE.Releases.ReleaseFolders.Create("Releases\\Dummy1", "Dummy2");

### Create a folder path (Multiple Folders)
TDAPIOLELib.ReleaseFolder releaseFolder1 = aLM_CORE.Releases.ReleaseFolders.CreateNewFolderPath("Releases\\Dummy1\\Dummy2\\Dummy3\\Dummy4\\Dummy6");

### Add attachments to release folders
List&lt;String&gt; Attach = new List&lt;String&gt;();<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC1.txt");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC2.docx");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC3.xlsx");<br/>
aLM_CORE.Releases.ReleaseFolders.AddAttachment(releaseFolder, Attach);<br/>

### Delete attachment by name
aLM_CORE.Releases.ReleaseFolders.DeleteAttachmentByName(releaseFolder, "DOC1.txt");<br/>

### Delete all attachments
aLM_CORE.Releases.ReleaseFolders.DeleteAllAttachments(releaseFolder);<br/>

### Get child folder names
foreach (String folderNames in aLM_CORE.Releases.ReleaseFolders.GetChildFolderNames("Releases"))<br/>
{<br/>
Console.WriteLine(folderNames);<br/>
}<br/>

### Get child folder objects
foreach (TDAPIOLELib.ReleaseFolder releasef in aLM_CORE.Releases.ReleaseFolders.GetChildFolders(aLM_CORE.Releases.ReleaseFolders.GetNodeObject("Releases\\Dummy1\\Dummy2\\Dummy3\\Dummy4")))<br/>
{<br/>
Console.WriteLine(releasef.Name);<br/>
}<br/>

### Get Child folder object with name
TDAPIOLELib.ReleaseFolder releaseFolder1 = aLM_CORE.Releases.ReleaseFolders.GetChildFolderWithName(aLM_CORE.Releases.ReleaseFolders.GetNodeObject("Releases\\Dummy1"), "Dummy2");

### Get path of release folder
TDAPIOLELib.ReleaseFolder releaseFolder1 = aLM_CORE.Releases.ReleaseFolders.GetChildFolderWithName(aLM_CORE.Releases.ReleaseFolders.GetNodeObject("Releases\\Dummy1"), "Dummy2");<br/>
Console.WriteLine("Path of the releaseFolder1 : " + aLM_CORE.Releases.ReleaseFolders.GetPath(releaseFolder1));

### Rename a release folder
aLM_CORE.Releases.ReleaseFolders.Rename(releaseFolder1, "Dummy Renamed");

### Find releases under folder
foreach (TDAPIOLELib.Release release in aLM_CORE.Releases.ReleaseFolders.GetReleases(aLM_CORE.Releases.ReleaseFolders.GetNodeObject("Releases\\Dummy")))<br/>
{<br/>
Console.WriteLine("Release Name : " + release.Name);<br/>
}<br/>

### Delete a release folder
aLM_CORE.Releases.ReleaseFolders.Delete("Releases\\Dummy1", "Dummy2");
