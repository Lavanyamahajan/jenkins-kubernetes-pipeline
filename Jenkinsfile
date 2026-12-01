pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Lavanyamahajan/jenkins-kubernetes-pipeline.git'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl --kubeconfig=/tmp/jenkins-kubeconfig apply -f deployment.yaml
                    kubectl --kubeconfig=/tmp/jenkins-kubeconfig apply -f service.yaml
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                    kubectl --kubeconfig=/tmp/jenkins-kubeconfig rollout status deployment/hello-app --timeout=180s
                    kubectl --kubeconfig=/tmp/jenkins-kubeconfig get pods
                    kubectl --kubeconfig=/tmp/jenkins-kubeconfig get services
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment and testing completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please check the Jenkins console output.'
        }
    }
}
