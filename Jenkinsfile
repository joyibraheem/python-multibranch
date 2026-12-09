pipeline {
    agent any

    environment {
        APP_NAME = 'python'
    }

    stages {
        stage('Set Environment') {
            steps {
                script {
                    def branch = env.BRANCH_NAME
                    if (branch == 'dev') {
                        env.ENV_NAME  = 'dev'
                        env.HOST_PORT = '5001'
                    } else if (branch == 'stg') {
                        env.ENV_NAME  = 'stg'
                        env.HOST_PORT = '5002'
                    } else if (branch == 'prod' || branch == 'main') {
                        env.ENV_NAME  = 'prod'
                        env.HOST_PORT = '5003'
                    } else {
                        error "Branch '${branch}' is not supported"
                    }
                    echo "Branch=${branch} -> env=${env.ENV_NAME}, port=${env.HOST_PORT}"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${APP_NAME}-${ENV_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Approve Prod') {
            when { expression { env.ENV_NAME == 'prod' } }
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input message: 'Deploy to PROD?', ok: 'Approve'
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
                        REPO=$DOCKER_USERNAME/${APP_NAME}-${ENV_NAME}
                        docker tag ${APP_NAME}-${ENV_NAME}:${BUILD_NUMBER} $REPO:${BUILD_NUMBER}
                        docker tag ${APP_NAME}-${ENV_NAME}:${BUILD_NUMBER} $REPO:latest
                        docker push $REPO:${BUILD_NUMBER}
                        docker push $REPO:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                    docker rm -f ${APP_NAME}-${ENV_NAME} || true
                    docker run -d --name ${APP_NAME}-${ENV_NAME} -p ${HOST_PORT}:5000 ${APP_NAME}-${ENV_NAME}:${BUILD_NUMBER}
                    docker ps --filter name=${APP_NAME}-${ENV_NAME}
                '''
            }
        }
    }
}
