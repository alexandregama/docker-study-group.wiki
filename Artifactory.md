# Set the base image to java8

```Dockerfile
FROM java

ENV ARTIFACTORY_HOME=/opt/artifactory

# Install artifactory
RUN wget https://bintray.com/artifact/download/jfrog/artifactory/jfrog-artifactory-oss-4.1.3.zip && \
	unzip jfrog-artifactory-oss-4.1.3 && \
	mv artifactory-oss-4.1.3 $ARTIFACTORY_HOME && \
	rm jfrog-artifactory-oss-4.1.3.zip

# Define mountable directories
VOLUME $ARTIFACTORY_HOME/data
VOLUME $ARTIFACTORY_HOME/etc
VOLUME $ARTIFACTORY_HOME/logs
VOLUME $ARTIFACTORY_HOME/backup

# Expose port
EXPOSE 8081

# Define default command
ENTRYPOINT ["/opt/artifactory/bin/artifactory.sh"]
```
