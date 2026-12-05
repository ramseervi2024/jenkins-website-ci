
pipeline {

    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['DEV', 'SIT', 'UAT'],
            description: 'Select deployment environment'
        )

        string(
            name: 'APP_VERSION',
            defaultValue: '1.0.0',
            description: 'Application version'
        )
    }

    environment {
        APP_NAME = 'jenkins-website'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building website application'
                sh 'ls -la'
            }
        }

        stage('Environment Selection') {
            steps {
                echo "Selected Environment: ${params.ENVIRONMENT}"
                echo "Application Version: ${params.APP_VERSION}"
                echo "Build Number: ${BUILD_NUMBER}"
            }
        }

        stage('Deployment') {
            steps {
                script {
                    def deployDir = "${WORKSPACE}/deploy/${params.ENVIRONMENT}"

                    sh """
                        mkdir -p '${deployDir}'
                        cp index.html '${deployDir}/'
                        cp -R css js '${deployDir}/'
                    """

                    echo "Deployment directory: ${deployDir}"
                }
            }
        }

        stage('Deployment Validation') {
            steps {
                script {
                    def deployDir = "${WORKSPACE}/deploy/${params.ENVIRONMENT}"

                    if (!fileExists("${deployDir}/index.html")) {
                        error('Deployment failed: index.html not found')
                    }

                    echo 'Deployment validation successful!'
                }
            }
        }
    }

    post {
        success {
            echo "Website deployed successfully to ${params.ENVIRONMENT}"
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}

    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['DEV', 'SIT', 'UAT'],
            description: 'Select deployment environment'
        )
    }

    environment {
        APP_NAME = 'website-ci'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Preparing source code'
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Validate') {
            steps {
                echo 'Validating project files'

                sh '''
                    test -f index.html
                    test -f css/style.css
                    test -f js/app.js
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running project tests'

                sh '''
                    grep -q '<html>' index.html
                    grep -q 'style.css' index.html
                    grep -q 'app.js' index.html
                    grep -q 'console.log' js/app.js

                    echo "All tests passed!"
                '''
            }
        }

        stage('Package') {
            steps {
                echo 'Creating ZIP package'

                sh '''
                    mkdir -p dist

                    zip -r dist/website-build.zip \
                        index.html css js
                '''
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts(
                    artifacts: 'dist/*.zip',
                    fingerprint: true
                )
            }
        }
    }

    post {
        success {
            echo 'Website pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
