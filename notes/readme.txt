generic password: (re-use for temporary azure servers etc.)
jbadmin
az-jbadmin-20260707@!



az-jbadmin-20260708@!

ssh -vvv admin@20.220.166.198

ssh linuxadmin@20.220.166.198
# You will be prompted for the password. This froze for me. It took multiple attempts. I think there was just a major lag. 
password: az-jbadmin-20260708@! 
# This took a long time.

linuxadmin@web-dev-cancentral-lynux:~$ sudo apt update

sudo apt install aspnetcore-runtime-10.0
Do you want to continue? [Y/n] y

# Now copy published folder to server. Use terminal in VS Code
scp -r ./publish linuxadmin@20.220.166.198:/home/linuxadmin/
# You will be prompted again for password
linuxadmin@20.220.166.198's password: az-jbadmin-20260708@!
# Surprisingly this worked really fast.
# Go back to terminal session and type dir. It should show 'publish'
linuxadmin@web-dev-cancentral-lynux:~$ dir
publish

#cd to publish folder
cd publish
dir
# Lists contents of publish folder.
WebApplication1.deps.json  WebApplication1.exe  WebApplication1.runtimeconfig.json              appsettings.Development.json  web.config
WebApplication1.dll        WebApplication1.pdb  WebApplication1.staticwebassets.endpoints.json  appsettings.json              wwwroot
# Run the dll
dotnet WebApplication1.dll --urls http://0.0.0.0:5000

<#
linuxadmin@web-dev-cancentral-lynux:~/publish$ dotnet WebApplication1.dll --urls http://0.0.0.0:5000
warn: Microsoft.AspNetCore.DataProtection.KeyManagement.XmlKeyManager[35]
      No XML encryptor configured. Key {ff33f42e-d44b-46b8-91cf-53cc22dcf136} may be persisted to storage in unencrypted form.
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://0.0.0.0:5000
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Production
info: Microsoft.Hosting.Lifetime[0]
      Content root path: /home/linuxadmin/publish
#>

Go back to app service registration
Select [Network settings] left side bar
Click [Create port rule] button

Navigate in browser to
http://20.220.166.198:5000

That worked!


