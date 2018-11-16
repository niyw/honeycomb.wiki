# 如何使用
1. 通过NuGet添加包引用：
``` ps
Install-Package Niyw.Configuration.SqlServer -Version 1.0.0
```
或通过.NET Core CLI添加包引用：
``` ps
dotnet add package Niyw.Configuration.SqlServer --version 1.0.0
```

1. 打开Program.cs，修改：
```csharp
            WebHost.CreateDefaultBuilder(args)
            .UseStartup<Startup>();
```
为：
``` csharp
            WebHost.CreateDefaultBuilder(args)
            .ConfigureAppConfiguration((hostingContext, config) => {
                var builtConfig = config.Build();
                var dbConnStr = builtConfig.GetConnectionString("AppConfigDB");
                var migrationsAssembly = typeof(Program).GetTypeInfo().Assembly.GetName().Name;
                config.SetBasePath(Directory.GetCurrentDirectory());
                config.AddSqlServerConfiguration((options) => {
                    options.UseSqlServer(dbConnStr, sql => sql.MigrationsAssembly(migrationsAssembly));
                });
            })
            .Configure(appBuilder=> {
                appBuilder.UseSqlServerConfiguration();
            })
            .UseStartup<Startup>();
```
