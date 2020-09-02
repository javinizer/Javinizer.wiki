## Command-line Parameters
```powershell
NAME
    Javinizer

SYNOPSIS
    A command-line based tool to scrape and sort your local Japanese Adult Video (JAV) files


SYNTAX
    Javinizer [[-Path] <DirectoryInfo>] [[-DestinationPath] <DirectoryInfo>] [-Recurse] [-Url <Array>] [-Multi]
    [-SettingsPath <FileInfo>] [-Strict] [-MoveToFolder <Boolean>] [-RenameFile <Boolean>] [-Force] [-HideProgress]
    [-Set <Hashtable>] [<CommonParameters>]

    Javinizer [-Find] <PSObject> [-Aggregated] [-Nfo] [-R18] [-R18Zh] [-Dmm] [-Javlibrary] [-JavlibraryZh]
    [-JavlibraryJa] [-Javbus] [-JavbusJa] [-JavbusZh] [-Jav321] [-Set <Hashtable>] [<CommonParameters>]

    Javinizer [-SetEmbyThumbs] [-ReplaceAll] [-Set <Hashtable>] [<CommonParameters>]

    Javinizer [-OpenSettings] [-OpenLog] [-OpenThumbs] [-OpenGenres] [-Set <Hashtable>] [<CommonParameters>]

    Javinizer -UpdateThumbs [-Pages <Array>] [-Set <Hashtable>] [<CommonParameters>]

    Javinizer -Version [<CommonParameters>]

    Javinizer -Help [<CommonParameters>]

```

## Examples
### Configurations
```powershell
# Open the settings file
PS> Javinizer -OpenSettings

# Open the actress thumbnail replacement csv - enabled by 'sort.metadata.thumbcsv', 'sort.metadata.thumbcsv.convertalias'
PS> Javinizer -OpenThumbs

# Open the genre replacement csv - enabled by 'sort.metadata.genrecsv'
PS> Javinizer -OpenGenres

# Open the log file
PS> Javinizer -OpenLog
```

### Sorting JAV files
```powershell
# Sort all JAV files using your input and output locations from your settings file
PS> Javinizer

# Sort a single JAV file
PS> Javinizer -Path 'C:\JAV\Unsorted\ABP-420.mp4' -DestinationPath C:\JAV\Sorted

# Sort a single JAV file using specific URLs
PS> Javinizer -Path 'C:\JAV\Unsorted\ABP-420.mp4' -Url 'http://www.javlibrary.com/en/?v=javlilb54i', 'https://www.r18.com/videos/vod/movies/detail/-/id=118abp00420/'

# Sort all JAV files from a path
PS> Javinizer -Path 'C:\JAV\Unsorted' -DestinationPath 'C:\JAV\Sorted'

# Sort files from a path using multiple threads without trying automatically clean the filename
PS> Javinizer -Path 'C:\JAV\Unsorted' -DestinationPath 'C:\JAV\Sorted' -Multi -Strict

# Sort files from a path recursively using multiple threads with the destination path defined in your settings
PS> Javinizer -Path 'C:\JAV\Unsorted' -Recurse -Multi

# Sort files from a path recursively without moving files to new folders or renaming (commonly used to refresh metadata for already-scraped files)
PS> Javinizer -Path 'C:\JAV\Sorted' -DestinationPath 'C:\JAV\Sorted' -MoveToFolder:$false -RenameFile:$false

# Sort files from a path and specify updated settings from the commmand-line using a hashtable
PS> Javinizer -Path 'C:\JAV\Sorted' -Set @{'sort.download.actressimg' = 1; 'sort.format.file' = '<ID> - <TITLE>'}

# Sort files from a path and specify an external settings file
PS> Javinizer -Path 'C:\JAV\Sorted' -SettingsPath 'C:\JAV\alternateSettings.json'

PS>
```
### Finding JAV data

```powershell
# Find ABP-420 on R18 and Dmm
PS> Javinizer -Find 'ABP-420' -R18 -Dmm

# Find ABP-420 on R18, Javlibrary, and Dmm, and aggregate the data according to the priorities in your settings file
PS> Javinizer -Find 'ABP-420' -R18 -Javlibrary -Dmm -Aggregated

# Find ABP-420 on R18, Javlibrary, and Dmm, and aggregate the data and display the corresponding metadata nfo string
PS> Javinizer -Find 'ABP-420' -R18 -Javlibrary -Dmm -Aggregated -Nfo

### Use individual scraper functions

# Find the URL for ABP-420 on R18 and get the data object
PS> Get-R18Url -Id 'ABP-420' | Get-R18Data

```

### Setting Emby/Jellyfin actor thumbnails
- Define the following settings
  - `emby.url`
  - `emby.apikey`
  - `sort.metadata.nfo.firstnameorder`

```powershell
# View and/or edit the thumbnail csv with any desired actresses
PS> Javinizer -OpenThumbs

# Write thumbnails to actors with missing thumbnails on Emby/Jellyfin
PS> Javinizer -SetEmbyThumbs

# Write thumbnails to all actors on Emby/Jellyfin regardless of if they have a thumbnail or not
PS> Javinizer -SetEmbyThumbs -ReplaceAll
```