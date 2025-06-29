# 🧹 **Uninstalling Tizen Studio CLI and Related Files**
🛠️ **Tizen Studio CLI** does **not register itself with Windows**, so it doesn’t include an uninstaller. To completely remove it, manually delete the following folders:

📁 `%LocalAppData%\Programs\TizenStudioCli`   
➡️ _Main Tizen Studio CLI files._

📁 `%LocalAppData%\Programs\TizenStudioCli-data`   
➡️ _Associated data files for the CLI._

📁 `%LocalAppData%\SamsungJellyfinInstaller`   
➡️ _Folder used for downloading WGT files._

📁 `%USERPROFILE%\.tizen`   
➡️ _User-specific Tizen configuration and certificate profiles._

🧼 After removing these folders, the Tizen CLI and all related components will be fully removed from your system.