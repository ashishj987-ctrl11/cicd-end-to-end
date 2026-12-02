pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git credentialsId: '7e9651e3-39f0-4650-afdf-645c247e88de',
                    url: 'https://github.com/ashishj987-ctrl11/cicd-end-to-end',
                    branch: 'main'
            }
        }

        stage('Build Docker') {
            steps {
                script {
                    sh '''
                    echo 'Build Docker Image'
                    docker build -t ashishj987/cicd-e2e:${BUILD_NUMBER} .
                    '''
                }
            }
        }

        stage('Push the artifacts') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: '0e89d19a-05cb-4132-84e7-03adf073228c', passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                        sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        echo 'Push to Repo'
                        docker push ashishj987/cicd-e2e:${BUILD_NUMBER}
                        '''
                    }
                }
            }
        }

        stage('Checkout K8S manifest SCM') {
            steps {
                git credentialsId: '7e9651e3-39f0-4650-afdf-645c247e88de',
                    url: 'https://github.com/ashishj987-ctrl11/cicd-end-to-end',
                    branch: 'main'
            }
        }

        stage('Update K8S manifest & push to Repo') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: '7e9651e3-39f0-4650-afdf-645c247e88de', passwordVariable: 'GIT_PASSWORD', usernameVariable: 'GIT_USERNAME')]) {
                        sh '''
                        cd deploy
                        cat deploy.yaml
                        sed -i "s|image:.*|image: ashishj987/cicd-e2e:${BUILD_NUMBER}|g" deploy.yaml
                        cat deploy.yaml
                        git config user.email "jenkins@example.com"
                        git config user.name "Jenkins CI"
                        git add deploy.yaml
                        git commit -m "Updated the deploy yaml | Jenkins Pipeline"
                        git push https://ashishj987-ctrl11:${GIT_PASSWORD}@github.com/ashishj987-ctrl11/cicd-end-to-end HEAD:main
                        '''
                    }
                }
            }
        }
    }
}
