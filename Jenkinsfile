pipeline {
    agent any

    parameters {
        choice(name: 'TARGET_ACCOUNT_ID', choices: [
            '728982414364-Audit', '249270761265-CDC-Dev', '505613024042-CDC-Prod',
            '482560881915-Deepak-G', '505314513609-FF-Dev', '733335573307-Log-Archive',
            '241266299283-PFQA', '400107536981-platform', '675635073040-PokerProd',
            '211284569580-PokerQA', '218317058304-RnD', '449954873662-Specialized_Research'
        ], description: 'Select AWS Account ID')

        choice(name: 'ROLE_ARN', choices: [
            'arn:aws:iam::249270761265:role/Jenkins-role-CDC-DEV',
            'arn:aws:iam::505613024042:role/Jenkins-role-CDC-PROD',
            'arn:aws:iam::482560881915:role/Jenkins-role-Deepak-G',
            'arn:aws:iam::505314513609:role/Jenkins-role-DEV',
            'arn:aws:iam::241266299283:role/Jenkins-role',
            'arn:aws:iam::400107536981:role/Jenkins-role-PLATFORM',
            'arn:aws:iam::218317058304:role/Jenkins-role-DR',
            'arn:aws:iam::675635073040:role/Jenkins-role-RummyProd',
            'arn:aws:iam::449954873662:role/Jenkins-role-POC'
        ], description: 'Select IAM Role ARN')

        choice(name: 'AWS_REGION', choices: ['us-east-1', 'us-east-2', 'us-west-1', 'us-west-2', 'ap-south-1', 'ap-south-2', 'eu-central-1'], description: 'AWS region where the resources will be created')

        string(name: 'VPC_ID', description: 'Provide VPC id in which services will be launched')
        string(name: 'VPC_CIDR', description: 'Provide VPC cidr of vpc in which services will be launched')
        string(name: 'INSTANCE_PUB_SUBNET', description: 'Provide Subnet ID to be used as Public subnet for ec2 instance in Avalability Zone 2 (AZ2)')
        string(name: 'INSTANCE_PVT_SUBNET', description: 'Provide Subnet ID to be used as Private subnet for ec2 instance in Avalability Zone 1 (AZ1)')
        string(name: 'PRIVATE_SUBNET', description: 'Provide list of private subnets to be used for LB')
        string(name: 'PUBLIC_SUBNET', description: 'Provide list of public subnets to be used for LB')
        string(name: 'KEY_NAME', description: 'Provide value for key-pair name')
        string(name: 'APP_TAG', description: 'Provide value for APP tag key')
        string(name: 'DOMAIN_TAG', description: 'Provide value for domain tag key')
        string(name: 'SSL_CERTIFICATE_ARN', description: 'Provide ARN for SSL certificate to be used for HTTPS Listener')

        

        choice(name: 'DESTROY_ALL', choices: ['false', 'true'], description: 'Set to true to destroy the resources, false to skip')
    }

    environment {
        AWS_REGION = "${params.AWS_REGION}"
        STATE_BUCKET = "iaac-terraform-backend-state-file-hyd"
        STATE_FILE = "terraform/state/rnd-hyd-rummy-dryrun3/${params.TARGET_ACCOUNT_ID}/${params.APP_TAG}-${params.DOMAIN_TAG}.tfstate"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scmGit(branches: [[name: 'main']], extensions: [], userRemoteConfigs: [[credentialsId: 'iaac-tf-automation', url: 'http://gitlab.corp.hdworks.in/it-cloud-infrastructure-services/iaac-project/aws-rummy-setup-rnd-hyd-dryrun3.git']])
            }
        }

        stage('Assume Cross-Account Role') {
            steps {
                script {
                    def roleArn = "${params.ROLE_ARN}"
                    def assumeRoleCommand = """
                        aws sts assume-role --role-arn "${roleArn}" --role-session-name "jenkins-session" --output json
                    """
                    def credentials = sh(script: assumeRoleCommand, returnStdout: true).trim()
                    def json = readJSON text: credentials

                    env.AWS_ACCESS_KEY_ID = json.Credentials.AccessKeyId
                    env.AWS_SECRET_ACCESS_KEY = json.Credentials.SecretAccessKey
                    env.AWS_SESSION_TOKEN = json.Credentials.SessionToken // Corrected as per previous discussion
                }
            }
        }

        stage('Destroy Resources if DESTROY_ALL is true') {
            when {
                expression { params.DESTROY_ALL == 'true' }
            }
            steps {
                echo 'Destroying resources...'
                sh """
                    terraform init \\
                        -backend-config="bucket=${STATE_BUCKET}" \\
                        -backend-config="key=${STATE_FILE}" \\
                        -backend-config=region=${AWS_REGION} \\
                        -force-copy
                """
                sh 'terraform validate'
                sh """
                    terraform destroy -auto-approve \\
                    -var="target_account_id=${params.TARGET_ACCOUNT_ID}" \\
                    -var="aws_region=${params.AWS_REGION}" \\
                    -var="role_arn=${params.ROLE_ARN}" \\
                    -var="vpc_id=${params.VPC_ID}" \\
                    -var="vpc_cidr=${params.VPC_CIDR}" \\
                    -var="key_name=${params.KEY_NAME}" \\
                    -var='instance_pub_subnet=${params.INSTANCE_PUB_SUBNET}' \\
                    -var='instance_pvt_subnet=${params.INSTANCE_PVT_SUBNET}' \\
                    -var='public_subnet=${params.PUBLIC_SUBNET}' \\
                    -var='private_subnet=${params.PRIVATE_SUBNET}' \\
                    -var="ssl_certificate_arn=${params.SSL_CERTIFICATE_ARN}" \\
                    -var="app_tag=${params.APP_TAG}" \\
                    -var="domain_tag=${params.DOMAIN_TAG}"
                """
            }
        }

        stage('Deploy Resources if DESTROY_ALL is false') {
            when {
                expression { params.DESTROY_ALL == 'false' }
            }
            steps {
                echo 'Deploying resources...'
                sh """
                    terraform init \\
                        -backend-config="bucket=${STATE_BUCKET}" \\
                        -backend-config="key=${STATE_FILE}" \\
                        -backend-config=region=${AWS_REGION} \\
                        -force-copy
                """
                sh 'terraform validate'
                sh """
                    terraform plan \\
                    -var="target_account_id=${params.TARGET_ACCOUNT_ID}" \\
                    -var="aws_region=${params.AWS_REGION}" \\
                    -var="role_arn=${params.ROLE_ARN}" \\
                    -var="vpc_id=${params.VPC_ID}" \\
                    -var="vpc_cidr=${params.VPC_CIDR}" \\
                    -var="key_name=${params.KEY_NAME}" \\
                    -var='instance_pub_subnet=${params.INSTANCE_PUB_SUBNET}' \\
                    -var='instance_pvt_subnet=${params.INSTANCE_PVT_SUBNET}' \\
                    -var='public_subnet=${params.PUBLIC_SUBNET}' \\
                    -var='private_subnet=${params.PRIVATE_SUBNET}' \\
                    -var="ssl_certificate_arn=${params.SSL_CERTIFICATE_ARN}" \\
                    -var="app_tag=${params.APP_TAG}" \\
                    -var="domain_tag=${params.DOMAIN_TAG}"
                """
                script {
                    try {
                        sh """
                            terraform apply -auto-approve \\
                            -var="target_account_id=${params.TARGET_ACCOUNT_ID}" \\
                            -var="aws_region=${params.AWS_REGION}" \\
                            -var="role_arn=${params.ROLE_ARN}" \\
                            -var="vpc_id=${params.VPC_ID}" \\
                            -var="vpc_cidr=${params.VPC_CIDR}" \\
                            -var="key_name=${params.KEY_NAME}" \\
                            -var='instance_pub_subnet=${params.INSTANCE_PUB_SUBNET}' \\
                            -var='instance_pvt_subnet=${params.INSTANCE_PVT_SUBNET}' \\
                            -var='public_subnet=${params.PUBLIC_SUBNET}' \\
                            -var='private_subnet=${params.PRIVATE_SUBNET}' \\
                            -var="ssl_certificate_arn=${params.SSL_CERTIFICATE_ARN}" \\
                            -var="app_tag=${params.APP_TAG}" \\
                            -var="domain_tag=${params.DOMAIN_TAG}" 
                        """
                    } catch (Exception e) {
                        echo "Terraform apply failed: ${e.message}"
                        error("Terraform apply failed. Review state file and fix issues before retrying.")
                    }
                }
            }
        }

        stage('Display Terraform Outputs') {
            when {
                expression { params.DESTROY_ALL == 'false' } // Only display outputs if resources were deployed
            }
            steps {
                script {
                    echo 'Fetching Terraform Outputs...'
                    def terraformOutputs = sh(script: 'terraform output -json', returnStdout: true).trim()

                    // Parse the JSON output
                    def outputs = readJSON text: terraformOutputs

                    echo "--- Terraform Outputs ---"

                    // Iterate and display general outputs, skipping the EC2 arrays for now
                    outputs.each { key, value ->
                        if (!['ec2_instance_ids', 'ec2_instance_names', 'ec2_private_ips', 'ec2_public_ips'].contains(key)) {
                            echo "  ${key}:"
                            echo "    Description: ${value.description ?: 'No description provided.'}" // Handle missing description
                            echo "    Value: ${value.value}"
                            echo ""
                        }
                    }

                    // Special handling for EC2 instances: Name - Private IP
                    if (outputs.ec2_instance_names && outputs.ec2_private_ips &&
                        outputs.ec2_instance_names.value instanceof List &&
                        outputs.ec2_private_ips.value instanceof List &&
                        outputs.ec2_instance_names.value.size() == outputs.ec2_private_ips.value.size()) {

                        echo "--- EC2 Instances Details (Name - Private IP) ---"
                        for (int i = 0; i < outputs.ec2_instance_names.value.size(); i++) {
                            def instanceName = outputs.ec2_instance_names.value[i]
                            def privateIp = outputs.ec2_private_ips.value[i]
                            echo "  ${instanceName} - ${privateIp}"
                        }
                        echo "--- End of EC2 Instances Details ---"
                        echo ""
                    } else {
                        echo "Warning: Could not display EC2 instance names and private IPs in desired format."
                        echo "  Missing or mismatched EC2 outputs:"
                        echo "    ec2_instance_ids: ${outputs.ec2_instance_ids?.value ?: 'Not found'}"
                        echo "    ec2_instance_names: ${outputs.ec2_instance_names?.value ?: 'Not found'}"
                        echo "    ec2_private_ips: ${outputs.ec2_private_ips?.value ?: 'Not found'}"
                        echo "    ec2_public_ips: ${outputs.ec2_public_ips?.value ?: 'Not found'}"
                        echo ""
                    }

                    echo "--- End of All Terraform Outputs ---"
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }
        success {
            echo 'Operation was successful!'
        }
        failure {
            echo 'Operation failed.'
        }
    }
}