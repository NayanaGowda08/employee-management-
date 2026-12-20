

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Starting Employee Management Pipeline'
            }
        }

        stage('Build') {
            steps {
                dir('/home/shiva/employee-management') {
                    sh 'mvn clean compile'
                }
            }
        }

        stage('Test') {
            steps {
                dir('/home/shiva/employee-management') {
                    sh 'mvn test'
                }
            }
        }

        stage('Package') {
            steps {
                dir('/home/shiva/employee-management') {
                    sh 'mvn package'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('/home/shiva/employee-management') {
                    sh 'docker build -t employee-management:v7 .'
                }
            }
        }

        stage('Load Image into Minikube') {
            steps {
                sh 'sudo -u shiva -H /usr/local/bin/minikube image load employee-management:v7'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl set image deployment/employee-deployment employee-container=employee-management:v7'
                sh 'kubectl rollout status deployment/employee-deployment'
            }
        }
    }

    post {
        success {
            echo 'Employee Management CI/CD Pipeline Successful!'
        }
        failure {
            echo 'Build or Deployment Failed!'
        }
    }
}
 
