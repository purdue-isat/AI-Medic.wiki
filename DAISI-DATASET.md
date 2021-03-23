# Creating the Dataset
## Requirements

Phone
* Phone with Surgical Dataset App installed

Computer
* Hotspot capabilities 
* Network packages interception software (e.g. Fiddler 4) 

## Setting phone and computer for network traffic to be intercepted 
* Make sure computer is connected to WiFi instead of wired connection 
* Open Fiddler4 
* Go to Tools > Options 
* Go to the HTTPS tab, and set the configuration as shown in the following image 
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/1.png" width="300">

* Go to the Connections tab, and set the configuration as shown in the following image 
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/2.png" width="300">

* This configuration will make it such that your computer will listen incoming network requests using the specified port (e.g. 8888) 
* Go to your command line and use the command "ifconfig" to obtain your IPv4 Address. For this example, we will use 192.168.100.17 
* Activate your computer Hotspot sharing 
* With your phone, search for your computer's hotspot and connect to it 

### Phone Settings
* Change the Proxy hostname to your computer's IPv4 Address (192.168.100.17) 
* Change the Proxy port to the one we specified in Fiddler4 (8888) 
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/3.png" width="250">

* Any HTTP web package sent by your phone should appear in Fiddler4 
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/4.png" width="400">

### Understanding Fiddler4 HTTP requests
* Whenever you click in a certain category in Surgical Dataset App, it will generate you a request with the URL `"/parse/classes/Project"`. For this example, we will click the "Obstetrics & Gynecology" category 
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/5.png" width="300">


* Double click the request to open the inspector. Then, select the JSON visualization option.
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/6.png" width="300">

* You can expand the result section in the JSON package. This result section will contain a `N` number of JSON sub elements (specified by the {} symbols), where `N` is the number of procedure in the specified Surgical Dataset App category 
* Each of these subelements contains the meta information of each of the procedures in the specified Surgical Dataset App category, in order. For example, if you expand the first element of this JSON (generated from the "Obstetrics & Gynecology" category) and search for the ProjectName metadata, it should say "Closure of 10-15mm Port Site", which matches the name of the first procedure shown in Surgical Dataset App.
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/8.png" width="300">
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/9.png" width="400">

* Inside of each of these sublements, there is metadata category called tempImages. If you expand this category, it will contain a M number of JSON sub elements (specified by the {} symbols), where M is the number of steps in the specified Surgical Dataset App procedure. For this example, we will access the tempImage inside the "Closure of 10-15mm Port Site" procedure 
* If you expand each of these subelements, it will contain a filename and a URL. This is the URL of the image of the specified step. For this example, open the first subelement inside the tempImages of the "Closure of 10-15mm Port Site" procedure. 
* You can confirm this by copying such URL and opening it in a browser. Afterwards, open the "Closure of 10-15mm Port Site" in Surgical Dataset App. If things were done correctly, the image representing the first step should be the same one you are seeing in the browser. 

* Every time that you access a specific procedure in Surgical Dataset App (e.g. "Closure of 10-15mm Port Site"), Fiddler4 will intercept 3 network packages: `"/parse/classes/Project"`, `"/parse/classes/FileMetaDataForProcedures"`, and `"/parse/classes/FavoriteProjects"`. 
* We are interested in the `"/parse/classes/FileMetaDataForProcedures"` one. You can double click it to visualize it. Remember to do so in JSON visualization mode. For this example, we will access the "Closure of 10-15mm Port Site" procedure again. 
* The JSON will contain a K number of JSON sub elements (specified by the {} symbols), where K is the number of steps in the specified Surgical Dataset App procedure. Note that N and K should be the same (N represents the number of steps (images) in a specified procedure, while K represents the number of steps (captions) in the same specified procedure. 
* Each of these sublements contains a description sublement. This is the caption of the specified step of the specified procedure. 
* You can confirm this checking the step caption in the "Closure of 10-15mm Port Site" in Surgical Dataset App. If things were done correctly, the caption representing the first step should be the same one you are seeing in  Fiddler4. 

### Retrieving Fiddler4  HTTP requests 
* To download speficic HTTP requests using Fiddler4, you need to select the desired package in Fiddler4. For this example, we will focus on one of the `"/parse/classes/Project"` packages.  
* Once selected, go to File > Export Sessions > Selected Sessions. 
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/15.png" width="400">

* Set the files to be saved in as Raw Files. After clicking Next, set the file location where you want it to be saved, and click Export.
* This will create you a folder named Dump-XXX, where XXX is today's date and time. Inside, you will have Y JSON files, where Y is the number of network packages. The name of each JSON file will match the package number in Fiddler4.
* This JSON file contains the same information you were visualizing in Fiddler4.   

### Retrieving Surgical Dataset App's images HTTP Requests using Fiddler4. 

* To download the images of a specific Surgical Dataset App category, click the category in Surgical Dataset App to generate the "/parse/classes/Project" in Fiddler4. Remember that this package contains the information of each procedure in the Surgical Dataset App category, and each procedure contains the URL of each of its steps. 

* Again, for this example we will focus in the "Obstetrics & Gynecology" category. After clicking in Surgical Dataset App, go and select the "/parse/classes/Project" in Fiddler4.  

* Follow the steps in the previous subsection to download the "/parse/classes/Project" HTTP request. This contains the URL of all the images. We will discuss how to extract it later. 

### Retrieving Surgical Dataset App's caption HTTP Requests using Fiddler4. 

* To download the files containing the captions, we will need to manually click into each procedure inside each category of the Surgical Dataset App app. For example, for the "Obstetrics & Gynecology", we will have to manually click the "Closure of 10-15mm Port Site", and then click back. After that, we have to click the "Fourth Degree Laceration Repair, and then click back again. This will continue for all the procedures inside the category. 

* The result of doing this in Fiddler4 will be the original "/parse/classes/Project" for the category (e.g "Obstetrics & Gynecology"), and then the 3 network packages of each procedure: "/parse/classes/Project", "/parse/classes/FileMetaDataForProcedures", and "/parse/classes/FavoriteProjects" 
<img src="https://github.com/anirudhtunga/ai-medic/blob/master/images/daisi/16.png" width="400">

* For each procedure in the category, select only the `"/parse/classes/FileMetaDataForProcedures"` package. 

* Follow the steps in the previous subsection to download the JSON HTTP requests. **IMPORTANT**: Each of the generated JSON files will contain the captions of each procedure (remember that they are ordered, so it is important to click ALL of them in the Surgical Dataset App app. Otherwise, there will be a mismatch between images and captions once extracted. We will discuss how to extract it later. 

### File system organization for data extraction 

* In order for the scripts that extract the data to work without any editions, its better to organize the JSONs using the following approach. In a parent folder, we will download the `split_dataset.py` and `testPOST.py` scripts. Additionally, create a folder to save your data from Fiddler4 into. For this example, we call it "Log_of_POSTs", but this name can me changed as long as it is changed in the "testPOST.py" script too. 

* Inside the "Log_of_POSTs" folder, create a folder for each Surgical Dataset App category that you want to download.
* Inside each of these folders, save the JSON files exported from Fiddler. Save the main JSON (the one extracted from the "/parse/classes/Project" package) as "images.json". The others can be kept with the name they were downloaded.  

### Scripts for dataset creation

We use two python scripts to create DAISI. These scripts currently do not take console input parameters. The parameters than can be changed (e.g. path to folders) are inside of the main function or the script, or after the import section of the code. The two scripts used are: 

`retrieve_dataset.py`: This script constructs the DAISI dataset from the JSON packages downloaded using Fiddler4. First, the script iteratively goes through all the folders representing the medical procedures (e.g. "Obstetrics & Gynecology", "Radiology") and opens all the json files inside of them. Afterwards, it uses three different functions to perform the tasks. The functions are: 

* getImages: This function performs three main tasks. First, the name of all the different procedures inside a category is saved into a text file. This can be used in the future as a reference, but is not required during training or testing of DAISI.  Second, a folder is created for each procedure, each with a 3-digit number (e.g. 001, 002). Finally, the URL of the images of each procedure is extracted from the JSON file and used to download the images from Surgical Dataset App's server. The images are saved into their respective folder, also using a 3-digit number. 

* getTextDescriptions: Each of the JSON files inside the category folder (except the images.json) contains the text descriptions of each procedure. This function opens each of these JSON, extracts the text description, and saves it in the appropriate procedure folder. Do note that this works because of how the number of images and descriptions from Surgical Dataset App for each procedures is ordered. If there was a mistake when downloading Surgical Dataset App's text descriptions (e.g. not clicking one of the procedures inside a category), there will be a mismatch between the number of images and descriptions inside a procedure. 

* createFinalDataset: At this point, we have not check whether each procedure appears only once inside each category. This function iterates through all the folders and create a single DAISI folder that contains all the unique procedures in the categories. This means that after running this function, the final DAISI folder will contain a folder for each unique procedures in all the other folders. 

`split_dataset.py`: This script opens the recently created DAISI folder and automatically creates the training and testing folders. You can control aspects such as how many procedures do you want the test set to have (currently, 10% of the data), or whether you want to build the sets using Inter-procedure or Intra-procedure. 