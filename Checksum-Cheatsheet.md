Ways to calculate checksums:

Linux:

```sh
md5sum FILE
```

Windows PowerShell:

```ps
Get-FileHash FILE -Algorithm MD5
```

Windows Command Line:

```dos
CertUtil -hashfile FILE MD5
```