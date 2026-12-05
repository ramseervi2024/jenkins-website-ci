pipeline {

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
