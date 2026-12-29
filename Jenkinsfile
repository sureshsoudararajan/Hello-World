pipeline {
    agent any 
    environment {
        IMG_NAME = "suresh45808/hello-world"
    }
    stages{
        stage('Checkout SCM'){
            steps{
                checkout scm
            }
        }
        stage('Build'){
            steps{
                sh 'docker build -t $IMG_NAME:$BUILD_NUMBER .'
            }
        }
        stage('Push'){
            steps{
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'USERNAME', passwordVariable: 'PASSWORD')]) {
                    sh 'echo $PASSWORD | docker login -u suresh45808 --password-stdin'
                    sh 'docker push $IMG_NAME:$BUILD_NUMBER'
                    sh 'docker tag $IMG_NAME:$BUILD_NUMBER $IMG_NAME:latest'
                    sh 'docker push $IMG_NAME:latest'
                }
            }
        }
        stage('clean local docker images'){
            steps{
                sh 'docker rmi $IMG_NAME:$BUILD_NUMBER || true'
                sh 'docker rmi $IMG_NAME:latest || true'
            }
        }
        stage('Deploy'){
            steps{
                sh 'docker rm -f $(docker ps -aq) || true'
                sh 'docker run -d -p 80:80 $IMG_NAME:latest'
            }
        }
        stage('logout dockerhub'){
            steps{
                sh 'docker logout || true'
            }
        }

    }
}
