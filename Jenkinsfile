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
                sh 'echo "Build Version: 1.0" > dist/build-info.txt'

                sh 'ls -l dist/'

                stash name: 'build-output', includes: 'dist/**'
		archiveArtifacts artifacts: 'dist/**', fingerprint: true

                echo 'Build completed and output transferred!'
            }
        }

        stage('Test') {
            agent {
                label 'test-agent'
            }

            steps {
                echo 'Running tests on Test-Agent'

                unstash 'build-output'

                sh 'pwd'
                sh 'ls -l dist/'
                sh 'test -s dist/index.html'
                sh 'test -s dist/build-info.txt'
                sh 'grep -q "Middleware Operations Dashboard" dist/index.html'

                echo 'All application tests passed!'
            }
        }
        stage('Deploy') {
            agent {
                label 'deploy-agent'
            }

            steps {
                echo 'Deploying application to Nginx'

                unstash 'build-output'

                sh 'cp dist/* /usr/share/nginx/html/'

                sh 'ls -l /usr/share/nginx/html/'

                echo 'Application deployed successfully!'
            }
        }
    }
}