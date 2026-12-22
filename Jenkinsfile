pipeline {
    agent any

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
    }

    environment {
        VAULT_CRED_ID            = "arista-avd-vault-pass"
        DEPLOY_BRANCH            = "main"
        ANSIBLE_COLLECTIONS_PATH = "/var/lib/jenkins/.ansible/collections:/usr/share/ansible/collections"
        AVD_VENV                 = "/opt/avd-venv/bin/activate"
    }

    triggers {
        githubPush()
    }

    stages {
        stage('Verify Checkout & Diff') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    pwd
                    git status -s
                    git log -1 --oneline
                    git fetch origin "${DEPLOY_BRANCH}" --quiet || true
                    if git rev-parse --verify "origin/${DEPLOY_BRANCH}" >/dev/null 2>&1; then
                        echo "=== Diff Summary vs origin/${DEPLOY_BRANCH} ==="
                        git diff --stat "origin/${DEPLOY_BRANCH}...HEAD" || true
                        echo "=== Config/Pipeline Diff vs origin/${DEPLOY_BRANCH} ==="
                        git diff "origin/${DEPLOY_BRANCH}...HEAD" -- group_vars/ ansible.cfg build.yml deploy.yml Jenkinsfile README.md || true
                    fi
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

                        ansible --version
                        ansible-playbook -i inventory.yml build.yml --vault-password-file "${VAULT_PASS_FILE}"
                    '''
                }
            }
        }

        stage('Deploy to DC1 Fabric') {
            when {
                anyOf {
                    branch 'main'
                    expression { env.BRANCH_NAME == null && env.GIT_BRANCH == 'origin/main' }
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

        stage('Backup Diff Summary') {
            when {
                anyOf {
                    branch 'main'
                    expression { env.BRANCH_NAME == null && env.GIT_BRANCH == 'origin/main' }
                }
            }
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    if [ -d config_backup ]; then
                        for pre in config_backup/*_pre_running-config.conf; do
                            [ -e "$pre" ] || continue
                            post="${pre/_pre_/_post_}"
                            echo "=== $(basename "$pre") vs $(basename "$post") ==="
                            diff -u "$pre" "$post" || true
                        done
                    fi
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Arista AVD DC1 pipeline completed for ${GIT_BRANCH ?: 'workspace'} (${GIT_COMMIT ?: 'latest'})."
        }
        failure {
            echo "FAILURE: Arista AVD DC1 pipeline failed. Inspect console log and config_backup/ snapshots."
        }
    }
}
