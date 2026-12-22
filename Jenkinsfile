pipeline {
    agent any

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '15'))
        disableConcurrentBuilds()
    }

    environment {
        REPO_DIR        = "/home/ansible/arista_avd_dc1_Dec2026"
        AVD_VENV        = "/opt/avd-venv/bin/activate"
        VAULT_CRED_ID   = "arista-avd-vault-pass"
        DEPLOY_BRANCH   = "main"
    }

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout & Sync Repo') {
            steps {
                dir("${REPO_DIR}") {
                    sh '''
                        set -euo pipefail
                        git fetch --all --prune
                        git checkout ${GIT_BRANCH:-${DEPLOY_BRANCH}}
                        git pull --ff-only origin ${GIT_BRANCH:-${DEPLOY_BRANCH}}
                        git log -1 --oneline
                    '''
                }
            }
        }

        stage('Build Intended Configs & Docs') {
            steps {
                dir("${REPO_DIR}") {
                    withCredentials([file(credentialsId: "${VAULT_CRED_ID}", variable: 'VAULT_PASS_FILE')]) {
                        sh '''
                            set -euo pipefail
                            if [ -f "${AVD_VENV}" ]; then
                                . "${AVD_VENV}"
                            fi
                            ansible-playbook -i inventory.yml build.yml --vault-password-file "${VAULT_PASS_FILE}"
                        '''
                    }
                }
            }
        }

        stage('Deploy to DC1 Fabric') {
            when {
                anyOf {
                    branch 'main'
                    branch 'master'
                }
            }
            steps {
                dir("${REPO_DIR}") {
                    withCredentials([file(credentialsId: "${VAULT_CRED_ID}", variable: 'VAULT_PASS_FILE')]) {
                        sh '''
                            set -euo pipefail
                            if [ -f "${AVD_VENV}" ]; then
                                . "${AVD_VENV}"
                            fi
                            ansible-playbook -i inventory.yml deploy.yml --vault-password-file "${VAULT_PASS_FILE}"
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo "Arista AVD DC1 pipeline succeeded for commit ${GIT_COMMIT ?: 'latest'}."
        }
        failure {
            echo "Arista AVD DC1 pipeline failed. Check build console output and pre/post backups in config_backup/."
        }
    }
}
