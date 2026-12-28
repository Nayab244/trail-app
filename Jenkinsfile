pipeline {
    agent {
        node {
            label 'maven'
        }
    }
environment {
    PATH = "/opt/apache-maven-3.10.3/bin:$PATH"
}
    stages {
        stage ('build') {
            steps {
                sh 'mvn clean deploy'
            }
        }
        stage ('sonarqube analysis') {
        environment {
            scannerHome = tool 'valaxy-sonar-scanner'
        }
            steps {
              withSonarQubeEnv ('valaxy-sonarqube-server') {
                sh "$(scannerHome)/bin/sonar-scanner"
              }
            }
        }
    }
}
