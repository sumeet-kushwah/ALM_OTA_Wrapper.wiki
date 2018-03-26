### Create a testset
Dictionary<String, String> testSetDetails = new Dictionary<string, string>();<br/>
testSetDetails.Add("CY_CYCLE", "Dummy Test Set");<br/>
TDAPIOLELib.TestSet testSet = aLM_CORE.TestLab.TestSet.Create(testSetDetails, "Root\\Dummy1");<br/>
Console.WriteLine("Test Set created : " + testSet.Name);<br/>

### Add test to test set
aLM_CORE.TestLab.TestSet.AddTest(testSet, test); //test is the object of TDAPIOLELIB.Test.

### Add all tests to test set from a test plan folder
aLM_CORE.TestLab.TestSet.AddAllTestsFromTestFolder(testSet, "Subject\\Dummy2");

### Add Attachments to test set
List&lt;String&gt; Attach = new List&lt;String&gt;();<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC1.txt");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC2.docx");<br/>
Attach.Add("C:\\Temp\\ALMUPLOAD\\DOC3.xlsx");<br/>
aLM_CORE.TestLab.TestSet.AddAttachments(testSet, Attach);<br/>

### Pass all tests under a test set
aLM_CORE.TestLab.TestSet.PassAllTests(testSet);

### Fail all tests under test set
aLM_CORE.TestLab.TestSet.FailAllTests(testSet);

### Get tests instances
TDAPIOLELib.List TSTestList = aLM_CORE.TestLab.TestSet.GetAllTestInstance(testSet);

### Execute a test instance
TDAPIOLELib.List TSTestList = aLM_CORE.TestLab.TestSet.GetAllTestInstance(testSet);<br/>
aLM_CORE.TestLab.TestSet.ExecuteSingleTest(TSTestList[1], "Not Completed");<br/>

### Update Custom execution status
TDAPIOLELib.List TSTestList = aLM_CORE.TestLab.TestSet.GetAllTestInstance(testSet);<br/>
aLM_CORE.TestLab.TestSet.ExecuteSingleTest(TSTestList[1], "Not Completed");<br/>
Console.WriteLine("Executed First test from test set and marked it as Not Completed");<br/>
<br/>
Dictionary<int, String> executionList = new Dictionary<int, String>();<br/>
//Mark all tests as No Run<br/>
//Create the dictionary object for the test set<br/>
foreach (TDAPIOLELib.TSTest tSTest1 in TSTestList)<br/>
{<br/>
executionList.Add(Convert.ToInt32(tSTest1.ID), "No Run");<br/>
}<br/>
aLM_CORE.TestLab.TestSet.ExecuteTests(executionList);<br/>
Console.WriteLine("Changed status of all tests to No Run");<br/>

### Find test set with ID
TDAPIOLELib.TestSet testSet = aLM_CORE.TestLab.TestSet.GetObjectWithID(Convert.ToInt32(testSet.ID));

### Find folder path for test set
aLM_CORE.TestLab.TestSet.GetFolderPath(testSet)

### Find Test instances with ID
TDAPIOLELib.List TSTestList = aLM_CORE.TestLab.TestSet.GetAllTestInstance(testSet);<br/>
TDAPIOLELib.TSTest tSTest = aLM_CORE.TestLab.TestSet.GetTSTestWithID(Convert.ToInt32(TSTestList[2].ID));<br/>
Console.WriteLine("Found Second Test Object from test set : " + tSTest.TestName);<br/>

### Get Run details for test instance
TDAPIOLELib.List TSTestList = aLM_CORE.TestLab.TestSet.GetAllTestInstance(testSet);<br/>
TDAPIOLELib.Run run = aLM_CORE.TestLab.TestSet.GetLastRunDetails(TSTestList[1]);<br/>
Console.WriteLine("Got last run details for test set test : " + run.Name + " : " + run.ID);<br/>

### Remove test instance from test set
TDAPIOLELib.List TSTestList = aLM_CORE.TestLab.TestSet.GetAllTestInstance(testSet);<br/>
aLM_CORE.TestLab.TestSet.RemoveTest(testSet, TSTestList[1]);<br/>

### Remove all test instances from test set
aLM_CORE.TestLab.TestSet.RemoveAllTests(testSet);

### Download test set attachments
aLM_CORE.TestLab.TestSet.DownloadAttachements(testSet, "C:\\Temp\\ALMDOWNLOAD");

### Delete test set attachment by name
aLM_CORE.TestLab.TestSet.DeleteAttachmentByName(testSet, "DOC1.txt");

### Delete all test set attachments
aLM_CORE.TestLab.TestSet.DeleteAllAttachments(testSet);

### Find unattached test sets
TDAPIOLELib.List unattachedTestSetsList = aLM_CORE.TestLab.TestSet.FindUnattachedTestSets();
foreach (TDAPIOLELib.TestSet unattachedTestSets in unattachedTestSetsList)
{
Console.WriteLine(unattachedTestSets.Name);
}

### Update a field value
aLM_CORE.TestLab.TestSet.UpdateFieldValue(testSet, "CY_STATUS", "Closed");

### Delete a test set
aLM_CORE.TestLab.TestSet.Delete(testSet);
