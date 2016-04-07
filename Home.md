Welcome to the HelloSpring wiki!

Tips
To get spring sources along with add 

`maven dependency:sources -DincludeArtifactIds=spring-context`

Reference : http://stackoverflow.com/questions/2059431/get-source-jars-from-maven-repository


How do I prevent "[WARNING] Using platform encoding (Cp1252 actually) to copy filtered resources, i.e. build is platform dependent!"

```
<project>
  ...
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  ...
</project>
```

Reference : https://maven.apache.org/general.html#encoding-warning

How to set java source level in maven

```
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.0</version>
        <configuration>
          <source>1.7</source>
          <target>1.7</target>
        </configuration>
      </plugin>
    </plugins>
```

How to set environment variable using maven pom file

```
		<plugin>
			<groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>2.18.1</version>
            <configuration>
            	<environmentVariables>
            		<windir>C:\Windows</windir>
            	</environmentVariables>
            </configuration>
		</plugin>
```