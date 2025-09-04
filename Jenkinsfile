pipeline {
  agent any
  environment {
    DOCKERHUB_USER = 'your-dockerhub-username'
    IMAGE_TAG = "${env.BUILD_NUMBER}"
    SONARQUBE_ENV = 'sonar'
  }

  tools {
    maven 'maven3'
    jdk 'jdk17'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('sonar') {
          withCredentials([string(credentialsId: 'sonar_token', variable: 'SONAR_TOKEN')]) {
            script {
              sh """
                # Scan backend (Node or Java)
                if [ -f server/pom.xml ]; then
                  cd server && mvn sonar:sonar -Dsonar.projectKey=freshstart-backend -Dsonar.login=${SONAR_TOKEN}
                else
                  docker run --rm -e SONAR_HOST_URL=${SONAR_HOST_URL} -e SONAR_LOGIN=${SONAR_TOKEN} \
                    -v \$(pwd)/server:/usr/src sonarsource/sonar-scanner-cli \
                    -Dsonar.projectKey=freshstart-backend -Dsonar.sources=/usr/src
                fi

                # Scan frontend
                docker run --rm -e SONAR_HOST_URL=${SONAR_HOST_URL} -e SONAR_LOGIN=${SONAR_TOKEN} \
                  -v \$(pwd)/client:/usr/src sonarsource/sonar-scanner-cli \
                  -Dsonar.projectKey=freshstart-frontend -Dsonar.sources=/usr/src
              """
            }
          }
        }
      }
    }

    stage('Build & Test (Maven/Node)') {
      parallel {
        stage('Frontend Build') {
          steps {
            sh 'cd client && npm ci && npm run build'
          }
        }
        stage('Backend Build') {
          steps {
            script {
              if (fileExists('server/pom.xml')) {
                sh 'cd server && mvn -B clean package -DskipTests'
              } else {
                sh 'cd server && npm ci && npm test || true'
              }
            }
          }
        }
      }
    }

    stage('Docker Build & Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub_creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh """
            echo $DH_PASS | docker login -u $DH_USER --password-stdin

            docker build -t ${DOCKERHUB_USER}/freshstart-frontend:${IMAGE_TAG} ./client
            docker push ${DOCKERHUB_USER}/freshstart-frontend:${IMAGE_TAG}

            docker build -t ${DOCKERHUB_USER}/freshstart-backend:${IMAGE_TAG} ./server
            docker push ${DOCKERHUB_USER}/freshstart-backend:${IMAGE_TAG}

            docker logout
          """
        }
      }
    }

    stage('Update Kubernetes Manifests') {
      steps {
        withCredentials([string(credentialsId: 'github_token', variable: 'GIT_TOKEN')]) {
          sh """
            git config user.email "jenkins@ci.local"
            git config user.name "jenkins"

            sed -i "s|<DOCKERHUB_USER>/freshstart-frontend:TAG|${DOCKERHUB_USER}/freshstart-frontend:${IMAGE_TAG}|g" k8s/frontend-deployment.yaml
            sed -i "s|<DOCKERHUB_USER>/freshstart-backend:TAG|${DOCKERHUB_USER}/freshstart-backend:${IMAGE_TAG}|g" k8s/backend-deployment.yaml

            git add k8s/*.yaml
            git commit -m "update images to ${IMAGE_TAG}" || true
            git push https://${GIT_TOKEN}@github.com/your-org/your-repo.git HEAD:main
          """
        }
      }
    }

    stage('ArgoCD Sync') {
      steps {
        withCredentials([string(credentialsId: 'argocd_token', variable: 'ARGOCD_TOKEN')]) {
          sh """
            argocd login <ARGOCD_SERVER> --username admin --password ${ARGOCD_TOKEN} --insecure
            argocd app sync freshstart-app
          """
        }
      }
    }
  }

  post {
    success { echo "✅ Pipeline finished: Deployed via ArgoCD with images tagged ${IMAGE_TAG}" }
    failure { echo "❌ Pipeline failed" }
  }
}
