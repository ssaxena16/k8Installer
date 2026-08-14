pipeline {

    agent any

    parameters {

        choice(
            name: 'PROJECT',
            choices: [
                'payment-service',
                'order-service',
                'merchant-service'
            ],
            description: 'Select the service to deploy'
        )

        string(
            name: 'IMAGE_TAG',
            defaultValue: '1',
            description: 'Docker image tag to deploy'
        )
    }

    environment {
        DOCKER_REGISTRY = 'sachincomviva'
    }

    stages {

        stage('Checkout K8Installer') {
            steps {
                checkout scm
            }
        }

        stage('Show Deployment Details') {
            steps {
                echo "Project   : ${PROJECT}"
                echo "Image Tag : ${IMAGE_TAG}"
                echo "Image     : ${DOCKER_REGISTRY}/${PROJECT}:${IMAGE_TAG}"
            }
        }

        stage('Apply ConfigMap') {
            steps {
                sh """
                    kubectl apply \
                    -f infrastructure/kubernate/configmap/${PROJECT}/configmap.yaml
                """
            }
        }

        stage('Apply Deployment') {
            steps {
                sh """
                    kubectl apply \
                    -f infrastructure/kubernate/deployment/${PROJECT}/deployment.yaml
                """
            }
        }

        stage('Update Image') {
            steps {
                sh """
                    kubectl set image \
                    deployment/${PROJECT} \
                    ${PROJECT}=${DOCKER_REGISTRY}/${PROJECT}:${IMAGE_TAG}
                """
            }
        }

        stage('Apply Service') {
            steps {
                sh """
                    kubectl apply \
                    -f infrastructure/kubernate/service/${PROJECT}/service.yaml
                """
            }
        }

        stage('Wait for Rollout') {
            steps {
                sh """
                    kubectl rollout status \
                    deployment/${PROJECT} \
                    --timeout=120s
                """
            }
        }

        stage('Verify') {
            steps {
                sh """
                    kubectl get deployment ${PROJECT}
                    kubectl get pods -l app=${PROJECT}
                    kubectl get service ${PROJECT}
                """
            }
        }
    }

    post {
        success {
            echo """
            Deployment successful!

            Project   : ${PROJECT}
            Image Tag : ${IMAGE_TAG}
            Image     : ${DOCKER_REGISTRY}/${PROJECT}:${IMAGE_TAG}
            """
        }

        failure {
            echo """
            Deployment failed!

            Project   : ${PROJECT}
            Image Tag : ${IMAGE_TAG}
            """
        }
    }
}