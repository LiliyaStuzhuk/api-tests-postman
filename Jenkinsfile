pipeline {
    agent any
    stages {
        stage('Check Newman') {
            steps {
                sh 'newman --version'
            }
        }
        stage('Run API Tests') {
            steps {
                sh 'newman run collection.json -e environment.json'
            }
        }
    }
}
