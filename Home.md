**Note:** The API is subject to change.

### Information

The classes `DirectoryPath` and `FilePath` implement implicit conversion from `System.String`. So where these values are used, a string can be used instead. No need to new up instances of these.

### Cake API

* [Arguments](https://github.com/cake-build/cake/wiki#arguments)
* [Globbing](https://github.com/cake-build/cake/wiki#globbing)
* [File Copying](https://github.com/cake-build/cake/wiki#file-Copying)
* [Directory cleaning](https://github.com/cake-build/cake/wiki#directory-cleaning)
* [Directory deleting](https://github.com/cake-build/cake/wiki#directory-deleting)
* [Zip](https://github.com/cake-build/cake/wiki#zip)
* [MSBuild](https://github.com/cake-build/cake/wiki#msbuild)
* [xUnit](https://github.com/cake-build/cake/wiki#xunit)
* [NUnit](https://github.com/cake-build/cake/wiki#nunit)
* [MSTest](https://github.com/cake-build/cake/wiki#mstest)
* [NuGet](https://github.com/cake-build/cake/wiki#nuget)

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

####NUnit

```void NUnit(string pattern)```  
```void NUnit(string pattern, NUnitSettings settings)```  
```void NUnit(IEnumerable<FilePath> assemblies)```  
```void NUnit(IEnumerable<FilePath> assemblies, NUnitSettings settings)```

####MSTest

```void MSTest(string pattern)```  
```void MSTest(string pattern, MSTestSettings settings)```  
```void MSTest(IEnumerable<FilePath> assemblies)```  
```void MSTest(IEnumerable<FilePath> assemblies, MSTestSettings settings)```

####NuGet

```void NuGetPack(FilePath nuspecFilePath, NuGetPackSettings settings)```  