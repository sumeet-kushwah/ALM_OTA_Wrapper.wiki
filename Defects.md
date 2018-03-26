### Create a defect
//You will have to add all mandatory fields here<br/>
Dictionary<String, String> defectDetails = new Dictionary<string, string>();<br/>
defectDetails.Add("BG_SUMMARY", "Defect created using Automation");<br/>
defectDetails.Add("BG_SEVERITY", "3");<br/>
defectDetails.Add("BG_DETECTED_BY", "ALMUSER");<br/>
TDAPIOLELib.Bug bug = aLM_CORE.Defect.Create(defectDetails);<br/>

### Count all defects
aLM_CORE.Defect.CountAll()

### Find defect details
TDAPIOLELib.Recordset ORec = aLM_CORE.Defect.GetAllDetails(bug);<br/>
Console.WriteLine("Writing all Database field names and values...");<br/>
for (int i = 0; i < ORec.RecordCount; i++)<br/>
{<br/>
for (int j = 0; j < ORec.ColCount; j++)<br/>
{<br/>
Console.WriteLine(ORec.ColName[j] + "--" + ORec[j]);<br/>
}<br/>
ORec.Next();<br/>
}<br/>

### Link defect to test
aLM_CORE.Defect.LinkDefectToTest(test, bug, "Linking defect to test");

### Link defect to test set
aLM_CORE.Defect.LinkDefectToTestSet(testSet, bug, "Test Set to Bug Linked");

### Link defect to test instance under a test set
TDAPIOLELib.TSTest tSTest = aLM_CORE.TestLab.TestSet.AddTest(testSet, test);<br/>
aLM_CORE.Defect.LinkDefectToTestSetTest(tSTest, bug, "Test Set Test to Bug Linked");<br/>

### Find Linked defects to a test
TDAPIOLELib.List list = aLM_CORE.Defect.GetLinkedDefectsToTest(test);<br/>
foreach (TDAPIOLELib.Bug bug1 in list)<br/>
{<br/>
Console.WriteLine("Defect Attached to test is : " + bug1.Summary);<br/>
}<br/>

### Find defects linked to test set
list = aLM_CORE.Defect.GetLinkedDefectsToTestSet(testSet);<br/>
foreach (TDAPIOLELib.Bug bug1 in list)<br/>
{<br/>
Console.WriteLine("Defect Attached to testset is : " + bug1.Summary);<br/>
}<br/>

### Find defects linked to test instances under test set
list = aLM_CORE.Defect.GetLinkedDefectsToTestSetTest(tSTest);<br/>
foreach (TDAPIOLELib.Bug bug1 in list)<br/>
{<br/>
Console.WriteLine("Defect Attached to testset test is : " + bug1.Summary);<br/>
}<br/>

### Add attachments to defects
List&lt;String&gt; Attach = new List&lt;String&gt;();<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC1.txt");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC2.docx");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC3.xlsx");<br/>
aLM_CORE.Defect.AddAttachment(bug, Attach);<br/>

### Download all attachments
aLM_CORE.Defect.DownloadAttachments(bug, "C:\\Temp\\ALMDOWNLOAD");

### Delete attachment by name
aLM_CORE.Defect.DeleteAttachmentByName(bug, "DOC2.docx");

### Delete all attachments
aLM_CORE.Defect.DeleteAllAttachments(bug);

### Update field value
aLM_CORE.Defect.UpdateFieldValue(bug, "BG_STATUS", "Closed");
 
### Find defect with ID
bug = aLM_CORE.Defect.GetObjectWithID(Convert.ToInt32(bug_ID));

### Delete a defect
aLM_CORE.Defect.Delete(bug);