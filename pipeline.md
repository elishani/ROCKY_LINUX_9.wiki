pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                sh '''
                echo 'Hello World' > file1
                '''
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: "file1"
            }
        }
    }
}

pipeline {
    agent any

    stages {
        stage('Check input') {
            steps {
                sh '''
                    if [ "X`echo $host | grep -i "~~"`" != X ]; then
                        echo "***ERROR: You need to choose host ip\n"
                        exit 1
                    fi
                '''
            }
        }
        stage('Ansible Hello') {
            steps {
                sh '''
                    ansible-playbook /var/lib/jenkins/playbooks/hello_ls.yaml -l $host
                '''
            }
        }
    }
}

pipeline {
    agent any
    stages {
        stage('Hello') {
            steps {
                echo "Hello world"
                    }
            }
        }
    post{
        always{
            slackSend color: "good", message: "Message from Jenkins Pipeline"
            //slackSend channel: '#Jenkins-build', color: 'good', message: "Destroy Applied ${env.JOB_NAME}"
        }
    }
}

pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                sh '''
                echo 'Hello World' > kuku
                '''
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: "kuku"
            }
        }
    }
}
