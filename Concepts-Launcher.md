The Launcher is used to set up an initial OpenSpace installation, or to download files associated with particular "modules". 

The Launcher automatically detects all .scene files in the data/scene folder and extracts the modules that are necessary for each available scene.

Each module can specify required files in three different ways. The files are specified in a file named <module>.data (for example, earth.data for the earth module. The .data file must be a Lua script that returns a map. The available keys are: FileDownload, FileRequest, TorrentFiles. and the value for each key must be a list that specifies a single download instance.

FileDownload: This is a single download file that specifies a URL and a destination to download. The available keys are: URL: The URL from which to download the file Destination: The destination for the file

FileRequest: This specifies multiple files that are interactively specified on a server. This is the main version to download files with the flexibility of having different application versions in place. A download request is automatically generated and sent to a server to retrieve the list of files to download. The available keys are:

- Identifier: The unique identifier for the download Destination: The destination to download the file(s)
- Version: The version of the files that should be downloaded

The default server for managing these requests is: http://openspace.itn.liu.se/data/request . Which an identifier of "1", a destination of "2" and a version of "3", the full request will be: http://openspace.itn.liu.se/data/request?identifier=1&file_version=3&application_version=1

The application version is hardcoded and will change when a breaking change is introduced into OpenSpace.

TorrentFiles: This specifies a list of torrent files that are used to download bigger files. The rule-of-thumb is that files bigger than 100 MB should be specified by creating a torrent file. The OpenSpace server services a torrent so that all torrents are always available. The available keys are:

- File: The torrent file that is used to download
- Destination: The destination to download the files

Each destination can use all of the FileTokens that are specified in the `openspace.cfg` file. If left empty, the module directory is used as a destination instead.