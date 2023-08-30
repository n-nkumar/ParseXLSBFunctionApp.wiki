There was a critical issue and a road block which made the whole DigiIP project under question. Issue was ingestion of excel file having ~5MB size of xlsb format which is called Dovamo which is all together is an application in excel having macros and around 13 sheets. Summary Sheet called “Blank – 3U” does contain required data to ingest in Dataverse Dovamo Table. 
We have raised the same with Microsoft having Case 2305180050002078. 

For DigiIP project reading whole Dovamo is not required only “Blank – 3U” sheet data of Row 6, 7 to construct table and move the data to Dataverse DOVAMO table. After going through most of the available options below is the desired and promising solution to resolve the Dovamo upload issue.
Solution Approach: When Power Platform’s Power Flow will upload the Dovamo file. 

It gets stored in the Azure Storage and it triggers the Azure Function. Azure function can be written in Python, C#, Java, etc. Azure Function code which reads Dovamo and creates Blank – 3U. When its available Power Flow will pick the data “Blank – 3U” sheet and injects the data in Dataverse DOVAMO table. 

DigiIP do have Azure@Shell Subscription for Azure Storage to store attachments and Dovamo files. Only Azure Function having C# code to read the Dovamo xlsb format and generate the data required from Blank – 3U. C# code is available in Github repository: [ParseXLSBFunctionApp/ParseXLSBFunction.cs at main · n-nkumar/ParseXLSBFunctionApp (github.com)](https://github.com/n-nkumar/ParseXLSBFunctionApp/blob/main/ParseXLSBFunction.cs)
<img width="467" alt="image" src="https://github.com/n-nkumar/ParseXLSBFunctionApp/assets/136648688/2b4f1087-aa6f-4eb0-bebf-a0c7074f5119">
