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

                echo 'Build completed successfully!'
            }
        }
    }
}