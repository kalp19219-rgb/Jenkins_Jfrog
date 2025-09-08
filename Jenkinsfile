pipeline {
    agent any
    stages {
        stage('Checkout code') {
            steps {
                checkout scmGit(
                    branches: [[name: '*/main']],
                    extensions: [],
                    userRemoteConfigs: [[url: 'https://github.com/Rahul-training/Devops.git']]
                )
            }
        }

        stage('Install Maven Build Tool') {
            steps {
                sh '''
                    MAVEN_VERSION=3.9.11
                    if [ ! -d "apache-maven-$MAVEN_VERSION" ]; then
                        wget https://dlcdn.apache.org/maven/maven-3/$MAVEN_VERSION/binaries/apache-maven-$MAVEN_VERSION-bin.tar.gz \
                             -O apache-maven-$MAVEN_VERSION-bin.tar.gz
                        tar -xzvf apache-maven-$MAVEN_VERSION-bin.tar.gz
                    fi
                '''
            }
        }

        stage('Compile Sample Application') {
            steps {
                dir('addressbook/addressbook_main') {
                    sh "${WORKSPACE}/apache-maven-3.9.11/bin/mvn compile"
                }
            }
        }

        stage('Test Sample Application') {
            steps {
                dir('addressbook/addressbook_main') {
                    sh "${WORKSPACE}/apache-maven-3.9.11/bin/mvn test"
                }
            }
        }

        stage('Package Application') {
            steps {
                dir('addressbook/addressbook_main') {
                    sh "${WORKSPACE}/apache-maven-3.9.11/bin/mvn package"
                }
            }
        }

        stage('Upload Jfrog Artifact') {
            steps {
                dir('addressbook/addressbook_main/target') {
                    rtServer (
                        id: 'server-1',
                        url: 'http://54.87.141.21:8081/artifactory',
                        credentialsId: 'jfrog-connectionnn',
                        bypassProxy: true,
                        timeout: 300
                    )
                    rtUpload (
                        serverId: 'server-1',
                        spec: '''{
                            "files": [
                                { "pattern": "*.war", "target": "libs-snapshot-local/addressbook/" }
                            ]
                        }'''
                    )
                }
            }
        }

        stage('Download Jfrog Artifact') {
            steps {
                sh 'mkdir -p downloads/addressbook'
                rtDownload (
                    serverId: 'server-1',
                    spec: '''{
                        "files": [
                            { "pattern": "libs-snapshot-local/addressbook/*.war", "target": "downloads/addressbook/" }
                        ]
                    }'''
                )
                sh 'ls -lh downloads/addressbook'
            }
        }

        stage('Install Apache Tomcat Server') {
            steps {
                sh '''
                    TOMCAT_VERSION=8.5.24
                    if [ ! -d "apache-tomcat-$TOMCAT_VERSION" ]; then
                        wget https://archive.apache.org/dist/tomcat/tomcat-8/v$TOMCAT_VERSION/bin/apache-tomcat-$TOMCAT_VERSION.tar.gz
                        tar -xzvf apache-tomcat-$TOMCAT_VERSION.tar.gz
                    fi

                    chmod -R 755 apache-tomcat-$TOMCAT_VERSION

                    cp tomcat-users.xml apache-tomcat-$TOMCAT_VERSION/conf/tomcat-users.xml || true
                    cp context.xml apache-tomcat-$TOMCAT_VERSION/webapps/manager/META-INF/context.xml || true

                    sed -i "s/8080/8082/g" apache-tomcat-$TOMCAT_VERSION/conf/server.xml
                '''
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                sh '''
                    set -e
                    TOMCAT_VERSION=8.5.24
                    WAR_FILE=$(ls /var/lib/jenkins/workspace/Item/downloads/addressbook/addressbook/addressbook.war | head -n 1)

                    if [ -z "$WAR_FILE" ]; then
                        echo "❌ No WAR file found in downloads/addressbook/. Deployment stopped."
                        ls -lh downloads/addressbook
                        exit 1
                    fi

                    # Stop Tomcat if running
                    if [ -f apache-tomcat-$TOMCAT_VERSION/bin/shutdown.sh ]; then
                        apache-tomcat-$TOMCAT_VERSION/bin/shutdown.sh || true
                    fi

                    # Copy WAR
                    cp /var/lib/jenkins/workspace/Item/downloads/addressbook/addressbook/addressbook.war /var/lib/jenkins/workspace/Item/apache-tomcat-8.5.24/webapps/addressbook.war

                    # Start Tomcat
                    apache-tomcat-$TOMCAT_VERSION/bin/startup.sh

                    echo "✅ Deployment Successful"
                '''
            }
        }
    }
}
