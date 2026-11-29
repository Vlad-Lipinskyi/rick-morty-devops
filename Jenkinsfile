
pipeline {
    agent any

    tools {
        nodejs 'NodeJS-22'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Rick and Morty project'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Rick and Morty application'
                sh 'node --version'
                sh 'npm --version'
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t rick-morty-app:2.0.0 .'
            }
        }

        stage('Docker Push') {
            steps {
                echo 'Tagging image for local Registry'

                sh '''
                    docker tag rick-morty-app:2.0.0 \
                        kind-registry:5000/rick-morty-app:2.0.0

                    docker push \
                        kind-registry:5000/rick-morty-app:2.0.0
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'kubernetes-token-text-new',
                        variable: 'K8S_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        set -e

                        export KUBECONFIG="$(mktemp)"
                        trap 'rm -f "$KUBECONFIG"' EXIT

                        echo "Configuring Kubernetes connection..."

                        kubectl config set-cluster kind-devops-cluster \
                            --server=https://devops-cluster-control-plane:6443 \
                            --certificate-authority=/tmp/kubernetes-ca.crt \
                            --embed-certs=true

                        kubectl config set-credentials jenkins \
                            --token="$K8S_TOKEN"

                        kubectl config set-context jenkins-cd \
                            --cluster=kind-devops-cluster \
                            --user=jenkins \
                            --namespace=default

                        kubectl config use-context jenkins-cd

                        echo "Checking Kubernetes permissions..."

                        kubectl auth can-i patch deployment/rick-morty-app \
                            -n default

                        echo "Deploying application..."

                        kubectl set image deployment/rick-morty-app \
                            rick-morty-app=kind-registry:5000/rick-morty-app:2.0.0 \
                            -n default

                        echo "Waiting for deployment rollout..."

                        kubectl rollout status deployment/rick-morty-app \
                            -n default \
                            --timeout=180s

                        echo "Checking application pods..."

                        kubectl get pods \
                            -l app=rick-morty-app \
                            -n default

                        echo "Kubernetes deployment completed successfully!"
                    '''
                }
            }
        }

        stage('Success') {
            steps {
                echo 'CI/CD Pipeline completed successfully!'
            }
        }
    }
}
