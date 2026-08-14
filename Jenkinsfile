pipeline {

    agent any

    parameters {

        choice(
            name: 'PROJECT',
            choices: [
                'payment-service',
                'report-service',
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
        K8S_NAMESPACE = 'sachin-dev'
        KUBECONFIG = '/var/jenkins_home/.kube/config'
    }

    stages {

        stage('Checkout K8Installer') {
            steps {
                checkout scm
            }
        }

        stage('Show Deployment Details') {
            steps {
                echo "Project   : ${params.PROJECT}"
                echo "Image Tag : ${params.IMAGE_TAG}"
                echo "Image     : ${env.DOCKER_REGISTRY}/${params.PROJECT}:${params.IMAGE_TAG}"
                echo "Namespace : ${env.K8S_NAMESPACE}"
            }
        }

        stage('Verify Kubernetes Connection') {
            steps {
                sh '''
                    kubectl get nodes
                    kubectl get namespace ${K8S_NAMESPACE}
                '''
            }
        }

        stage('Verify Kubernetes Files') {
            steps {
                sh '''
                    pwd
                    find infrastructure/kubernate -type f | sort
                '''
            }
        }

        stage('Apply ConfigMap') {
            steps {
                sh """
                    kubectl apply \
                    -f infrastructure/kubernate/configmap/${params.PROJECT}/configmap.yml \
                    -n ${env.K8S_NAMESPACE}
                """
            }
        }

        stage('Apply Deployment') {
            steps {
                sh """
                    kubectl apply \
                    -f infrastructure/kubernate/deployment/${params.PROJECT}/deployment.yml \
                    -n ${env.K8S_NAMESPACE}
                """
            }
        }

        stage('Update Image') {
            steps {
                sh """
                    kubectl set image \
                    deployment/${params.PROJECT} \
                    ${params.PROJECT}=${env.DOCKER_REGISTRY}/${params.PROJECT}:${params.IMAGE_TAG} \
                    -n ${env.K8S_NAMESPACE}
                """
            }
        }

        stage('Apply Service') {
            steps {
                sh """
                    kubectl apply \
                    -f infrastructure/kubernate/service/${params.PROJECT}/service.yml \
                    -n ${env.K8S_NAMESPACE}
                """
            }
        }

        stage('Wait for Rollout') {
            steps {
                sh """
                    kubectl rollout status \
                    deployment/${params.PROJECT} \
                    -n ${env.K8S_NAMESPACE} \
                    --timeout=120s
                """
            }
        }

        stage('Verify') {
            steps {
                sh """
                    echo "===== Deployment ====="
                    kubectl get deployment ${params.PROJECT} \
                    -n ${env.K8S_NAMESPACE}

                    echo "===== Pods ====="
                    kubectl get pods \
                    -l app=${params.PROJECT} \
                    -n ${env.K8S_NAMESPACE}

                    echo "===== Service ====="
                    kubectl get service ${params.PROJECT} \
                    -n ${env.K8S_NAMESPACE}
                """
            }
        }
    }

    post {

        success {
            echo """
========================================
Deployment successful!
========================================

Project   : ${params.PROJECT}
Image Tag : ${params.IMAGE_TAG}
Image     : ${env.DOCKER_REGISTRY}/${params.PROJECT}:${params.IMAGE_TAG}
Namespace : ${env.K8S_NAMESPACE}

========================================
"""
        }

        failure {
            echo """
========================================
Deployment failed!
========================================

Project   : ${params.PROJECT}
Image Tag : ${params.IMAGE_TAG}
Namespace : ${env.K8S_NAMESPACE}

Please check the failed stage above.

========================================
"""
        }
    }
}