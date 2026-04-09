pipeline {
    agent none
    triggers {
        cron('0 0 * * 1')
    }
    environment {
        IMAGE_NAME = 's3cmd'
    }
    stages {
        stage('MultiArch Builds')
        {
            matrix
            {
                axes
                {
                    axis
                    {
                        name 'AGENT'
                        values 'jupyter', 'jupyter-arm'
                    }
                }
                stages
                {
                    stage('Build-Test-Deploy')
                    {
                        agent
                        {
                            label "${AGENT}"
                        }
                        stages
                        {
                            stage('Build')
                            {
                                steps
                                {
                                    script
                                    {
                                        if(currentBuild.getBuildCauses('com.cloudbees.jenkins.GitHubPushCause').size()
                                        || currentBuild.getBuildCauses('jenkins.branch.BranchIndexingCause').size())
                                        {
                                            scmSkip(deleteBuild: true, skipPattern: '.*\\[ci skip\\].*')
                                        }
                                    }
                                    echo "NODE_NAME = ${env.NODE_NAME}"
                                    sh 'podman build -t localhost/$IMAGE_NAME --pull --force-rm --no-cache .'
                                }
                                post
                                {
                                    unsuccessful
                                    {
                                        sh 'podman rmi -i localhost/$IMAGE_NAME || true'
                                    }
                                }
                            }
                            stage('Test')
                            {
                                steps
                                {
                                    sh 'podman run -it --rm --pull=never localhost/$IMAGE_NAME which md5sum'
                                    sh 'podman run -it --rm --pull=never localhost/$IMAGE_NAME which s3cmd'
                                    sh 'podman run -it --rm --pull=never localhost/$IMAGE_NAME which zip'
                                }
                                post
                                {
                                    unsuccessful
                                    {
                                        sh 'podman rmi -i localhost/$IMAGE_NAME || true'
                                    }
                                }
                            }
                            stage('Deploy')
                            {
                                when { branch 'main' }
                                environment
                                {
                                    DOCKER_HUB_CREDS = credentials('DockerHubToken')
                                    IMG_SUFFIX = """${sh(returnStdout: true, script: '[ "jupyter-arm" == "$AGENT" ] && echo "-aarch64" || echo "-amd64"').trim()}"""
                                }
                                steps
                                {
                                   sh 'skopeo copy containers-storage:localhost/$IMAGE_NAME docker://docker.io/ucsb/$IMAGE_NAME:latest${IMG_SUFFIX} --dest-username $DOCKER_HUB_CREDS_USR --dest-password $DOCKER_HUB_CREDS_PSW'
                                   sh 'skopeo copy containers-storage:localhost/$IMAGE_NAME docker://docker.io/ucsb/$IMAGE_NAME:v$(date "+%Y%m%d")${IMG_SUFFIX} --dest-username $DOCKER_HUB_CREDS_USR --dest-password $DOCKER_HUB_CREDS_PSW'
                                }
                                post
                                {
                                    always
                                    {
                                        sh 'podman rmi -i localhost/$IMAGE_NAME || true'
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
        stage('Manifest Tag Sync')
        {
            when { branch 'main' }
            agent { label 'podman' }
            environment
            {
                DOCKER_HUB_CREDS = credentials('DockerHubToken')
            }
            steps
            {
                sh 'podman manifest create ucsb/$IMAGE_NAME:latest'
                sh 'podman manifest add ucsb/$IMAGE_NAME:latest docker://docker.io/ucsb/$IMAGE_NAME:latest-aarch64 --creds $DOCKER_HUB_CREDS_USR:$DOCKER_HUB_CREDS_PSW'
                sh 'podman manifest add ucsb/$IMAGE_NAME:latest docker://docker.io/ucsb/$IMAGE_NAME:latest-amd64 --creds $DOCKER_HUB_CREDS_USR:$DOCKER_HUB_CREDS_PSW'
                sh 'podman manifest push ucsb/$IMAGE_NAME:latest docker://docker.io/ucsb/$IMAGE_NAME:latest --creds $DOCKER_HUB_CREDS_USR:$DOCKER_HUB_CREDS_PSW'
                sh 'podman manifest push ucsb/$IMAGE_NAME:latest docker://docker.io/ucsb/$IMAGE_NAME:v$(date "+%Y%m%d") --creds $DOCKER_HUB_CREDS_USR:$DOCKER_HUB_CREDS_PSW'
            }
            post
            {
                always
                {
                    sh 'podman manifest rm ucsb/$IMAGE_NAME:latest || true'
                }
            }
        }
    }
    post {
        success {
            slackSend(channel: '#infrastructure-build', username: 'jenkins', color: 'good', message: "Build ${env.JOB_NAME} ${env.BUILD_NUMBER} just finished successfull! (<${env.BUILD_URL}|Details>)")
        }
        failure {
            slackSend(channel: '#infrastructure-build', username: 'jenkins', color: 'danger', message: "Uh Oh! Build ${env.JOB_NAME} ${env.BUILD_NUMBER} had a failure! (<${env.BUILD_URL}|Find out why>).")
        }
    }
}
