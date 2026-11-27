
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-southeast-2'
        AWS_ACCOUNT_ID = '605628227908'

        ECR_REPOSITORY = 'ecs-jenkins-app'
        ECS_CLUSTER = 'jenkins-ecs-cluster'
        ECS_SERVICE = 'focused-app-96k1ih-service-2ujtpxm9'

        TASK_FAMILY = 'jenkins-flask-task'
        CONTAINER_NAME = 'flask-app'

        ECR_URI = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/YOUR_USERNAME/aws-ecs-jenkins-cicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${ECR_REPOSITORY}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Docker Image Validation') {
            steps {
                sh '''
                    docker image inspect \
                      ${ECR_REPOSITORY}:${BUILD_NUMBER}
                '''
            }
        }

        stage('ECR Authentication') {
            steps {
                sh '''
                    aws ecr get-login-password \
                      --region ${AWS_REGION} \
                    | docker login \
                      --username AWS \
                      --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
                '''
            }
        }

        stage('Push Docker Image to ECR') {
            steps {
                sh '''
                    docker tag \
                      ${ECR_REPOSITORY}:${BUILD_NUMBER} \
                      ${ECR_URI}:${BUILD_NUMBER}

                    docker push ${ECR_URI}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Update ECS Task Definition') {
            steps {
                sh '''
                    set -e

                    aws ecs describe-task-definition \
                      --task-definition ${TASK_FAMILY} \
                      --region ${AWS_REGION} \
                      --query taskDefinition \
                      > task-definition.json

                    jq --arg IMAGE "${ECR_URI}:${BUILD_NUMBER}" \
                       --arg CONTAINER "${CONTAINER_NAME}" \
                       '
                       .containerDefinitions |=
                       map(if .name == $CONTAINER
                           then .image = $IMAGE
                           else .
                           end)
                       | del(
                           .taskDefinitionArn,
                           .revision,
                           .status,
                           .requiresAttributes,
                           .compatibilities,
                           .registeredAt,
                           .registeredBy,
                           .deregisteredAt
                         )
                       ' task-definition.json > new-task-definition.json

                    aws ecs register-task-definition \
                      --cli-input-json file://new-task-definition.json \
                      --region ${AWS_REGION} \
                      --query 'taskDefinition.revision'
                '''
            }
        }

        stage('Deploy to ECS') {
            steps {
                sh '''
                    aws ecs update-service \
                      --cluster ${ECS_CLUSTER} \
                      --service ${ECS_SERVICE} \
                      --task-definition ${TASK_FAMILY} \
                      --region ${AWS_REGION}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    aws ecs wait services-stable \
                      --cluster ${ECS_CLUSTER} \
                      --services ${ECS_SERVICE} \
                      --region ${AWS_REGION}

                    echo "ECS deployment completed successfully"
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check Jenkins console output.'
        }

        always {
            sh '''
                docker image prune -f || true
                rm -f task-definition.json new-task-definition.json
            '''
        }
    }
}
