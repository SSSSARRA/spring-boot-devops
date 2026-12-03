pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'sarabattikh'
        IMAGE          = 'backend-app'
    }

    stages {

        stage('Git') {
            steps { checkout scm }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw -B clean package -DskipTests'
                sh './mvnw -B test -Dtest="!BackendApplicationTests" -Dsurefire.failIfNoSpecifiedTests=false'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker tag $IMAGE:latest $DOCKERHUB_USER/$IMAGE:latest'
                    sh 'docker push $DOCKERHUB_USER/$IMAGE:latest'
                }
            }
        }

        stage('Deploiement MySQL') {
            steps {
                sh '''
                  docker network create app-net || true
                  if [ -z "$(docker ps -q -f name=^mysql$)" ]; then
                    docker rm -f mysql || true
                    docker run -d --name mysql --network app-net \
                      -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db \
                      -v mysql-data:/var/lib/mysql mysql:8.0
                    sleep 30
                  fi
                '''
            }
        }

        stage('Deploiement backend-app') {
            steps {
                sh '''
                  docker stop backend-app || true
                  docker rm backend-app || true
                  docker pull $DOCKERHUB_USER/$IMAGE:latest
                  docker run -d --name backend-app --network app-net -p 8089:8080 \
                    --restart on-failure \
                    -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true" \
                    -e SPRING_DATASOURCE_USERNAME=root \
                    -e SPRING_DATASOURCE_PASSWORD=root \
                    $DOCKERHUB_USER/$IMAGE:latest
                '''
            }
        }

        stage('Verification') {
            steps {
                sh 'sleep 20'
                sh 'docker ps'
                sh 'docker logs backend-app'
            }
        }
    }

    post {
        always { sh 'docker logout || true' }
    }
}
