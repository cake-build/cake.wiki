**Note:** The API is subject to change.

### Information

The classes `DirectoryPath` and `FilePath` implement implicit conversion from `System.String`. So where these values are used, a string can be used instead. No need to new up instances of these.

### Cake API

* [Arguments](https://github.com/patriksvensson/cake/wiki#arguments)
* [Globbing](https://github.com/patriksvensson/cake/wiki#globbing)
* [File Copying](https://github.com/patriksvensson/cake/wiki#file-Copying)
* [Directory cleaning](https://github.com/patriksvensson/cake/wiki#directory-cleaning)
* [Directory deleting](https://github.com/patriksvensson/cake/wiki#directory-deleting)
* [Zip](https://github.com/patriksvensson/cake/wiki#zip)
* [MSBuild](https://github.com/patriksvensson/cake/wiki#msbuild)
* [xUnit](https://github.com/patriksvensson/cake/wiki#xunit)
* [NuGet](https://github.com/patriksvensson/cake/wiki#nuget)

####Arguments

```bool HasArgument(string key)```  
```T Argument<T>(string key)```  
```T Argument<T>(string key, T defaultValue)```  

####Globbing

```IEnumerable<FilePath> GetFiles(string pattern)```  
```IEnumerable<DirectoryPath> GetDirectories(string pattern)```  

####File Copying

```void CopyFileToDirectory(FilePath sourceFilePath, DirectoryPath targetDirectoryPath)```  
```void CopyFile(FilePath sourceFilePath, FilePath targetFilePath)```  
```void CopyFiles(string pattern, DirectoryPath targetDirectoryPath)```  
```void CopyFiles(IEnumerable<FilePath> filePaths, DirectoryPath targetDirectoryPath)```  

####Directory cleaning

```void CleanDirectory(DirectoryPath path)```  
```void CleanDirectories(string pattern)```  
```void CleanDirectories(IEnumerable<DirectoryPath> directories)```  

####Directory deleting

```void DeleteDirectory(DirectoryPath path, bool recursive = false)```  
```void DeleteDirectories(IEnumerable<DirectoryPath> directories, bool recursive = false)```  

####Zip

```void Zip(DirectoryPath rootPath, FilePath outputPath)```  
```void Zip(DirectoryPath rootPath, FilePath outputPath, string pattern)```  
```void Zip(DirectoryPath rootPath, FilePath outputPath, IEnumerable<FilePath> filePaths)```

####MSBuild

```void MSBuild(FilePath solution)```  
```void MSBuild(FilePath solution, Action<MSBuildSettings> settings)```

####xUnit

```void XUnit(string pattern)```  
```void XUnit(string pattern, XUnitSettings settings)```  
```void XUnit(IEnumerable<FilePath> assemblies)```  
```void XUnit(IEnumerable<FilePath> assemblies, XUnitSettings settings)```

####NuGet

```void NuGetPack(FilePath nuspecFilePath, NuGetPackSettings settings)```  