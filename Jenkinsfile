
pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    environment {
        EMAIL_RECIPIENT = 'denniswang825@gmail.com'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/dennisiknu/8.2CDevSecOps.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    def testResult = bat(
                        script: 'npm test > test-log.txt 2>&1',
                        returnStatus: true
                    )

                    bat 'type test-log.txt'

                    def status = testResult == 0 ? 'SUCCESS' : 'FAILURE'

                    emailext(
                        to: env.EMAIL_RECIPIENT,
                        subject: "Testing Stage - ${status}",
                        body: """
                            Job: ${env.JOB_NAME}
                            Build: ${env.BUILD_NUMBER}
                            Stage: Run Tests
                            Status: ${status}
                            Exit Code: ${testResult}

                            Please see the attached test log.
                        """,
                        attachmentsPattern: 'test-log.txt'
                    )

                    if (testResult != 0) {
                        unstable('Tests failed')
                    }
                }
            }
        }

        stage('Generate Coverage Report') {
            steps {
                bat 'npm run coverage || exit /b 0'
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                script {
                    def auditResult = bat(
                        script: 'npm audit > security-log.txt 2>&1',
                        returnStatus: true
                    )

                    bat 'type security-log.txt'

                    def status = auditResult == 0 ? 'SUCCESS' : 'FAILURE'

                    emailext(
                        to: env.EMAIL_RECIPIENT,
                        subject: "Security Scan Stage - ${status}",
                        body: """
                            Job: ${env.JOB_NAME}
                            Build: ${env.BUILD_NUMBER}
                            Stage: NPM Audit
                            Status: ${status}
                            Exit Code: ${auditResult}

                            Please see the attached security scan log.
                        """,
                        attachmentsPattern: 'security-log.txt'
                    )

                    if (auditResult != 0) {
                        unstable('Security scan returned a non-zero exit code')
                    }
                }
            }
        }
    }
}
