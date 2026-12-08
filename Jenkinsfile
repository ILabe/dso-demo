pipeline {
  agent {
    kubernetes {
      yamlFile 'build-agent.yaml'
      defaultContainer 'maven'
      idleMinutes 1
    }
  }
  stages {
    stage('Build') {
      parallel {
        stage('Compile') {
          steps {
            container('maven') {
              sh 'mvn compile'
            }
          }
        }
      }
    }
    stage('Static Analysis') {
      stages {
        stage('Unit Tests') {
          steps {
            container('maven') {
              sh 'mvn test'
            }
          }
        }
        stage('SCA - Trivy') {
          steps {
            container('trivy') {
              catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                sh 'trivy fs --scanners vuln --severity HIGH,CRITICAL --format table --output trivy-sca.txt --exit-code 1 .'
              }
            }
          }
          post {
            always {
              archiveArtifacts allowEmptyArchive: true, artifacts: 'trivy-sca.txt', fingerprint: true
            }
          }
        }
        stage('Generate SBOM - Trivy') {
          steps {
            container('trivy') {
              catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                sh 'trivy fs --format cyclonedx --output bom.json .'
              }
            }
          }
          post {
            success {
              archiveArtifacts allowEmptyArchive: true, artifacts: 'bom.json', fingerprint: true
              // dependencyTrackPublisher projectName: 'sample-spring-app', projectVersion: '0.0.1', artifact: 'bom.json', autoCreateProjects: true, synchronous: true
            }
          }
        }
        stage('OSS License Check - Trivy') {
          steps {
            container('trivy') {
              catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                sh 'trivy fs --scanners license --format table --output trivy-license.txt .'
              }
            }
          }
          post {
            always {
              archiveArtifacts allowEmptyArchive: true, artifacts: 'trivy-license.txt', fingerprint: true
            }
          }
        }
      }
    }
    stage('Package') {
      parallel {
        stage('Create Jarfile') {
          steps {
            container('maven') {
              sh 'mvn package -DskipTests'
            }
          }
        }
        stage('OCI Image BnP') {
          steps {
            container('kaniko') {
              sh '/kaniko/executor -f `pwd`/Dockerfile -c `pwd` --cache=true --cache-repo=docker.io/ilabe/dso-demo-cache --destination=docker.io/ilabe/dso-demo'
            }
          }
        }
      }
    }
    stage('Deploy to Dev') {
      steps {
        // TODO
        sh "echo done"
      }
    }
  }
}
