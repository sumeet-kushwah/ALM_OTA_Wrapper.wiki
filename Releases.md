### Create a new release
Dictionary<String, String> releaseDetails = new Dictionary<string, string>();<br/>
TDAPIOLELib.ReleaseFolder releaseFolder = aLM_CORE.Releases.ReleaseFolders.Create("Releases", "Dummy1");<br/>
releaseDetails.Add("REL_NAME", "Release1");<br/>
releaseDetails.Add("REL_START_DATE", DateTime.Now.ToShortDateString());<br/>
releaseDetails.Add("REL_END_DATE", DateTime.Now.AddDays(10).ToShortDateString());<br/>
TDAPIOLELib.Release release = aLM_CORE.Releases.Release.Create(releaseDetails, aLM_CORE.Releases.ReleaseFolders.GetPath(releaseFolder));<br/>

### Add attachments to release
List&lt;String&gt; Attach = new List&lt;String&gt;();<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC1.txt");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC2.docx");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC3.xlsx");<br/>
aLM_CORE.Releases.Release.AddAttachment(release, Attach);<br/>

### Download attachments
aLM_CORE.Releases.Release.DownloadAttachments(release, "C:\\Temp\\ALMDOWNLOAD");

### Delete attachment by name
aLM_CORE.Releases.Release.DeleteAttachmentByName(release, "DOC3.xlsx");

### Delete all attachments
Console.WriteLine("Path of release : " + aLM_CORE.Releases.Release.GetPath(release));

### Get Cycles for release
foreach (TDAPIOLELib.Cycle cycle in aLM_CORE.Releases.Release.GetCycles(aLM_CORE.Releases.ReleaseFolders.GetReleaseByName(aLM_CORE.Releases.ReleaseFolders.GetNodeObject("Releases\\Dummy"), "Test123")))<br/>
{<br/>
Console.WriteLine("Cycle Name : " + cycle.Name);<br/>
}<br/>

### Delete a release
aLM_CORE.Releases.Release.Delete(release);


