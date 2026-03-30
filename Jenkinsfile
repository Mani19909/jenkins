pipeline {
    agent {
        label 'agent-1'
    } 
    stages {
        stage ("build"){
            steps {
                sh 'echo This is build'
            }
        }
        stage ("Test") {
            steps {
                sh 'echo This is Test'
            }
        }
        stage ('Deploy') {
            steps {
                sh 'echo This is Deploy'
            }
        }
    }
}