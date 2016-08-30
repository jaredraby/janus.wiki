#Requirements

**P1 Requirements** 
Must haves.
 
  * Product *must* have a front end with the following:
    * Document upload area
      * User *must* be able to put a file into the system for conversion.
    * Possible file formats
      * System *must* display the possible file types based on the uploaded file.
    * User submission
      * User *must* have the ability to send the selected file and return format to the server for conversion.

      
  * Product *must* have a back end that is capabale of the following:
    * Website
      * Server *must* be capable of hosting the product frontend.
    * Conversion system
      * Capabilty to convert file of format `X` with a request to conversion for format `Y` and return a file of format `Y`
      * Ability to convert between the following formats within the same column:  

  * Website *must* have email information located on it.
  * Website *must* have donate button on it.
      
<center>

| Audio    | Video    | Picture  | Document <sup>1</sup> |
|----------|----------|----------|----------|
| `*.mp3`  | `*.webm` | `*.png`  | `*.doc`  |
| `*.mp4`  | `*.flv`  | `*.img`  | `*.docx` |
| `*.flac` | `*.gif`  | `*.jpeg` | `*.pdf`  |
| `*.raw`  | `*.wav`  |          | `*.txt`  |
| `*.wav`  | `*.avi`  |          | `*.md`   |


<sup>1 </sup> V1 of the product will focus on document -> PDF conversion only.

</center>

      

**P2 Requirements**  
Should haves.

  * *Should* preload document as soon as the file is dropped into the client. Transfer time is not something that the user should be waiting on. All that's needed is the request format after that. Request should come over with the same request ID, so if the document hasn't finished loading, it will not affect the request.
  * *Should* takes folders and convert all files in folder of format `X` into format `Y` and return the folder.
  * Product *should* have a command line API to call for conversion on local machine without using website.

**P3 Requirements**  
May Haves.

  * *May* take folders with multiple formats `A`, `B`,...`N` and offer conversion of each to a single format `Y`.
  * *May* take multiple format `A`, `B`,...`N` and offer conversion of each to corresponding format, return folder of converted formats.
    * i.e. All `A` -> `X`, all `B` -> `Y`, etc
  * *May* use machine learning to convert pdfs to text.