pipeline {
    agent any
 
    parameters {
        string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Docker image tag')
    }
 
    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        IMAGE_NAME = "<dockerhub-username>/microservice-app"
    }
 
    tools {
        maven 'Maven-3.9'
        jdk 'JDK-17'
    }
 
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/<org>/microservice-app.git'
            }
        }
 
        stage('Build') {
            steps {
                sh 'mvn -B compile'
            }
        }
 
        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
 
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
 
        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${params.IMAGE_TAG} ."
            }
        }
 
        stage('Docker Push') {
            steps {
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh "docker push ${IMAGE_NAME}:${params.IMAGE_TAG}"
            }
        }
 
        stage('Deploy') {
            steps {
                sh "docker service update --image ${IMAGE_NAME}:${params.IMAGE_TAG} microservice_app"
            }
        }
    }
 
    triggers {
        githubPush()
        // fallback if the webhook cannot reach this Jenkins instance:
        // pollSCM('H/5 * * * *')
    }
 
    post {
        always {
            cleanWs()
        }
    }
}
