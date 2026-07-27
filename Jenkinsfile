pipeline {

    agent {
        docker {
            image 'espressif/idf:latest'
            reuseNode true
        }
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {

                sh '''
                idf.py set-target esp32
                idf.py build
                '''

            }
        }

        stage('Archive') {

            steps {

                archiveArtifacts(
                    artifacts: '''
                    build/*.bin,
                    build/*.elf,
                    build/*.map
                    ''',
                    fingerprint: true
                )

            }
        }
    }
}
