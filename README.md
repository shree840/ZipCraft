# ZipCraft 0.1

An original clean-room prototype of a ZIP archive manager, with a portable Windows x64 desktop app and a dependency-free browser app. No original executable or proprietary code was used. ZipCraft is a working title.

## Windows
Double-click ZipCraft-Windows-x64.exe. Open or drop a ZIP archive. Select files with Ctrl/Shift or use Extract all. Choose a destination folder; the app creates a unique subfolder and does not overwrite existing files. The app is unsigned and has not been run on Windows in this development environment. The extraction engine has been tested on Linux.

Build using Go 1.23 or later from the source directory on Windows:

```
go test ./...
go build -trimpath -ldflags="-s -w -H=windowsgui" -o ZipCraft-Windows-x64.exe .
```

Cross-compile on Linux/macOS:

```
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags='-s -w -H=windowsgui' -o ZipCraft-Windows-x64.exe .
```

## Browser
Open ZipCraft.html in a current desktop Chrome or Edge browser. Choose or drop a ZIP, search/select files, use Save to download individual files, or choose Extract all/selected and allow access to a destination folder. No network dependencies. Some browsers or enterprise browser policies disallow filesystem access; individual downloads are the fallback. The page was tested in Chromium for parsing, selection, file downloads, path/symlink blocking and extraction using mock filesystem handles. The actual folder picker needs manual validation on the target machine.

## Limits
ZIP only (Store and Deflate). Native Go engine can read ZIP64; browser parser cannot. No RAR, 7z, split, encrypted archives, creation or modification yet. Browser limits: 1 GiB archive, 512 MiB per extracted file, 2 GiB total per extraction, 10,000 entries. Native limits: 2 GiB per extracted file, 8 GiB total per extraction, 100,000 entries. The browser stores one expanded file in memory; the native engine streams files to disk.

Both engines reject traversal, absolute paths, special file types/symlinks and Windows device names. CRC/size checks are performed for extracted ZIP files. Output paths are new and duplicate files are not overwritten. This is a prototype, not a fully security-audited product. Avoid extracting untrusted archives until reviewed. Neither app runs extracted files automatically.

The original code is provided under the MIT license. Third-party standard libraries and system APIs are subject to their own terms.
