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
    // Mapea las ramas a entornos (según tu estructura: dev, qa, main)
    ENV_NAME = "${env.BRANCH_NAME == 'main' ? 'prod' : (env.BRANCH_NAME == 'qa' ? 'qa' : 'dev')}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        echo "🧩 Rama detectada: ${env.BRANCH_NAME} | Entorno configurado: ${ENV_NAME}"
      }
    }

    stage('Build backend y frontend (paralelo)') {
      parallel {
        stage('Backend: test & package') {
          stages {
            stage('Compilar y testear') {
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
            stage('Empaquetar') {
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

        stage('Frontend: instalar dependencias y build') {
          stages {
            stage('Instalar dependencias') {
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
            stage('Construir frontend') {
              steps {
                dir('frontend-restaurante-smash_order') {
                  script {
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
    success {
      echo "✅ Build completado correctamente | Rama: ${env.BRANCH_NAME} | Entorno: ${ENV_NAME}"
    }
    failure {
      echo "❌ Build fallido en la rama ${env.BRANCH_NAME}"
    }
    always {
      echo "📄 Resultado final: ${currentBuild.currentResult}"
    }
  }
}
