### Create a new test
Dictionary<String, String> NewTest = new Dictionary<String, String>();<br/>
NewTest.Add("TS_NAME", "THIS IS DUMMUY TEST");<br/>
NewTest.Add("TS_STATUS", "Ready");<br/>
TDAPIOLELib.Test test = aLM_CORE.TestPlan.Test.Create(NewTest, "Subject\\Dummy1");<br/>

### Add Design Steps with attachments
//Add Design steps<br/>
//Expected Values<br/>
List&lt;String&gt; Expected = new List&lt;String&gt;();<br/>
Expected.Add("Step dummy 1");<br/>
Expected.Add("Step dummy 2");<br/>
<br/>
//Description values<br/>
List&lt;String&gt; Desc = new List&lt;String&gt;();<br/>
Desc.Add("Step dummy 1 Desc");<br/>
Desc.Add("Step dummy 2 Desc");<br/>
<br/>
//Attachments for the design steps<br/>
List&lt;String&gt; Attach = new List&lt;String&gt;();<br/>
Attach.Add(@"C:\Temp\ALMUPLOAD\DOC2.docx");<br/>
Attach.Add(@"C:\Temp\ALMUPLOAD\DOC3.xlsx");<br/>
<br/>
aLM_CORE.TestPlan.Test.AddDesignSteps(test, Desc, Expected, Attach);<br/>

### Uploading multiple attachments to design steps
List&lt;String&gt; Attach = new List&lt;String&gt;();<br/>
Attach.Add(@"C:\Temp\ALMUPLOAD\DOC1.txt");<br/>
Attach.Add(@"C:\Temp\ALMUPLOAD\DOC3.xlsx");<br/>
TDAPIOLELib.DesignStep designStep = aLM_CORE.TestPlan.Test.AddSingleDeignStep(test, "Single Step", "Nothing is expected");<br/>
aLM_CORE.TestPlan.Test.AddAttachmentToDesignStep(designStep, Attach);<br/>

### Add Single Test Parameters
aLM_CORE.TestPlan.Test.AddSingleParameter(test, "BrowserName", "Chrome, IE, Firefox", "Chrome");

### Add Multiple Test Parameters
List&lt;String&gt; ParamName = new List&lt;String&gt;();<br/>
ParamName.Add("Browser");<br/>
ParamName.Add("URL");<br/>

List&lt;String&gt; ParamDescription = new List&lt;String&gt;();<br/>
ParamDescription.Add("Browser for executions");<br/>
ParamDescription.Add("URL to be used");<br/>

List&lt;String&gt; ParamDefaultVal = new List&lt;String&gt;();<br/>
ParamDefaultVal.Add("IE");<br/>
ParamDefaultVal.Add("Http://www.google.com");<br/>

aLM_CORE.TestPlan.Test.AddParameters(test, ParamName, ParamDescription, ParamDefaultVal);<br/>

### Find test Object With test ID
TDAPIOLELib.Test test = aLM_CORE.TestPlan.Test.GetObjectWithID(Convert.ToInt32(test.ID));

### Get Design steps for test
TDAPIOLELib.List tdList = aLM_CORE.TestPlan.Test.GetDesignStepList(test);<br/>
foreach (TDAPIOLELib.DesignStep ODes in tdList)<br/>
{<br/>
Console.WriteLine(ODes.StepDescription + " : " + ODes.StepExpectedResult);<br/>
}<br/>

### Add Attachments to test
List&lt;String&gt; AttachmentsPath = new List&lt;String&gt;();<br/>
AttachmentsPath.Add(@"C:\Temp\ALMUPLOAD\DOC1.txt");<br/>
AttachmentsPath.Add(@"C:\Temp\ALMUPLOAD\DOC3.xlsx");<br/>
AttachmentsPath.Add(@"C:\Temp\ALMUPLOAD\DOC2.docx");<br/>
aLM_CORE.TestPlan.Test.AddAttachment(test, AttachmentsPath);<br/>

### Download Test Attachments
aLM_CORE.TestPlan.Test.DownloadAttachments(test, "C:\\Temp\\ALMDOWNLOAD");

### Delete test attachments by name
aLM_CORE.TestPlan.Test.DeleteAttachmentByName(test, "DOC3.xlsx");

### Delete All test attachments
aLM_CORE.TestPlan.Test.DeleteAllAttachments(test);

### Find the path of the test
Console.WriteLine("Path of test case : " + aLM_CORE.TestPlan.Test.GetPath(test));

### Mark test as template
aLM_CORE.TestPlan.Test.MarkAsTemplate(test);

### Update a field value
aLM_CORE.TestPlan.Test.UpdateFieldValue(test, "TS_STATUS", "Design");

### Delete test
aLM_CORE.TestPlan.Test.Delete(test);

### Find all tests under unattached
TDAPIOLELib.List Tdlist = aLM_CORE.TestPlan.Test.FindUnattachedTests();<br/>
foreach (TDAPIOLELib.Test Otest in Tdlist)<br/>
{<br/>
Console.WriteLine("Tests from unattached : " + Otest.Name);<br/>
}<br/>
