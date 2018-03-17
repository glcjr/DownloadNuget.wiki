DownloadNuget has several Public Methods

**DLNuget()** 

The default constructor. Sets everything to their default values.

This is the constructor to use if you will be including an already downloaded nuget package.

**DLNuget(string packageID, string vers = null, string dir = null, bool uniquedir = true)** 

This is the constructor to use when you know the package id that you want to download.
* packageID - Sets the Name of the PackageID to be downloaded
* vers - This is the version you want to download. Defaults to Latest released reversion
* dir - Sets the directory where you want the downloaded Nuget to be unpacked. Default is a random temporary location.
* uniquedir - Sets whether the directory needs to be unique. This will cause the directory to have a number appended until it is unique

You can only delete a unique directory.

**int RetrievePackage()** 

This retrieves the package from Nuget. It installs the package in the directory assigned to Dir. 

It returns the number of DLLs it found in the package

**async Task<int> RetrievePackageAsync()** 

This does the same as RetrievePackage only it does it asynchronously.

**int RetrieveLocalPackage(string dir)** 
* dir - this is the directory where the local copy is housed.

This retrives a local package that has already been downloaded. 

It fills the DLLs Lists and returns the number of DLLs it found

**async Task<int> RetriveLocalPackageAsync(string dir)** 

The asynchronous equivalent of RetrieveLocalPackage

**bool Remove()** 

This deletes the directory and all files of package that was downloaded and used.
It will only work on unique directories

It returns true if the directory is deleted. 

False if it failed. Reason will be in ErrorMessage.

**void SetPackageVersion(string vers = null)**

This sets the version of the Nuget package you want to download.
* vers - the version to be downloaded. Stored in version

**void UseTempDirectory()**

This causes the nuget package to be downloaded into temporary directory created with a random name under AppData and Temp.

**List<string> GetAllVersions()**

This retrieves from nuget all the available released versions of a package.

It returns the information in a sorted list so the latest version is last in the list.

**string GetDirectory()**

Returns the string that is in the Dir variable.
