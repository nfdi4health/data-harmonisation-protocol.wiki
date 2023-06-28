#### 1 . Collect metadata of the variables 
The first step will be the collection of metadata of the variables required for the three pilot 
projects. For this, we modified the excel template “Standard_DataSchema_Metadata.xlsx”
originally developed by Maelstrom, which on the first two spreadsheets “Read me” and 
“Standard DS metadata” gives instructions on how to fill out each column in the third 
spreadsheet “Variables”, where all necessary information on the variable availability and 
format is inquired (NFDI4Health). We specifically ask the study DHOs to provide alternative 
solutions, if variables are not available in the exact format we are inquiring for (DHOs). This will 
give us the chance to explore alternative harmonisation rules in the next step and, if necessary, 
to resolve questions about the variable metadata of individual studies with the respective DHOs
at this stage. We will ask DHOs to return the filled template within one-month time. A fourth 
spreadsheet “Categories” is also part of the Maelstrom template but was removed for the metadata collection. However, representatives of Use Cases 5.1 and 5.2 will complete this 
information based on the information given by the DHOs in the spreadsheet “Variables”. 

#### 2. Define harmonisation strategy for each variable (task NFDI4Health) 

Based on the filled template “Standard_DataSchema_Metadata.xlsx” Use Cases 5.1 and 5.2 will evaluate the availability and compatibility of the variables across the studies. The aim of the second excel template “Standard_Data_Processing_Elements_Metadata_Original.xlsx”, provided by Maelstrom, is the processing of the collected variable metadata, so that the R program “harmonizR” can handle the input dataset. We will fill out the second excel template (NFDI4Health). The first two spreadsheets “Read me” and “Standard proc. elem. metadata" will give the necessary instructions on how to fill in the third spreadsheet “Processing elements”. This spreadsheet lists all variables (Data schema – DS variables), which were collected with the first excel template, but provides the so-called processing elements in a format which enables the further processing via harmonizR. For this, harmonization rules must be defined, described in the respective column in this spreadsheet. Because variables may vary across studies, and the needed variables and study population may also differ between the three pilot projects, this excel template will be generated per study and per pilot project. At this stage, additional feedback rounds with the studies will take place as needed to check our entries (DHOs). The Use Cases will send the filled document(s) to the DHOs (one per pilot project the DHO is contributing to) together with all other harmonisation documents (see Step 5). 

#### 3. Prepare data dictionaries 

We will prepare a harmonised data dictionary (included variables will be represented in the produced dataset after harmonisation with harmonizR). It can serve as an overview but also later for controlling against the data dictionary produced by harmonizR – to make sure the dataset is exactly as we need it. 

Based on this, we will also prepare data dictionaries, specific to each pilot project and each study (this would give the DHOs guidance on the data that they have to feed into harmonizR). These will be needed by DHOs to create the project-specific datasets containing the source variables we need to derive the harmonised variables. This needs to be study-specific because source variables may differ by study. 

#### 3. Prepare overall and study-specific harmonisation guide   

After we have received all the necessary information about the variables from the studies, a harmonisation guide will be created. Each DHO will receive a study-specific guide containing a list of all variables to be harmonised per pilot project and documentation of the harmonisation process with harmonizR. In case harmonizR does not work in a specific study, this report will contain the necessary instructions to harmonise the variables in their usual statistical program.  
