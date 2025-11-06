pipeline {
  agent any
  tools {
    jdk 'JDK-11'
    maven 'Maven-3'
  }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Test') { steps { sh 'mvn -q clean test' } }
  }
  post {
    always {
      archiveArtifacts artifacts: 'target/**/*.html, target/**/*.xml, target/**/*.png', fingerprint: true
      publishHTML target: [
        allowMissing: true,
        keepAll: true,
        reportDir: 'target/extent-report',
        reportFiles: 'extent.html',
        reportName: 'Extent HTML Report'
      ]
    }
  }
}
