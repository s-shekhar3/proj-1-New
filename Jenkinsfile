pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = "us-east-1"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git 'https://github.com/s-shekhar3/proj-1-New.git'
            }
        }

        stage('Terraform Init') {
            steps {
                sh 'terraform init'
            }
        }

        stage('Terraform Apply') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-creds'
                ]]) {
                    sh 'terraform apply -auto-approve'
                }
            }
        }

        stage('Get Public IP') {
            steps {
                script {
                    PUBLIC_IP = sh(
                        script: "terraform output -raw public_ip",
                        returnStdout: true
                    ).trim()

                    echo "EC2 Public IP: ${PUBLIC_IP}"
                }
            }
        }

        stage('Prepare Inventory') {
            steps {
                script {
                    writeFile file: 'inventory.ini', text: """
                    [web]
                    ${PUBLIC_IP} ansible_user=ubuntu ansible_ssh_private_key_file=ec2-key.pem
                    """
                }
            }
        }

        stage('Wait for SSH') {
            steps {
                sh '''
                echo "Waiting for EC2 to be ready..."
                sleep 60
                '''
            }
        }

        stage('Run Ansible Playbook') {
            steps {
                sh '''
                chmod 400 ec2-key.pem
                ansible-playbook -i inventory.ini playbook.yml
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }
    }
}