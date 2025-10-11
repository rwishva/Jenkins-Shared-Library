pipeline {
  agent any

  parameters {
    string(
      name: 'BRANCH_FILTER_REGEX',
      defaultValue: '^(release/.*|MR-.*|PR-.*)$',
      description: 'Regex to choose which branches/PR/MR are eligible (on decoded names)'
    )
    string(
      name: 'PROJECT_A_PATH',
      defaultValue: 'orchestral-website',
      description: 'Full job path of the multibranch project'
    )
    booleanParam(
      name: 'isStrapiEvent',
      defaultValue: false,
      description: 'Whether to override default deployment rules and deploy to testing'
    )
    string(
      name: 'buildenv',
      defaultValue: 'dev',
      description: 'which env to build (dev or prod)'
    )
  }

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
