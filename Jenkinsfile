pipeline {
    agent {
        node {
            label 'AGENT-1'
        }
    }
    environment {
        PackageVersion = ""

    }
    options {
        // Timeout counter starts AFTER agent is allocated
        timeout(time: 1, unit: 'SECONDS')
        
    stages {
        stage ('Build'){
            steps {
                echo "Building the project..."
            }
        }
        stage ('Test') {
            steps {
                echo "Testing the project..."
            }
        }
        stage ('Deploy') {
            steps {
                echo "Deploying the project..."
            }
        }
    }
}