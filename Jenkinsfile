pipeline {
    agent any
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build and test') {
            steps { sh 'mvn -B clean verify' }
        }
        stage('Build local Docker image') {
            steps { sh 'docker build -t java-web-app:${BUILD_NUMBER} -t java-web-app:local .' }
        }
    }
}
