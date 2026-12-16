# DotNetZip - C# Examples

Here are a bunch of examples in C# that illustrate how to use the library.

There are a few complete, working example applications shipped in the source code distribution.

---

Create a zip file, and add items to it.

**Add Items 1**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    zip.AddFile("ReadMe.txt");
    zip.AddFile("Resume.doc");
    zip.AddFile("Portrait.png");
    zip.Save("Package.zip");
  }
```

---

Add items to a zip file, using Zip 2.0 encryption, and the same password for all items.

**Add Items 2**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    zip.Password= "123456!";
    zip.AddFile("ReadMe.txt");
    zip.AddFile("7440-N49th.png");
    zip.AddFile("2005_Annual_Report.pdf");
    zip.Save("Backup.zip");
  }
```

---

Add files to a zip file, using Zip 2.0 encryption, and different passwords for different files.

**Add items 3**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    zip.AddFile("ReadMe.txt"); // no password for this one
    zip.Password= "123456!";
    zip.AddFile("7440-N49th.png");
    zip.Password= "!Secret1";
    zip.AddFile("2005_Annual_Report.pdf");

    zip.Save("Backup.zip");
  }
```

Create a zip archive, and add files to it, using WinZip-compatible AES 256-bit encryption for one of the files.

**Add items 4**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    zip.AddFile("ReadMe.txt"); // no password for this one
    zip.Password= "Cool.Hand.Luke!";
    zip.Encryption= EncryptionAlgorithm.WinZipAes256;
    zip.AddFile("Rawdata-2008-12-18.csv");
    zip.Save("Backup-AES-Encrypted.zip");
  }
```

---

Create a zip, and add a file, telling the library to not use compression when adding in the file. This makes sense with previously-compressed files such as those in .mp3 format. The Deflate algorithm can actually increase the size of a data stream that has already been compressed. The DotNetZip library intelligently turns off compression for those files that get bigger with compression, but the ForceNoCompression property allows you to do it explicitly.

**No Compression**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    zip.ForceNoCompression = true;
    zip.AddFile(@"MyMusic\Handel\Messiah-01.mp3");
    zip.Save(ZipFileToCreate);
  }
```

---

Zip up an entire directory, recursively. Use unicode to encode entries in the archive, for those files in that directory tree that have characters outside the ANSI range. Finally, specify a comment on the zip archive when creating it. (Be careful using Unicode - it is not widely supported by other zip utilities)

**Zip a directory**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    zip.UseUnicode= true;  // utf-8
    zip.AddDirectory(@"MyDocuments\ProjectX");
    zip.Comment = "This zip was created at " + System.DateTime.Now.ToString("G") ;
    zip.Save(ZipFileToCreate);
  }
```

---

Zip up an entire directory, recursively. Use the "big5" encoding for those files in that directory tree that have chinese characters.

**Zip a directory 2**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    zip.Encoding = System.Text.Encoding.GetEncoding("big5"); // chinese
    zip.AddDirectory(@"MyDocuments\ProjectX");
    zip.Save(ZipFileToCreate);
  }
```

---

Zip up an file, using the ZIP64 extensions if necessary to support large files.

**Zip64**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    zip.UseZip64WhenSaving = Zip64Option.AsNecessary;
    zip.AddFile(@"RawData-HugeFile-13800.dat");
    zip.Save(ZipFileToCreate);
  }
```

---

Zip up a set of files, each protected by the same password. Also, explicitly override the last modified time for all of the files as they are stored in the zip archive.

**Set Last Modified time**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    zip1.Password = Password;
    System.DateTime Timestamp = new System.DateTime(2008,05,30,12,0,0);
    String[] filenames = System.IO.Directory.GetFiles("ProjectDocuments");
    foreach (String f in filenames)
    {
      ZipEntry e = zip.AddFile(f, "docs");
      e.LastModified = Timestamp;
    }
    zip.Comment = "This zip was created at " + System.DateTime.Now.ToString("G") ;
    zip.Save(ZipFileToCreate);
  }
```

---

Zip up a set of files and directories, and re-map them into a different directory hierarchy in the zip file.

**remap directories**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    // files in the filesystem like MyDocuments\ProjectX\File1.txt , will be stored in the zip archive as  backup\File1.txt
    zip.AddDirectory(@"MyDocuments\ProjectX", "backup");
    // files in the filesystem like MyMusic\Santana\OyeComoVa.mp3, will be stored in the zip archive as  tunes\Santana\OyeComoVa.mp3
    zip.AddDirectory("MyMusic", "tunes");
    // The Readme.txt file in the filesystem will be stored in the zip archive as documents\Readme.txt
    zip.AddDirectory("Readme.txt", "documents");

    zip.Comment = "This zip was created at " + System.DateTime.Now.ToString("G") ;
    zip.Save(ZipFileToCreate);
  }
```

---

Add content obtained from a stream (MemoryStrean, FileStream, etc) into a zip archive. Also, add a comment to the entry that was added from the stream.

**Streams**

```csharp
  using (ZipFile zip = new ZipFile())
  {
    ZipEntry e= zip.AddEntry("Content-From-Stream.bin", StreamToRead);
    e.Comment = "The content for entry in the zip file was obtained from a stream";
    zip.AddFile("Readme.txt");
    zip.Save(ZipToCreate);
  }
```

---

Open an existing zip file, remove an entry from it, and save the archive. This was first supported in v1.5 of the library.

**Remove an entry**

```csharp
  using (ZipFile zip = ZipFile.Read(ExistingZipFile))
  {
    // use the indexer to remove the file from the zip archive
    zip["Readme.txt"] = null;
    zip.Comment = "This archive has been modified from its original version. Some files have been removed.";
    zip.Save();
  }
```

---

Open an existing zip file, rename an entry, then save it. This was first supported in v1.7 of the library.

**Rename**

```csharp
 int renameCount = 0;
 using (ZipFile zip2 = ZipFile.Read(ExistingZipFile))
 {
    foreach (ZipEntry e in zip2)
    {
      if (e.FileName.EndsWith(".txt"))
      {
         var newname = "renamed_files\\" + e.FileName;

         e.FileName = newname;
         e.Comment = "renamed";
         renameCount++;
      }
    }
    zip2.Comment = String.Format("This archive has been modified. {0} files have been renamed.", renameCount);
    zip2.Save();
 }
```

---

Extract all files from a zip archive:

**Extract 1**

```csharp
  using (ZipFile zip = ZipFile.Read(ExistingZipFile))
  {
    foreach (ZipEntry e in zip)
    {
      e.Extract(TargetDirectory);
    }
  }
```

---

The default behavior of extraction is to NOT overwrite existing files. In this example, the app Extracts all files, and overwrites existing files in the filesystem:

**Extract 2**

```csharp
  using (ZipFile zip = ZipFile.Read(ExistingZipFile))
  {
    foreach (ZipEntry e in zip)
    {
      e.Extract(TargetDirectory, true);  // overwrite == true
    }
  }
```

---

Extract an entry from the zip archive into a previously-opened stream:

**Extract 3**

```csharp
  using (ZipFile zip = ZipFile.Read(ExistingZipFile))
  {
    ZipEntry e = zip["MyReport.doc"];
    e.Extract(OutputStream);
  }
```

---

Extract an Entry that was encrypted with a password, into the specified base directory:

**Extract 4**

```csharp
  using (ZipFile zip = ZipFile.Read(ExistingZipFile))
  {
    ZipEntry e = zip["TaxInformation-2008.xls"];
    e.ExtractWithPassword(BaseDirectory, Password);
  }
```

---

List all the entries in a zip file:

**List 1**

```csharp
  using (ZipFile zip = ZipFile.Read(ExistingZipFile))
  {
    foreach (ZipEntry e in zip)
    {
      if (header)
      {
        System.Console.WriteLine("Zipfile: {0}", zip.Name);
        if ((zip.Comment != null) && (zip.Comment != ""))
          System.Console.WriteLine("Comment: {0}", zip.Comment);
        System.Console.WriteLine("\n{1,-22} {2,8}  {3,5}   {4,8}  {5,3} {0}",
                                 "Filename", "Modified", "Size", "Ratio", "Packed", "pw?");
        System.Console.WriteLine(new System.String('-', 72));
        header = false;
      }
      System.Console.WriteLine("{1,-22} {2,8} {3,5:F0}%   {4,8}  {5,3} {0}",
                               e.FileName,
                               e.LastModified.ToString("yyyy-MM-dd HH:mm:ss"),
                               e.UncompressedSize,
                               e.CompressionRatio,
                               e.CompressedSize,
                               (e.UsesEncryption) ? "Y" : "N");

    }
  }
```

---

Read in zip archive content from a stream, and extract the content for one entry to another stream. In this example, the filename "NameOfEntryInArchive.doc", refers only to the name of the entry within the zip archive. A file by that name is not created in the filesystem. The I/O is done strictly with the given streams.

**Stream 1**

```csharp
  using (ZipFile zip = ZipFile.Read(InputStream))
  {
    zip.Extract("NameOfEntryInArchive.doc", OutputStream);
  }
```

---

Create a zip dynamically within an ASP.NET postback method, then download that zipfile to the requesting browser through Response.OutputStream. This works in DotNetZip v1.5 and later.

**ASP.NET 1**

```csharp
public void btnGo_Click (Object sender, EventArgs e)
{
  Response.Clear();
  String ReadmeText= "This is a zip file dynamically generated at " + System.DateTime.Now.ToString("G");
  string filename = System.IO.Path.GetFileName(ListOfFiles.SelectedItem.Text) + ".zip";
  Response.ContentType = "application/zip";
  Response.AddHeader("content-disposition", "filename=" + filename);

  using (ZipFile zip = new ZipFile())
  {
    zip.AddFile(ListOfFiles.SelectedItem.Text, "files");
    zip.AddStringAsFile(ReadmeText, "Readme.txt", "");
    zip.Save(Response.OutputStream);
  }

  Response.End();
}
```

---

Create a zip with a single entry, obtaining the content for that entry from a string. Attach a comment to that entry. Specify the name of the zip file at the time of save.

**Content from String**

```csharp
  string content = "......whatever....";
  using (ZipFile zip = new ZipFile())
  {
    ZipEntry e = zip.AddEntry("README.txt", content);
    e.Comment = "This entry in the zip archive was created from a string.";
    zip.Save("archive-2008july12.zip");
  }
```

---

Open an existing zip archive and modify it: update one entry, remove another, and rename a third. Update the comment on the archive as well.

**Update a Zip**

```csharp
  using (ZipFile zip = ZipFile.Read("ExistingArchive.zip"))
  {
    ZipEntry e = zip["README.txt"];
    e.RemoveEntry();

    // for this entry, update the archive  with content from the filesystem
    zip.UpdateItem("Portfolio.doc");

    // update the filename of an entry
    e = zip["Table1.jpg"];
    e.FileName = "Figure1.jpg";

    zip.Comment = "This zip archive was updated " + System.DateTime.ToString("G");
    zip.Save();
  }
```
