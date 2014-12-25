![logWriter demo](https://github.com/bluejamesbond/Scribe.js/blob/master/__misc/logWriterDemo.png)

* [LogWriter(rootPath)](#logwriterrootpath)
  * [LogWriter.initHistory()](#logwriterinithistory)
  * [LogWriter.createDir(path, callback)](#logwritercreatedirpath-callback)
  * [LogWriter.appendFile(pathToFile, content, callback)](#logwriterappendfilepathtofile-content-callback)
  * [LogWriter.writeFile(pathToFile, content, callback)](#logwriterwritefilepathtofile-content-callback)
  * [LogWriter.newFileHistory(pathToFile)](#logwriternewfilehistorypathtofile)
  * [logWriter.getUser()](#logwritergetuser)
  * [LogWriter.getPath(opt)](#logwritergetpathopt)
  * [LogWriter.getFile(opt)](#logwritergetfileopt)
  * [LogWriter.path(opt)](#logwriterpathopt)
  * [LogWriter.save(log, opt)](#logwritersavelog-opt)
  * [LogWriter.saveOpt(logger)](#logwritersaveoptlogger)
  * [LogWriter.addLogger(logger)](#logwriteraddloggerlogger)

## LogWriter(rootPath)

LogWriter constructor. Highly configurable as all functions are public. See code.

**Param** :

- `rootPath`: String. *Optional* Directory where to save logs. Default `logs`.


###LogWriter.initHistory()
Attach and init the history property.

###LogWriter.createDir(path, callback)
Create a dir if doesn't exist yet.

###LogWriter.appendFile(pathToFile, content, callback)
Append content to file.

###LogWriter.writeFile(pathToFile, content, callback)
Write (erase) content to file.

###LogWriter.newFileHistory(pathToFile)
Save the new file path in history according to date.

###logWriter.getUser()
Util. Return active system user.

###LogWriter.getPath(opt)
Build the path to current logs folder.
Default return `[YYYY]/[MMM]`

###LogWriter.getFile(opt)
Build the filename.
Default `[DD_MM_YY].[loggerName].json`

###LogWriter.path(opt)
Build the full path to file.
Ie. RootPath + getPath() + getFile()

###LogWriter.save(log, opt)
Save a log on disk

###LogWriter.saveOpt(logger)
Save logger opt in root folder

###LogWriter.addLogger(logger)
Call saveOpt().