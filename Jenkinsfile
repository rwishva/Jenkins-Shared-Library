pipeline {
  agent any
  stages {
    stage('Show params') {
      steps {
        script {
          echo "params map: ${params}"
          params.each { k, v -> echo "${k} = ${v}" }
        }
      }
    }
  }
}
