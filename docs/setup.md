# OpenNARS Setup and Configuration

## Environment
- OS: macOS
- Tool: Maven
- Language: Java

## Steps

1. Created GitHub repo
2. Added OpenNARS and opennars-parent
3. Built using:
   mvn clean install -Dmaven.javadoc.skip=true
4. Ran OpenNARS using:
   mvn exec:java

## Issues
- Missing parent POM → fixed by adding opennars-parent
- Javadoc error → skipped with flag

## Result
OpenNARS runs successfully and is ready for experiments.
