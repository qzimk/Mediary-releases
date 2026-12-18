# 校验和归档

每个正式上传的产物在这里留一份 SHA-256，文件名 = `<语义版本>.sha256`，内容与 Release 资产里的 `SHA256SUMS.txt` **逐字一致**（两空格分隔）：

```
<64 位十六进制>  Mediary-<版本>-win-x64.zip
<64 位十六进制>  Mediary-<版本>-linux-x64.tar.gz
<64 位十六进制>  Mediary-<版本>-macos-arm64.zip
```

生成（Windows）：

```powershell
Get-ChildItem .\dist\*.zip, .\dist\*.tar.gz | ForEach-Object {
  "{0}  {1}" -f (Get-FileHash $_.FullName -Algorithm SHA256).Hash.ToLower(), $_.Name
} | Set-Content ".\checksums\<版本>.sha256" -Encoding Ascii
```

生成（Linux / macOS）：

```bash
cd dist && shasum -a 256 Mediary-<版本>-* > ../checksums/<版本>.sha256
```

## 当前状态

`0.1.0-alpha.1` 的产物尚未上传，本目录暂空。产物就绪后补 `0.1.0-alpha.1.sha256`，并同步 `docs/index.html` 里 `RELEASE` 常量的 `sha256` 字段。
