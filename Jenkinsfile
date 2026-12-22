pipeline {
    agent any

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '15'))
        disableConcurrentBuilds()
    }

    environment {
        AVD_VENV      = "/opt/avd-venv/bin/activate"
        VAULT_CRED_ID = "arista-avd-vault-pass"
        DEPLOY_BRANCH = "main"
    }

    triggers {
        githubPush()
    }

    stages {
        stage('Verify Checkout') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    pwd
                    git status -s
                    git log -1 --oneline
                '''
            }
        }

        stage('Build Intended Configs & Docs') {
            steps {
                withCredentials([string(credentialsId: "${VAULT_CRED_ID}", variable: 'VAULT_PASS')]) {
                    sh '''#!/bin/bash
                        set -euo pipefail
                        VAULT_PASS_FILE="$(mktemp)"
                        trap 'rm -f "${VAULT_PASS_FILE}"' EXIT
                        printf '%s' "${VAULT_PASS}" > "${VAULT_PASS_FILE}"
                        chmod 600 "${VAULT_PASS_FILE}"
                        if [ -f "${AVD_VENV}" ]; then
                            . "${AVD_VENV}"
                        fi
                        ansible-playbook -i inventory.yml build.yml --vault-password-file "${VAULT_PASS_FILE}"
                    '''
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
                withCredentials([string(credentialsId: "${VAULT_CRED_ID}", variable: 'VAULT_PASS')]) {
                    sh '''#!/bin/bash
                        set -euo pipefail
                        VAULT_PASS_FILE="$(mktemp)"
                        trap 'rm -f "${VAULT_PASS_FILE}"' EXIT
                        printf '%s' "${VAULT_PASS}" > "${VAULT_PASS_FILE}"
                        chmod 600 "${VAULT_PASS_FILE}"
                        if [ -f "${AVD_VENV}" ]; then
                            . "${AVD_VENV}"
                        fi
                        ansible-playbook -i inventory.yml deploy.yml --vault-password-file "${VAULT_PASS_FILE}"
                    '''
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
