# Katalon Studio Applitools Plugin

## Compatibility

This plugin uses the Applitools SDK `eyes-selenium-java5`, which needs Selenium 4. It needs Katalon Studio 10.0.0 or later. Katalon Studio 11.0.0 or later is recommended, because the SDK keeps background threads running and Katalon Studio ends the test process explicitly only from 11.0.0. Katalon Studio 9.x and earlier use Selenium 3 and need plugin version 1.0.5.

## Develop

The build needs JDK 17 or later.

```
./gradlew clean katalonCopyDependencies
```

Create file /settings/external/com.kms.katalon.keyword.Applitools-Keywords:

```
#Tue Apr 09 09:27:20 ICT 2019
Visual\ Grid\ View\ Port=""
API\ Key="<Applitools API Key>"
Hide\ Caret="false"
Application\ Name="Katalon Studio"
Match\ Level="STRICT"
```

## Package

Make sure to open this project using Katalon Studio 10.0.0 or later at least once.

```
./gradlew clean katalonPluginPackage
```

## License

Copyright (c) Katalon LLC. All rights reserved.

Licensed under the LICENSE AGREEMENT FOR KATALON AUTOMATION FRAMEWORK.
