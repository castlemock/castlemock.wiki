## Max size for uploaded files
The max size for files being uploaded to Castle Mock is currently 20MB. It was previously using the implementation default value which is 1MB, but has been overridden to 20MB since 1.38.

You can still increase the max size if 20MB isn't enough for you. This is done by providing the following property as a JVM argument: server.upload.max-size

Example:

     server.upload.max-size=50MB