1. IIS 7.5 及以上版本
1. 使用dotnet xxx.dll 查看运行所需的版本
1. 安装.NET Core Windows Server Hosting程序集  https://www.microsoft.com/net/download 
1. 检查IIS 模块中是否有AspNetCoreModule
1. 设置应用程序池模式为无托管，设置进程标识是LocalSystem