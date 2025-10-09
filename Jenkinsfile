@Library ('Jenkins-Shared-Library')_


// === helpers (must be above pipeline) ========================================
/**
 * Find the latest GitLab tag that ALSO has a lastSuccessfulBuild in the given multibranch project.
 * pickMode: 'semver' or 'latest-commit'
 * tagRegex: e.g. '^v\\d+\\.\\d+\\.\\d+$'  (default: match all)
 *
 * Returns a Map:
 *   [ tag: <String>, jobFullName: <String>, lastSuccessTs: <long> ]
 *
 * NOTE: This is CPS-safe (uses httpRequest). Call inside a `script {}` or a stage step context.
 */
def latestSuccessfulTagFromGitLab(
  String multibranchPath,
  String gitlabBase,
  String gitlabProjectId,
  String gitlabTokenId,
  String jenkinsApiCredId,
  String tagRegex = '.*',
  String pickMode = 'semver'
) {
  withCredentials([
    string(credentialsId: gitlabTokenId, variable: 'GITLAB_TOKEN'),
    usernamePassword(credentialsId: jenkinsApiCredId, usernameVariable: 'JUSER', passwordVariable: 'JAPI')
  ]) {
    // --- 1) Get tags from GitLab (newest first) ---
    def projEnc = java.net.URLEncoder.encode(gitlabProjectId, 'UTF-8')
    def tagsUrl = "${gitlabBase}/projects/${projEnc}/repository/tags?per_page=100&order_by=updated&sort=desc"
    def tagsResp = httpRequest url: tagsUrl,
                               httpMode: 'GET',
                               customHeaders: [[name: 'PRIVATE-TOKEN', value: env.GITLAB_TOKEN]],
                               validResponseCodes: '200'
    def tags = new groovy.json.JsonSlurperClassic().parseText(tagsResp.content) ?: []

    def regex = tagRegex ? ~/${tagRegex}/ : ~/.*/
    def eligible = tags.findAll { t -> (t.name ?: '') ==~ regex }
    if (!eligible) {
      error "No GitLab tags matched regex '${tagRegex}'."
    }

    // --- 2) Get Jenkins child jobs & their lastSuccessfulBuild ---
    def base = (env.JENKINS_URL ?: '').trim()
    if (!base) error 'JENKINS_URL is not set (Manage Jenkins → System → Jenkins Location).'
    if (!base.endsWith('/')) base += '/'

    // Encode multibranch path into /job/... segments
    def jobPath = multibranchPath.split('/').collect { java.net.URLEncoder.encode(it, 'UTF-8') }.join('/job/')
    def api = "${base}job/${jobPath}/api/json?tree=jobs[name,lastSuccessfulBuild[number,timestamp]]"

    def jresp = httpRequest url: api,
                            httpMode: 'GET',
                            authentication: jenkinsApiCredId,
                            validResponseCodes: '200'
    def jdata = new groovy.json.JsonSlurperClassic().parseText(jresp.content)
    def jobs = (jdata.jobs ?: [])

    // Map: childNameDecoded -> lastSuccessTs
    def successByName = [:]
    jobs.each { j ->
      if (j.lastSuccessfulBuild) {
        def decoded = java.net.URLDecoder.decode(j.name ?: '', 'UTF-8')
        successByName[decoded] = (j.lastSuccessfulBuild.timestamp as long)
      }
    }

    // --- 3) Intersect GitLab tags with Jenkins success list ---
    def candidates = eligible.findAll { t -> successByName.containsKey(t.name) }
    if (!candidates) {
      error "No GitLab tags have a successful Jenkins build under '${multibranchPath}'."
    }

    // --- 4) Pick “latest” among candidates ---
    def pick
    if (pickMode == 'semver') {
      // Parse semver key; fall back to [0,0,0] if not parsable
      def parsed = candidates.collect { t ->
        def m = (t.name =~ /(\d+)\.(\d+)\.(\d+)(?:[-+].*)?/)
        def key = m ? [m[0][1] as int, m[0][2] as int, m[0][3] as int] : [0,0,0]
        [tag: t, key: key]
      }
      pick = parsed.max { it.key }?.tag
    } else {
      // latest-commit (by tag commit date in GitLab)
      pick = candidates.max { t ->
        def cd = t.commit?.committed_date
        cd ? Date.parse("yyyy-MM-dd'T'HH:mm:ssX", cd).time : 0L
      }
    }

    if (!pick) error 'Failed to select a tag.'

    // --- 5) Return simple data (serializable) ---
    def encChild = java.net.URLEncoder.encode(pick.name, 'UTF-8').replace('+','%20')
    def childFull = "${multibranchPath}/${encChild}"
    return [
      tag          : pick.name,
      jobFullName  : childFull,
      lastSuccessTs: successByName[pick.name] as long
    ]
  }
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
