pipeline {
    agent any
    stages { 
        stage('Github Pull') {
            steps {
                echo 'pull the fresh code from github'
                checkout scm
            
            }
        }
    stage('Docker Build') {
        steps {
            echo 'Docker image is creating'
            sh 'docker build -t my-devops-app:latest .'

        }
    }
stage('Deploy to Prod') {
    steps {
        echo 'old container stops and new container is creating'
        sh 'docker rm -f running-app || true'
        sh 'docker run -d --name running-app my-devops-app:latest'

    }

}

}

}



