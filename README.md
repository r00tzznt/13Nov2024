# Audit Lai-Chau

> 12/11/2024 -> 15/11/2024

> Vào CMD:

```ps1
systeminfo >> Hostname.txt
```

> Vào Powershell:

## 01.

```ps1
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\w32time\Parameters" -Name "NtpServer" >> 01_outputPS.txt
```

## 02.

```ps1
Get-CimInstance -ClassName Win32_TimeZone | Select-Object -Property Caption,Bias,StandardName,DaylightName,DaylightBias >> 02_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_TimeZone | Select-Object -Property Caption,Bias,StandardName,DaylightName,DaylightBias >> 02_outputPS.txt
```

## 03.

```ps1
Get-ComputerInfo -Property WindowsProductName,OsVersion,WindowsCurrentVersion,WindowsVersion,OsArchitecture,CsWorkgroup >> 03_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_OperatingSystem | Select-Object -Property Caption, Version, ProductType, OSArchitecture, BuildNumber, Workgroup, Domain >> 03_outputPS.txt
```

## 04.

```ps1
Get-CimInstance -ClassName Win32_QuickFixEngineering | Format-Table -Property HotFixID,Description,InstalledOn -AutoSize | Out-String -Width 4096 >> 04_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_QuickFixEngineering | Select-Object HotFixID, Description, InstalledOn | Format-Table -AutoSize | Out-String -Width 4096 >> 04_outputPS.txt
```

## 05.

```ps1
Get-HotFix | Format-Table -Property HotFixID,Description,InstalledOn -AutoSize | Out-String -Width 4096 >> 05_outputPS.txt
```

## 06.

```ps1
Get-CimInstance -ClassName win32_service  | Format-Table Name, Startname, Startmode, Pathname -AutoSize | Out-String -Width 4096 >> 06_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_Service | Select-Object Name, StartName, StartMode, PathName | Format-Table -AutoSize | Out-String -Width 4096 >> 06_outputPS.txt
```

## 07.

```ps1
Get-LocalUser | Format-Table -Property Name,SID,Enabled,PasswordRequired,PasswordExpires -AutoSize | Out-String -Width 4096 >> 07_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_UserAccount | Select-Object Name, SID, Disabled, PasswordRequired, PasswordExpires | Format-Table -AutoSize | Out-String -Width 4096 >> 07_outputPS.txt
```

## 08.

```ps1
Get-CimInstance -ClassName Win32_UserAccount | Format-Table -Property Name,SID,Disabled,PasswordRequired,PasswordExpires -AutoSize | Out-String -Width 4096 >> 08_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_UserAccount | Select-Object Name, SID, Disabled, PasswordRequired, PasswordExpires | Format-Table -AutoSize | Out-String -Width 4096 >> 08_outputPS.txt
```

## 09.

```ps1
Get-LocalGroup | Format-Table -Property Name,SID -AutoSize | Out-String -Width 4096 >> 09_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_Group | Select-Object Name, SID | Format-Table -AutoSize | Out-String -Width 4096 >> 09_outputPS.txt
```

## 10.

```ps1
Get-CimInstance -ClassName Win32_Group | Format-Table -Property Name,SID -AutoSize | Out-String -Width 4096 >> 10_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_Group | Select-Object Name, SID | Format-Table -AutoSize | Out-String -Width 4096 >> 10_outputPS.txt
```

## 11.

```ps1
$winlogs = @('Application','Security','System','Windows PowerShell','Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational','Microsoft-Windows-PowerShell/Operational','Microsoft-Windows-WMI-Activity/Operational')
Get-WinEvent -ListLog $winlogs -ErrorAction SilentlyContinue | Format-Table LogName,MaximumSizeInBytes,FileSize,RecordCount,LogMode -AutoSize | Out-String -Width 4096 >> 11_outputPS.txt
```

## 12.

```ps1
Get-CimInstance -Namespace root/SecurityCenter2 -ClassName AntivirusProduct -ErrorAction Stop >> 12_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Namespace "root\SecurityCenter2" -Class AntivirusProduct -ErrorAction Stop >> 12_outputPS.txt
```

## 13.

```ps1
Get-CimInstance -ClassName Win32_Share | Format-Table -Property Name,Description,Path,Status -AutoSize | Out-String -Width 4096 >> 13_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_Share | Select-Object Name, Description, Path, Status | Format-Table -AutoSize | Out-String -Width 4096 >> 13_outputPS.txt
```

## 14.

```ps1
Get-SmbShare | Format-Table -Property Name,Description,Path,ShareType,ShareState,CurrentUsers,EncryptData -AutoSize | Out-String -Width 4096 >> 14_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_Share | Select-Object Name, Description, Path | Format-Table -AutoSize | Out-String -Width 4096 >> 14_outputPS.txt
```

## 15.

```ps1
Get-WindowsOptionalFeature -Online -FeatureName smb1protocol >> 15_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_OperatingSystem | Select-Object Caption, BuildNumber, ServicePackMajorVersion >> 15_outputPS.txt
```

## 16.

```ps1
Get-SmbServerConfiguration | Format-List -Property EncryptData,EnableSMB1Protocol,EnableSMB2Protocol,EnableSecuritySignature >> 16_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_OperatingSystem | Select-Object Name, BuildNumber, ProductType | Format-List >> 16_outputPS.txt
```

## 17.

```ps1
netstat -naob -p TCP >> 17_outputPS.txt
```

## 18.

```ps1
netstat -naob -p UDP >> 18_outputPS.txt
```

## 19.

```ps1
Get-CimInstance -ClassName Win32_PnpEntity -ErrorAction SilentlyContinue | Where-Object {($_.DeviceID -like "*hid*") -or ($_.Description -like "*mass*")}| Select-Object -Property DeviceID,Description | Format-Table -AutoSize | Out-String -Width 4096 >> 19_outputPS.txt;
```

lệnh thay thế trên windows7

```ps1
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Enum\HID\*\*' -ErrorAction SilentlyContinue | Select @{Name="DeviceDesc";Expression={($_.DeviceDesc).split(";")[1]}},@{Name="SerialNumber";Expression={($_.PSChildName)}} | Format-Table -AutoSize | Out-String -Width 4096 >> 19_outputPS.txt
```

## 20.

```ps1
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Enum\USB\*\*' -ErrorAction SilentlyContinue | Where-Object {$_.DeviceDesc -like "*mass*"} | Select @{Name="DeviceDesc";Expression={($_.DeviceDesc).split(";")[1]}},@{Name="SerialNumber";Expression={($_.PSChildName)}} | Format-Table -AutoSize | Out-String -Width 4096 >> 20_outputPS.txt
```

## 21.

```ps1
Get-ScheduledTask | Format-Table -Property TaskName,TaskPath,State,Triggers,Date,Author -AutoSize | Out-String -Width 4096 >> 21_outputPS.txt
```

lệnh thay thế trên windows7

```ps1
Get-WmiObject -Class Win32_ScheduledJob | Select-Object Name, Command, StartTime, Status | Format-Table -AutoSize | Out-String -Width 4096 >> 21_outputPS.txt
```

## 22.

```ps1
Get-WmiObject -Class Win32_UserAccount | Format-Table -Property Name,SID,Disabled,PasswordRequired,PasswordExpires -AutoSize | Out-String -Width 4096 >> 22_outputPS.txt
```

> Vào CMD:

## 23.

```ps1
net user >> 23_outputPS.txt
```

```ps1
type .\23_outputPS.txt
```

## 24.

```ps1
net user "username" >> 24_outputPS.txt
```

## 25.

```ps1
net localgroup >> 25_outputPS.txt
```

## 26.

```ps1
net accounts >> 26_outputPS.txt
```

## 27.

```ps1
net start >> 27_outputPS.txt
```

## 28.

```ps1
sc query >> 28_outputPS.txt
```

## 29.

```ps1
wmic product get name,version >> 29_outputPS.txt
```

## REFERENCES

Không, không có cách nào truy vấn không gian tên `root\SecurityCenter2` trực tiếp qua giao diện người dùng của Windows, vì đây là một không gian tên của **WMI (Windows Management Instrumentation)**, chủ yếu dành cho các truy vấn hệ thống thông qua dòng lệnh hoặc các công cụ lập trình.

Để truy cập và xem thông tin từ `root\SecurityCenter2`, bạn có thể sử dụng các công cụ dòng lệnh như **PowerShell** hoặc **Command Prompt** với các lệnh WMI hoặc CIM (Common Information Model), ví dụ:

```powershell
Get-CimInstance -Namespace root/SecurityCenter2 -ClassName AntivirusProduct
```

Hoặc dùng **PowerShell ISE** để thực hiện các lệnh WMI.

Tuy nhiên, nếu bạn chỉ muốn biết phần mềm diệt virus hiện tại đang được cài đặt và bảo vệ hệ thống, bạn có thể kiểm tra thông qua:

1. **Windows Security** (Bảo mật Windows) trên Windows 10 và 11:

   - Vào **Settings** > **Update & Security** > **Windows Security** > **Virus & threat protection**.
   - Phần này sẽ hiển thị trạng thái của Windows Defender và bất kỳ phần mềm diệt virus của bên thứ ba nào đã được cài đặt và đang chạy.

2. **Action Center**:
   - Trên Windows 7 và Windows 8, bạn có thể vào **Control Panel** > **System and Security** > **Action Center** để xem trạng thái bảo vệ của hệ thống.

Nhưng lưu ý rằng cả hai cách này chỉ hiển thị thông tin cơ bản và không cung cấp tất cả các chi tiết như khi sử dụng `Get-CimInstance` hoặc `Get-WmiObject`.
