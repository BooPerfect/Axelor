Axelor Open Suite
================================
installation environnement travail

# OpenJDK 8
# PostgreSQL 11
# gradle 5.6.4
# Tomcat 8.5
# intellij

Installation
================================

To compile and run from source, you will need to clone Axelor Open Suite modules, which is a
[git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) repository, using following commands:

```bash
$ git clone https://github.com/BooPerfect/Axelor.git
$ cd Axelor
$ git checkout master
$ git submodule init
$ git submodule update

```

Configuration Steps :

Open project in intellij idea
Add environment variable JAVA_HOME with jdk 8 path as a value
Setup gradle 5.6.4 path & JVM 1.8 path in intellij ("Settings > Build, Execution, Deployment › Build Tools ›Gradle")
Setup tomcat 8.5 :

in Server Tab :
1. application server : Tomcat 8.5
2. enable "with Javascript debugger"
3. URL http://localhost:8080/
3. on 'Update' action : Restart server
4. HTTP port : 8080
5. JMX port : 1099

in Deployment Tab :
1. Add Artifact, Choose the .war(exploded)
2. application Context : /

Setup PostgreSQL :

1. Find PostgreSQL\11\data in your machine
2. open pg_hba.conf file
3. update the methods from md5 to trust 

# BlueBooks
