pipeline {
    agent any

    options {
        timeout(time: 20, unit: 'MINUTES')
        durabilityHint('PERFORMANCE_OPTIMIZED')
    }

    environment {
        AWS_ACCESS_KEY_ID     = credentials('aws-access-key')
        AWS_SECRET_ACCESS_KEY = credentials('aws-secret-key')
        AWS_DEFAULT_REGION    = 'ap-south-1'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/Suriya-Vijayan/Terraform-CICD.git'
            }
        }

        stage('Terraform Init') {
            steps {
                sh 'terraform init -input=false'
            }
        }

        stage('Terraform Validate') {
            steps {
                sh 'terraform validate'
            }
        }

        stage('Terraform Plan') {
            steps {
                sh 'terraform plan -input=false -no-color'
            }
        }

        stage('Terraform Apply') {
            steps {
                sh 'terraform apply -auto-approve -input=false -no-color'
            }
        }
    }

    post {
        success {
            echo 'Infrastructure provisioned successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}

