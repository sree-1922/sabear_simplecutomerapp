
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
        TOMCAT_WEBAPPS = "/opt/tomcat/webapps"
        TOMCAT_WAR_NAME = "SimpleCustomerApp.war"

        // SSH private key credential ID
        TOMCAT_CREDENTIAL_ID = "tomcat-ssh-key"
    }

    stages {

        // STAGE 1: Clone source code
        stage("Clone Code") {
            steps {
                git 'https://github.com/betawins/sabear_simplecutomerapp.git'
            }
        }

        // STAGE 2: Maven build
        stage("Maven Build") {
            steps {
                sh '''
                    mvn -Dmaven.test.failure.ignore=true clean package
                '''
            }
        }

        // STAGE 3: SonarQube analysis
        stage('SonarQube Analysis') {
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

        // STAGE 4: Upload artifact to Nexus
        stage("Publish to Nexus") {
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

                    if (!fileExists(artifactPath)) {
                        error "Artifact does not exist: ${artifactPath}"
                    }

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

                    echo "Artifact successfully uploaded to Nexus."
                }
            }
        }

        // STAGE 5: Deploy WAR to Tomcat
        stage("Deploy to Tomcat") {
            steps {
                script {

                    // Locate generated WAR file
                    def warFiles = findFiles(
                        glob: "target/*.war"
                    )

                    if (warFiles.length == 0) {
                        error "WAR file not found for deployment"
                    }

                    def warFile = warFiles[0].path

                    echo "WAR file found: ${warFile}"

                    // Validate WAR file
                    sh """
                        test -s '${warFile}'
                        ls -lh '${warFile}'
                    """

                    // Use Jenkins SSH private key credentials
                    withCredentials([
                        sshUserPrivateKey(
                            credentialsId: TOMCAT_CREDENTIAL_ID,
                            keyFileVariable: 'SSH_KEY',
                            usernameVariable: 'TOMCAT_USER'
                        )
                    ]) {

                        withEnv(["WAR_FILE=${warFile}"]) {

                            sh '''
                                set -e

                                echo "Starting Tomcat deployment..."

                                echo "Step 1: Copying WAR to Tomcat server /tmp"

                                scp -i "$SSH_KEY" \
                                -o StrictHostKeyChecking=no \
                                "$WORKSPACE/$WAR_FILE" \
                                "$TOMCAT_USER@$TOMCAT_HOST:/tmp/$TOMCAT_WAR_NAME"

                                echo "Step 2: Deploying WAR into Tomcat webapps"

                                ssh -i "$SSH_KEY" \
                                -o StrictHostKeyChecking=no \
                                "$TOMCAT_USER@$TOMCAT_HOST" \
                                "sudo rm -rf '$TOMCAT_WEBAPPS/SimpleCustomerApp' && sudo install -m 0644 '/tmp/$TOMCAT_WAR_NAME' '$TOMCAT_WEBAPPS/$TOMCAT_WAR_NAME'"

                                echo "Step 3: Verifying WAR deployment"

                                ssh -i "$SSH_KEY" \
                                -o StrictHostKeyChecking=no \
                                "$TOMCAT_USER@$TOMCAT_HOST" \
                                "ls -lh '$TOMCAT_WEBAPPS/$TOMCAT_WAR_NAME'"

                                echo "Tomcat deployment completed successfully."
                            '''
                        }
                    }

                    echo "WAR successfully deployed to Tomcat."
                }
            }
        }
    }

    // POST BUILD NOTIFICATIONS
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
                channel: '#all-myslack',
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
