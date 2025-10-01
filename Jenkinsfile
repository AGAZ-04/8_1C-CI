pipeline {
  agent any

  triggers { pollSCM('H/2 * * * *') } // poll every 2 minutes

  stages {
    stage('Build') {
      steps {
        echo 'Build: compile & package the code (tool: Maven or Gradle)'
      }
    }
    stage('Unit and Integration Tests') {
      steps {
        echo 'Tests: run unit tests (JUnit) and integration tests (Postman/Newman or Jest)'
      }
    }
    stage('Code Analysis') {
      steps {
        echo 'Code Analysis: static analysis (SonarQube or ESLint)'
      }
    }
    stage('Security Scan') {
      steps {
        echo 'Security Scan: dependency & SAST scan (npm audit or Snyk CLI)'
      }
    }
    stage('Deploy to Staging') {
      steps {
        echo 'Deploy to Staging: ship to a staging server (e.g., AWS EC2) - simulated'
      }
    }
    stage('Integration Tests on Staging') {
      steps {
        echo 'Staging Tests: run integration/end-to-end tests (Newman/Selenium)'
      }
    }
    stage('Deploy to Production') {
      steps {
        echo 'Deploy to Production: release to prod (e.g., AWS EC2) - simulated'
      }
    }
  }
}
