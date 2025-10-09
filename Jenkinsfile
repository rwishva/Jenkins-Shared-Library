@Library ('Jenkins-Shared-Library')_
// === helpers (must be above pipeline) ========================================
@NonCPS
def latestSuccessfulBranchOrMR(String multibranchPath, String includeRegex = '.*') {
  def jx = jenkins.model.Jenkins.get()
  def mb = jx.getItemByFullName(multibranchPath)
  if (!mb) { error "Multibranch job not found: ${multibranchPath}" }

  def bestRun  = null
  def bestJob  = null
  def pattern  = includeRegex ? includeRegex : '.*'

  // Collect branch jobs + merge request jobs (if present)
  def allJobs = []
  mb.getAllItems(org.jenkinsci.plugins.workflow.job.WorkflowJob).each { job ->
    allJobs << job
  }

  // Also check nested folders (like "Merge Requests" or "PRs")
  mb.getItems().each { item ->
    if (item instanceof com.cloudbees.hudson.plugins.folder.Folder) {
      item.getAllItems(org.jenkinsci.plugins.workflow.job.WorkflowJob).each { job ->
        allJobs << job
      }
    }
  }

  allJobs.each { job ->
    def decodedName = java.net.URLDecoder.decode(job.name, 'UTF-8')
    if (!(decodedName ==~ pattern)) { return }

    def ls = job.getLastSuccessfulBuild()
    if (ls && (!bestRun || ls.getTimeInMillis() > bestRun.getTimeInMillis())) {
      bestRun = ls
      bestJob = job
    }
  }

  return bestJob && bestRun ? [job: bestJob, run: bestRun] : null
}
// ============================================================================

pipeline {
  agent any
  parameters {
    // Optional: limit search to certain branches (e.g., only release/*)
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
      description: 'Whether to override default deployment rules and deploy to testing (can be useful for feature/bugfix branches)'
    )
    string(
      name: 'buildenv',
      defaultValue: 'dev',
      description: 'which env to build (dev or prod)'
    )
  }

  stages {
    stage('Print parameters') {
      steps {
        echo "ENV: ${params.buildenv}"
        echo "PROJECT_A_PATH: ${params.PROJECT_A_PATH}"
        echo "BRANCH_FILTER_REGEX: ${params.BRANCH_FILTER_REGEX}"
        echo "isStrapiEvent: ${params.isStrapiEvent}"
      }
    }
    stage('Find & rebuild latest successful branch in dev') {
      when {
        expression {
          false // to disable this stage
        }
      }
      steps {
        script {
        def pick = latestSuccessfulBranchOrMR(params.PROJECT_A_PATH, params.BRANCH_FILTER_REGEX)
        if (!pick) {
            error "No branch with a successful build found in ${params.PROJECT_A_PATH}"
        }

        def jobFullName = pick.job.fullName
        def decodedName = java.net.URLDecoder.decode(pick.job.name, 'UTF-8')
        def buildNumber = pick.run.number
        echo "Selected branch: ${decodedName}, last successful #${buildNumber}"

        def paramsAction = pick.run.getAction(hudson.model.ParametersAction)
        def previousParams = paramsAction ? paramsAction.parameters.collect {
            string(name: it.name, value: it.value.toString())
        } : []

        // Re-lookup job (String only, serializable)
        //stop building project
        
        build job: jobFullName,
                //parameters: previousParams,
                wait: false,
                propagate: false

        // stop building project
        echo "Rebuild queued for '${decodedName}' using parameters from #${buildNumber}"
        }
      }
    }
    stage('rebuild for prod') {
      when {
        expression {
          params.buildenv == 'prod'
        }
      }
      steps {
        script {        
          steps.build job: 'web-site', 
                parameters: [
                  string(name: 'branch', value: 'main')
                ],
                wait: false,
                propagate: false
                //parameters: previousParams

          // stop building project
          echo "Rebuild queued for main branch using parameters from"
        }
      }
    }
  }  
  post {
    always {
      echo "Pipeline completed."
    }
  }
}
