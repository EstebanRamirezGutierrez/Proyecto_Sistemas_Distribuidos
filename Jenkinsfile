pipeline {
  agent any

  options {
    skipDefaultCheckout(true)
    timestamps()
    ansiColor('xterm')
  }

  tools {
    // Configúralos en Manage Jenkins → Global Tool Configuration
    jdk    'jdk21'
    nodejs 'node18'
  }

  environment {
    // Según la rama mapeamos un “entorno” por si luego quieres usar perfiles
    ENV_NAME = "${env.BRANCH_NAME == 'main' ? 'prod' : (env.BRANCH_NAME == 'test' ? 'test' : 'dev')}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        echo "Branch: ${env.BRANCH_NAME} → ENV=${ENV_NAME}"
      }
    }

    stage('Build back & front (parallel)') {
      parallel {
        stage('Backend: test & package') {
          stages {
            stage('Compile + Test') {
              steps {
                dir('backend-restaurante-smash_order') {
                  script {
                    if (isUnix()) {
                      sh './mvnw -U -B -DskipTests=false clean test'
                    } else {
                      bat '.\\mvnw.cmd -U -B -DskipTests=false clean test'
                    }
                  }
                }
              }
              post {
                always {
                  junit allowEmptyResults: true, testResults: 'backend-restaurante-smash_order/**/target/surefire-reports/*.xml'
                }
              }
            }
            stage('Package') {
              steps {
                dir('backend-restaurante-smash_order') {
                  script {
                    if (isUnix()) {
                      sh './mvnw -B -DskipTests package'
                    } else {
                      bat '.\\mvnw.cmd -B -DskipTests package'
                    }
                  }
                }
              }
              post {
                success {
                  archiveArtifacts artifacts: 'backend-restaurante-smash_order/target/*.jar', fingerprint: true
                }
              }
            }
          }
        }

        stage('Frontend: install & build') {
          stages {
            stage('Install deps') {
              steps {
                dir('frontend-restaurante-smash_order') {
                  script {
                    def hasLock = fileExists('package-lock.json')
                    if (isUnix()) {
                      sh hasLock ? 'npm ci' : 'npm install'
                    } else {
                      bat hasLock ? 'npm ci' : 'npm install'
                    }
                  }
                }
              }
            }
            stage('Build front') {
              steps {
                dir('frontend-restaurante-smash_order') {
                  script {
                    // Asegúrate de tener "build" en package.json (Angular/React/Vue)
                    if (isUnix()) {
                      sh 'npm run build'
                    } else {
                      bat 'npm run build'
                    }
                  }
                }
              }
              post {
                success {
                  archiveArtifacts artifacts: 'frontend-restaurante-smash_order/dist/**/*, frontend-restaurante-smash_order/build/**/*', fingerprint: true, allowEmptyArchive: true
                }
              }
            }
          }
        }
      }
    }
  }

  post {
    success { echo "✅ Build OK (${env.BRANCH_NAME})" }
    always  { echo "Resultado: ${currentBuild.currentResult}" }
  }
}
