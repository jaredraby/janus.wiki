#Backend Design Doc
##Functionality

###Class Design

**fileConvert**  
On initial HTTP call, a fileConvert object is created and pushed onto a global tracking stack. Each conversion will consist of two network calls; one for the file transfer, one for the file input/out formats. Both calls will have the same identifier and when the initial file call comes through, the directory and identifier will be created. Once the second HTTP POST is received, with the same HTTP identifier, the conversion is started.

  * *directoryPrep*
    * Directory prep creates the directory in the file system. Once the first HTTP request is recieved, this method is called to create the directory where the file should live. This method also calls the identifierCreation method to get a string for the directory creation.
    * Input
      * HTTP Ident - `string`
      * File
    * Output
      * Directory path - `string`
  
  * *identifierCreation*
    * Creates a random indentifier for each each file conversion
    * Input
      * None
    * Output
      * Indentifier - `string`

**type**
Type is the object created that tracks the file, directory location, and format types. 

    
    
**toolChest**  
Methods which do all the work for the file conversion including finding the right path to navigate to the end format and the tools necessary to perform the conversion. This also contains the call for each tool where the files are piped into and out of the file system.

  * *pathSelect*
    * Picks the path that the tool congo should follow
      * Uses Dijkstra's algorithm to find the quickest path to the desired file type.
    * Input
      * Input File Format - `string`
      * Output File Format - `string`
    * Output 
      * PathOutput - `path`  

  * *toolCongo*
    * Loops through the necessary tools to convert the file to the desired output
    * Input
      * File - `string`
      * Input File Format - `string`
      * Output File Format - `string`
    * Output
      * File - `string`

  * *tool*
    * Calls the tool necessary for the current conversion
    * Input
      * File - `string`
      * Tool - `string`
    * Output
      * File - `string`
  
  
  
