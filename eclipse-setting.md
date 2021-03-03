-----tomcat 6
```
-Dcatalina.base="D:\workspaceB2B\workspaceTripDEV\.metadata\.plugins\org.eclipse.wst.server.core\tmp0" -Dcatalina.home="D:\Tomcat\apache-tomcat-6.0.32" -Dwtp.deploy="D:\workspaceB2B\workspaceTripDEV\.metadata\.plugins\org.eclipse.wst.server.core\tmp0\wtpwebapps" -Djava.endorsed.dirs="D:\Tomcat\apache-tomcat-6.0.32\endorsed" -Xms512m -Xmx4096m -XX:PermSize=64M -XX:MaxPermSize=4096M

JAVA Memory arguments: -Xms256m -Xmx4096m -XX:CompileThreshold=8000 -XX:PermSize=1024m  -XX:MaxPermSize=1024m
```

-----oracle 
```
D:\Oracle\Middleware\user_projects\domains\base_domain\startWebLogic.cmd

startCMD
@ECHO OFF

@REM WARNING: This file is created by the Configuration Wizard.
@REM Any changes to this script may be lost when adding extensions to this configuration.

SETLOCAL

set DOMAIN_HOME=d:\Oracle\Middleware\user_projects\domains\base_domain

call "%DOMAIN_HOME%\bin\startWebLogic.cmd" %*

%JAVA_HOME%\bin\java %JAVA_VM% %MEM_ARGS% -Dweblogic.Name=%SERVER_NAME% -Djava.security.policy=%WL_HOME%\server\lib\weblogic.policy -Dorg.apache.cxf.stax.allowInsecureParser=true -Dfile.encoding=GBK -Ddefault.client.encoding=GBK -Dfile.encoding=GBK -Ddefault.client.encoding=GBK  %JAVA_OPTIONS% %PROXY_SETTINGS% %SERVER_CLASS%

ENDLOCAL
```