def COLOR_MAP = [
    'SUCCESS': 'good',
    'FAILURE': 'danger',
]

pipeline {
    agent any

    tools {
        maven "MAVEN3.9"
        jdk "JDK17"
    }

    stages {

        stage('Fetch code') {
            steps {
                git branch: 'atom',
                    url: "https://github.com/hkhcoder/vprofile-project.git"
            }
        }

        stage('Build') {
            steps {
                sh 'mvn install -DskipTests'
            }

            post {
                success {
                    echo "archiving artifact"
                    archiveArtifacts artifacts: '**/*.war'
                }
            }
        }

        stage('Unit test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('CheckStyle analysis') {
            steps {
                sh 'mvn checkstyle:checkstyle'
            }
        }

        stage('JaCoCo report') {
            steps {
                sh 'mvn jacoco:report'

                sh '''
                    echo "Checking JaCoCo report..."
                    find target -name "jacoco.xml" -print
                '''
            }
        }

        stage('Sonar Code Analysis') {
            steps {
                script {

                    def scannerHome = tool 'sonar8.0'

                    withSonarQubeEnv('sonarserver') {

                        sh """
                            echo "Scanner Home = ${scannerHome}"

                            ls -la ${scannerHome}
                            ls -la ${scannerHome}/bin

                            echo "Checking Checkstyle report..."
                            ls -l target/checkstyle-result.xml

                            echo "Checking JaCoCo report..."
                            ls -l target/site/jacoco/jacoco.xml

                            echo "Checking JUnit reports..."
                            ls -l target/surefire-reports

                            ${scannerHome}/bin/sonar-scanner \
                              -Dsonar.projectKey=vprofile \
                              -Dsonar.projectName=vprofile \
                              -Dsonar.sources=src/main/java \
                              -Dsonar.java.binaries=target/classes \
                              -Dsonar.checkstyle.reportPaths=target/checkstyle-result.xml \
                              -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml \
                              -Dsonar.junit.reportPaths=target/surefire-reports
                        """
                    }
                }
            }
        }
        stage("Quality Gate"){
            steps {
                timeout(time: 1, unit: 'HOURS'){
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage("Publish to Nexus") {
            steps {
                nexusArtifactUploader(
                nexusVersion: 'nexus3',
                protocol: 'http',
                // below u have to give nexus url, suppose jenkins and nexus url are in same cloud u can use pvt cloud
                nexusUrl: '**.**.**.**:8081', 
                groupId: 'QA',
                version: "${env.BUILD_ID}-${BUILD_TIMESTAMP}",
                repository: 'vprofile-repo',
                credentialsId: 'nexuslogin',
                artifacts: [
                    [  artifactId: 'vproapp', 
                    classifier: '', 
                    file: 'target/vprofile-v2.war', 
                    type: 'war'  ]
                ]
                )

            }

        }

    }
    post {
        always {
            echo 'Slack Notifications.'
            slackSend channel: '#admin',
                color: COLOR_MAP[currentBuild.currentResult],
                message: "*${currentBuild.currentResult}:* Job ${env.JOB_NAME} build ${env.BUILD_NUMBER} \n More info at: ${env.BUILD_URL}"
        }
    }

}
