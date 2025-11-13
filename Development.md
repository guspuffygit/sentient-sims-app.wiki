## Trait Mapping
#### Prerequisites
1. [Install Sims 4 Studio](https://sims4studio.com/thread/2286/installing-running-sims-4-studio)

#### Exporting Traits
1. Open Sims 4 Studio
1. Content Management > Merge Packages
1. Drag and drop all .package files from the mod that has the traits that you want to map
1. Click Merge
1. Save as mod-name-merged
1. Open the mod-name-merged.package in Sims 4 Studio
1. Click the "Type" column to sort by Type
1. Click the first "Trait Tuning" and Shift + Click to select all of the "Trait Tuning" rows]
1. Click Batch Export button at the bottom
1. Create a new folder with a name like "SomeModTraits"
1. The File name will say Export.binary, leave that as-is and click "Save" in that folder
1. Once its completed, there should be a bunch of XML files in this directory
1. Go back in Sims 4 Studio and find the "String Table" type of English and select it
1. In the right window, select the "Text" tab to view the JSON of the string table
1. Highlight all the text with CTRL + A and copy this text to your clipboard with CTRL + C
1. In the folder where you saved the XML, right click > New > Text Document > any name is OK
1. Open the text document in notepad
1. Paste the JSON into the text document
1. File > Save As > Change Save as type: All Files (*.*) > File name: strings.json
1. make sure its `strings.json` or else it wont work
1. Click Save
1. Now you are ready to map the traits in the Sentient Sims App
![image](https://github.com/user-attachments/assets/831986ae-91d6-4012-b773-c9775b2121ff)


#### Mapping Traits
1. Open the Sentient Sims App
1. Enable the debug menu with CTRL + SHIFT + D
1. Open the Traits tab
1. Paste the folder path where you extracted the files into 'S4tk Extracted Path'
1. Click 'Load'
1. It should now show the total number of traits and how many are unmapped `Trait Details - 112 / 1489 - Unmapped: 56`