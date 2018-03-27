### Create a Cycle
Dictionary<String, String> releaseDetails = new Dictionary<string, string>();<br/>
TDAPIOLELib.ReleaseFolder releaseFolder = aLM_CORE.Releases.ReleaseFolders.Create("Releases", "Dummy1");<br/>
releaseDetails.Add("REL_NAME", "Release1");<br/>
releaseDetails.Add("REL_START_DATE", DateTime.Now.ToShortDateString());<br/>
releaseDetails.Add("REL_END_DATE", DateTime.Now.AddDays(10).ToShortDateString());<br/>
TDAPIOLELib.Release release = aLM_CORE.Releases.Release.Create(releaseDetails, aLM_CORE.Releases.ReleaseFolders.GetPath(releaseFolder));<br/>
TDAPIOLELib.Cycle cycle = aLM_CORE.Releases.Cycle.Create("Cycle1", release.StartDate, release.EndDate, release);<br/>

### Add attachments
List<String> Attach = new List<String>();<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC1.txt");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC2.docx");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC3.xlsx");<br/>
aLM_CORE.Releases.Cycle.AddAttachment(cycle, Attach);<br/>

### Download attachments
aLM_CORE.Releases.Cycle.DownloadAttachments(cycle, "C:\\Temp\\ALMDOWNLOAD");

### Delete Attachments by name
aLM_CORE.Releases.Cycle.DeleteAttachmentByName(cycle, "DOC1.txt");

### Delete all attachments
aLM_CORE.Releases.Cycle.DeleteAllAttachments(cycle);

### Get all Cycle details
TDAPIOLELib.Recordset ORec = aLM_CORE.Releases.Cycle.GetAllDetails(cycle);<br/>
for (int i = 0; i < ORec.RecordCount; i++)<br/>
{<br/>
for (int j = 0; j < ORec.ColCount; j++)<br/>
{<br/>
Console.WriteLine(ORec.ColName[j] + "--" + ORec[j]);<br/>
}<br/>
ORec.Next();<br/>
}<br/>

### Find release for Cycle
TDAPIOLELib.Release release = aLM_CORE.Releases.Cycle.GetRelease(cycle);
Console.WriteLine(release.Name);

### Delete a Cycle
aLM_CORE.Releases.Cycle.Delete(cycle);
