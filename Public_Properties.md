DownloadNuget has several Public Properties

**Dir** - The directory where you want to download the Package too is kept in this String.

**DLLs** - All the dll paths from the downloaded package are in this List<string>

**AllFiles** - Every file with path in the nuget package is located in this List<string>

**ErrorMessage** - If there is an error, the message will be found in this string

**UniqueDir** - If set, you cannot use a currently existing directory. It will add a number to the directory and try again. bool

**PackageID** - The Package ID of the nuget target is located in this string

**version** - The version of the nuget package is located in this SemanticVersion type. There is also a public method to set this with a string: **void SetPackageVersion(string)**

**DLLsArray** - the DLLs List converted into an Array

**AllFilesArray** - the AllFiles List converted into an Array.