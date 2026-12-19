
pipeline {
    agent any

    environment {
        EC2_USER = 'ubuntu'
        EC2_HOST = '16.4.38.197'
        DEPLOY_DIR = '/opt/jenkins-app'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/thilipkumar-dev/Jenkins-ec2-deployment.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:/Users/Thilipkumar/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m pip install -r requirements.txt'
                bat '"C:/Users/Thilipkumar/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m pip install pytest'
            }
        }

        stage('Run Tests') {
            steps {
                bat '"C:/Users/Thilipkumar/AppData/Local/Python/pythoncore-3.15-64/python.exe" -m pytest tests/ -v'
            }
        }

        stage('Package Application') {
            steps {
                bat 'tar -czf application.tar.gz app.py requirements.txt'
            }
        }

        stage('Deploy to EC2') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ec2-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    bat '''
                    icacls "%SSH_KEY%" /setowner "NT AUTHORITY\\SYSTEM"
                    if errorlevel 1 exit /b 1

                    icacls "%SSH_KEY%" /inheritance:r
                    if errorlevel 1 exit /b 1

                    icacls "%SSH_KEY%" /grant:r "*S-1-5-18:F"
                    if errorlevel 1 exit /b 1

                    scp -i "%SSH_KEY%" -o StrictHostKeyChecking=accept-new application.tar.gz %SSH_USER%@%EC2_HOST%:%DEPLOY_DIR%/
                    if errorlevel 1 exit /b 1

                    ssh -i "%SSH_KEY%" -o StrictHostKeyChecking=accept-new %SSH_USER%@%EC2_HOST% "cd %DEPLOY_DIR% && tar -xzf application.tar.gz && python3 -m venv venv && venv/bin/pip install -r requirements.txt && sudo systemctl restart jenkins-app"
                    if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ec2-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    bat '''
                    icacls "%SSH_KEY%" /setowner "NT AUTHORITY\\SYSTEM"
                    if errorlevel 1 exit /b 1

                    icacls "%SSH_KEY%" /inheritance:r
                    if errorlevel 1 exit /b 1

                    icacls "%SSH_KEY%" /grant:r "*S-1-5-18:F"
                    if errorlevel 1 exit /b 1

                    ssh -i "%SSH_KEY%" -o StrictHostKeyChecking=accept-new %SSH_USER%@%EC2_HOST% "sudo systemctl is-active jenkins-app"
                    if errorlevel 1 exit /b 1
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Application successfully deployed to AWS EC2!'
        }

        failure {
            echo 'Deployment failed. Check Console Output.'
        }
    }
}
