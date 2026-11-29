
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

                        curl --silent --show-error \
                          --cacert /tmp/kubernetes-ca.crt \
                          --resolve devops-cluster-control-plane:6443:172.19.0.6 \
                          -X PATCH \
                          -H "Authorization: Bearer ${K8S_TOKEN}" \
                          -H "Content-Type: application/strategic-merge-patch+json" \
                          --data '{"spec":{"template":{"spec":{"containers":[{"name":"rick-morty-app","image":"localhost:5001/rick-morty-app:2.0.0"}]}}}}' \
                          -w '\\nHTTP_STATUS:%{http_code}\\n' \
                          https://devops-cluster-control-plane:6443/apis/apps/v1/namespaces/default/deployments/rick-morty-app
                    '''
                }
            }
        }

        stage('Success') {
            steps {
                echo 'Rick and Morty application deployed successfully!'
            }
        }
    }
}
