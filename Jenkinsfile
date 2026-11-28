pipeline {
    agent any

    environment {
        IMAGE_NAME = 'maram39/riahimaram_4f4_gestionprojets'
        DOCKER_CREDS = 'dockerhub-creds' // L'ID de vos identifiants Jenkins
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        
        stage('Build') {
            steps {
                dir('backend') { 
                    // On compile et on saute les tests
                    sh 'mvn clean package -DskipTests' 
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
                }
            }
        }
        
        stage('Docker Push') {
            steps {
                script {
                    // Connexion à Docker Hub et push
                    withCredentials([usernamePassword(credentialsId: DOCKER_CREDS, passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                        sh "echo \$DOCKER_PASS | docker login -u \$DOCKER_USER --password-stdin"
                        sh "docker push ${IMAGE_NAME}:${BUILD_NUMBER}"
                        sh "docker push ${IMAGE_NAME}:latest"
                    }
                }
            }
        }
    }
}
