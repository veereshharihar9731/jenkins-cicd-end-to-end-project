pipeline {
    agent {
        label 'build-agent'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Jenkins CI/CD project started!'
                echo 'Running on Build-Agent'

                sh 'pwd'
                sh 'ls -l application/'
                sh 'test -f application/index.html'

                echo 'Application source code verified!'
            }
        }
    }
}