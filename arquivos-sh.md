```
#echo off
#title Potigol
#chcp 1252 > chcp

export CLASSPATH=$CLASSPATH:lib/.:lib/jline.jar:lib/potigol.jar:lib/scala-compiler.jar:lib/scala-library.jar:lib/scala-reflect.jar

#if exist "%JAVA_HOME%\bin\java.sh" set _JAVACMD=%JAVA_HOME%\bin\java.exe
#java -splash:potigol.png potigol.boot

java potigol.boot
```

```
#!/bin/sh

potigol_jar="`pwd`/potigol.jar"

echo "export CLASSPATH=$potigol_jar" >> ~/.bash_profile
```