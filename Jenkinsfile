
pipeline {
    agent {
        label 'build-agent'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Running on Build-Agent'

                sh 'pwd'
                sh 'ls -l application/'
                sh 'test -f application/index.html'

                echo 'Application source code verified!'
            }
        }

        stage('Build') {
            steps {
                echo 'Starting application build'

                sh 'mkdir -p dist'
                sh 'cp application/index.html dist/index.html'
                sh 'echo "Build Version: 2.0" > dist/build-info.txt'

                sh 'ls -l dist/'

                stash name: 'build-output', includes: 'dist/**'

                archiveArtifacts artifacts: 'dist/**', fingerprint: true

                echo 'Build completed successfully!'
            }
        }

        stage('Test') {
            agent {
                label 'test-agent'
            }

            steps {
                echo 'Running tests on Test-Agent'

                unstash 'build-output'

                sh 'test -s dist/index.html'
                sh 'test -s dist/build-info.txt'
                sh 'grep -q "Middleware Operations Dashboard" dist/index.html'

                echo 'All application tests passed!'
            }
        }

        stage('Deploy to Local Nginx') {
            agent {
                label 'deploy-agent'
            }

            steps {
                echo 'Deploying to local Docker Nginx'

                unstash 'build-output'

                sh 'cp dist/* /usr/share/nginx/html/'

                sh 'ls -l /usr/share/nginx/html/'

                echo 'Local deployment completed!'
            }
        }

        stage('Deploy to AWS EC2') {
            agent {
                label 'deploy-agent'
            }

            steps {
                echo 'Deploying application to AWS EC2'

                unstash 'build-output'

                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ec2-jenkins-deploy-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        scp -o StrictHostKeyChecking=accept-new \
                            -i "$SSH_KEY" \
                            dist/* \
                            "$SSH_USER@13.210.69.67:/usr/share/nginx/html/"

                        ssh -o StrictHostKeyChecking=accept-new \
                            -i "$SSH_KEY" \
                            "$SSH_USER@13.210.69.67" \
                            "ls -l /usr/share/nginx/html/"
                    '''
                }

                echo 'AWS EC2 deployment completed!'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
            echo 'Local Website: http://localhost:8082'
            echo 'AWS Website: http://13.210.69.67'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check the console output.'
        }
    }
}
