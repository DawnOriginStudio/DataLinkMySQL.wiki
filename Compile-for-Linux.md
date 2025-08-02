Each Linux distribution has a different MariaDB Connector/C, and .Build.cs cannot distinguish between Linux distributions, so compilation must be performed according to the specific Linux distribution.

Download MariaDB Connector/C for your Linux: https://mariadb.com/downloads/connectors/connectors-data-access/c-connector/

Place in DataLinkMySQL\Source\ThirdParty\libmariadb, and rename it as:

| Folder | Linux Distribution | Architecture |
| --- | --- | --- |
| rhel8-aarch64 | RedHat Linux 8 | aarch64 |
| rhel8-amd64 | RedHat Linux 8 | amd64 |
| rhel9-aarch64 | RedHat Linux 9 | aarch64 |
| rhel9-amd64 | RedHat Linux 9 | amd64 |
| buster-aarch64 | Debian 10 Buster | aarch64 |
| buster-amd64 | Debian 10 Buster | amd64 |
| bullseye-aarch64 | Debian 11 Bullseye | aarch64 |
| bullseye-amd64 | Debian 11 Bullseye | amd64 |
| bookworm-aarch64 | Debian 12 Bookworm| aarch64 |
| bookworm-amd64 | Debian 12 Bookworm| amd64 |
| focal-aarch64 | Ubuntu 20.04 Focal| aarch64 |
| focal-amd64 | Ubuntu 20.04 Focal| amd64 |
| jammy-aarch64 | Ubuntu 22.04 Jammy| aarch64 |
| jammy-amd64 | Ubuntu 22.04 Jammy| amd64 |
| noble-aarch64 | Ubuntu 24.04 Noble| aarch64 |
| noble-amd64 | Ubuntu 24.04 Noble| amd64 |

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

If your Linux distribution is Ubuntu 22.04:
```
string LinuxSDKPath = "";

if (Target.Architecture == UnrealArch.Arm64)
{
    LinuxSDKPath = Path.Combine(PluginPath, "Source", "ThirdParty", "libmariadb", "jammy-aarch64");
}

if (Target.Architecture == UnrealArch.X64)
{
    LinuxSDKPath = Path.Combine(PluginPath, "Source", "ThirdParty", "libmariadb", "jammy-amd64");
}
```