
pipeline {
    agent any

    tools {
        maven "MVN_HOME"
    }

    environment {
        NEXUS_VERSION = "nexus3"
        NEXUS_PROTOCOL = "http"
        NEXUS_URL = "3.107.153.212:8081"
        NEXUS_REPOSITORY = "simple_customer_app_repo"
        NEXUS_CREDENTIAL_ID = "Nexus_Key"

        SCANNER_HOME = tool 'sonar_scanner'

        // Tomcat server details
        TOMCAT_HOST = "16.179.157.130"
        TOMCAT_USER = "ec2-user"
        TOMCAT_WEBAPPS = "/opt/tomcat/webapps"
        TOMCAT_WAR_NAME = "SimpleCustomerApp.war"

        TOMCAT_CREDENTIAL_ID = "tomcat_key"
    }

    stages {

        stage("clone code") {
            steps {
                git 'https://github.com/betawins/sabear_simplecutomerapp.git'
            }
        }

        stage("mvn build") {
            steps {
                sh 'mvn -Dmaven.test.failure.ignore=true clean install'
            }
        }

        stage('SonarCloud') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh '''
                        $SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectKey=Ncodeit \
                        -Dsonar.projectName=Ncodeit \
                        -Dsonar.projectVersion=2.0 \
                        -Dsonar.sources=src \
                        -Dsonar.java.binaries=target/classes
                    '''
                }
            }
        }

        stage("publish to nexus") {
            steps {
                script {
                    def pom = readMavenPom file: "pom.xml"
                    def filesByGlob = findFiles(
                        glob: "target/*.${pom.packaging}"
                    )

                    if (filesByGlob.length == 0) {
                        error "WAR artifact not found"
                    }

                    def artifactPath = filesByGlob[0].path
                    def artifactExists = fileExists artifactPath

                    if (artifactExists) {
                        echo "Uploading artifact: ${artifactPath}"

                        nexusArtifactUploader(
                            nexusVersion: NEXUS_VERSION,
                            protocol: NEXUS_PROTOCOL,
                            nexusUrl: NEXUS_URL,
                            groupId: pom.groupId,
                            version: pom.version,
                            repository: NEXUS_REPOSITORY,
                            credentialsId: NEXUS_CREDENTIAL_ID,
                            artifacts: [
                                [
                                    artifactId: pom.artifactId,
                                    classifier: '',
                                    file: artifactPath,
                                    type: pom.packaging
                                ],
                                [
                                    artifactId: pom.artifactId,
                                    classifier: '',
                                    file: "pom.xml",
                                    type: "pom"
                                ]
                            ]
                        )
                    } else {
                        error "Artifact does not exist: ${artifactPath}"
                    }
                }
            }
        }

        // NEW STAGE: TOMCAT DEPLOYMENT
        stage("Deploy to Tomcat") {
            steps {
                script {
                    def warFiles = findFiles(
                        glob: "target/*.war"
                    )

                    if (warFiles.length == 0) {
                        error "WAR file not found for deployment"
                    }

                    def warFile = warFiles[0].path

                    sshagent(credentials: [TOMCAT_CREDENTIAL_ID]) {
                        sh """
                            scp -o StrictHostKeyChecking=no \
                            '${warFile}' \
                            '${TOMCAT_USER}@${TOMCAT_HOST}:${TOMCAT_WEBAPPS}/${TOMCAT_WAR_NAME}'
                        """
                    }

                    echo "WAR file deployed to Tomcat successfully"
                }
            }
        }
    }

    // SLACK NOTIFICATION
    post {
        success {
            slackSend(
                channel: '#all-myslack',
                color: 'good',
                message: """
                SUCCESS: Jenkins Pipeline Completed!

                Job: ${env.JOB_NAME}
                Build: ${env.BUILD_NUMBER}
                Status: SUCCESS
                Build URL: ${env.BUILD_URL}
                """
            )
        }

        failure {
            slackSend(
                channel: '##all-myslack',
                color: 'danger',
                message: """
                FAILURE: Jenkins Pipeline Failed!

                Job: ${env.JOB_NAME}
                Build: ${env.BUILD_NUMBER}
                Status: FAILURE
                Build URL: ${env.BUILD_URL}
                """
            )
        }
    }
}
