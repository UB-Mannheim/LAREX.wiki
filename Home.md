Welcome to the LAREX wiki!

## Installation

Installation with Debian bullseye:

```
# Install required packages.
sudo apt-get install tomcat9 maven openjdk-11-jdk-headless
# Clone Repository.
git clone https://github.com/OCR4all/LAREX.git
# Compile.
mvn clean install -f LAREX/pom.xml
# Link the created war file to Tomcat.
sudo ln -s $PWD/LAREX/target/Larex.war /var/lib/tomcat9/webapps/
```