Each Linux distribution has a different MariaDB Connector/C, and .Build.cs cannot distinguish between Linux distributions, so compilation must be performed according to the specific Linux distribution.

Download MariaDB Connector/C for your Linux: https://mariadb.com/downloads/connectors/connectors-data-access/c-connector/

Place in DataLinkMySQL\Source\ThirdParty\libmariadb, just like:

| Folder | Linux Distribution | Architecture |
| --- | --- | --- |
| rhel8-aarch64 | RedHat Linux 8 | aarch64 |
| rhel8-amd64 | RedHat Linux 8 | amd64 |

Modify DataLinkMySQL.Build.cs, for Linux
```
string LinuxSDKPath = "";

if (Target.Architecture == UnrealArch.Arm64)

{

    LinuxSDKPath = Path.Combine(PluginPath, "Source", "ThirdParty", "libmariadb", "rhel8-aarch64");

}

if (Target.Architecture == UnrealArch.X64)

{

    LinuxSDKPath = Path.Combine(PluginPath, "Source", "ThirdParty", "libmariadb", "rhel8-amd64");

}
```
Replace rhel8-aarch64 and rhel8-amd64 by your folder name.
