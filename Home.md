# Janus
## Convert what you'd like

Janus is a service that will convert a file of your to any other compatible format. Client facing should be a drag and drop interface where the user picks a file, the server will then display compatible formats and the users picks. Site returns the converted file.


###The How

Janus uses a python based backend and web front end. When a user drags the requested file into the client several things happen:
  
  * The file extension is taken and used in a dictionary, finding the available conversion types the converter supports.
  * The user is then presented with available file extensions which can be selected for a return file format.
  * User hits send, and html request is formatted, and the file and formatting requests are sent.
  
  * Reaching the server, the request is parsed and sent to conversion func.  
  * Taking the input format, the proper command is selected with the data being piped in. 
  * Resulting file is put into an HTML header and sent back to the user.

  
  
###About

I'm learning to develop and shift my career path to software engineering and I needed a project to hone my python / front end skills. This created Janus.
