pipeline {
    agent any

    stages {
        stage('Clean & Clone') {
            steps {
                cleanWs() 
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building..."
                sh 'docker build --no-cache --target builder -t cjson-builder:latest .'
            }
        }

        stage('Test') {
            steps {
                echo "Testing..."
                sh 'docker build --target tester -t cjson-tester:latest .'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying..."
                sh 'docker build --target deploy -t cjson-deploy:latest .'
                sh 'docker run --rm cjson-deploy:latest'
            }
        }

        stage('Publish') {
            steps {
                echo "Publishing version 1.0.${env.BUILD_NUMBER}..."
                sh """
                docker create --name cjson-extractor cjson-deploy:latest
                docker cp cjson-extractor:/usr/lib/libcjson.so ./libcjson.so
                docker rm cjson-extractor
                tar -czvf cjson-1.0.${env.BUILD_NUMBER}.tar.gz libcjson.so
                """
                archiveArtifacts artifacts: "cjson-1.0.${env.BUILD_NUMBER}.tar.gz", fingerprint: true
            }
        }
    }
    
    post {
        always {
            cleanWs()
            echo "Przestrzeń robocza została wyczyszczona."
        }
    }
}
