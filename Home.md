Welcome to the HelloSpring wiki!

Tips
To get spring sources along with add 

`maven dependency:sources -DincludeArtifactIds=spring-context`

Reference : http://stackoverflow.com/questions/2059431/get-source-jars-from-maven-repository


How do I prevent "[WARNING] Using platform encoding (Cp1252 actually) to copy filtered resources, i.e. build is platform dependent!"

`<project>
  ...
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  ...
</project>`

Reference : https://maven.apache.org/general.html#encoding-warning