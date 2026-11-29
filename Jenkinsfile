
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

                        echo "Checking Kubernetes authentication..."
                        echo "Token length: ${K8S_TOKEN.length()}"git add Jenkinsfile && git commit -m "Add Kubernetes token length diagnostic" && git push origin devops-infrastructure-2

                        HTTP_STATUS=$(curl --silent --show-error \
                          --cacert /tmp/kubernetes-ca.crt \
                          -o /dev/null \
                          -w '%{http_code}' \
                          -H "Authorization: Bearer ${K8S_TOKEN}" \
                          https://devops-cluster-control-plane:6443/version)

                        echo "Authentication HTTP_STATUS: ${HTTP_STATUS}"

                        if [ "$HTTP_STATUS" != "200" ]; then
                            echo "Kubernetes authentication failed!"
                            exit 1
                        fi

                        echo "Kubernetes authentication successful!"
                    '''
                }
            }
        }

        stage('Success') {
            steps {
                echo 'Kubernetes authentication test completed successfully!'
            }
        }
    }
}
git status