pipeline {
    agent any

    stages {

        stage('Pre-check Docker') {
            steps {
                sh '''
                if ! command -v docker &> /dev/null
                then
                    echo "❌ Docker not installed or not running!"
                    exit 1
                fi
                echo "✅ Docker is available"
                '''
            }
        }

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Somanath2314/zipgo-flask-ci.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                echo "Building Docker image zipgo-svc:4 ..."
                docker build -t zipgo-svc:4 .
                '''
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                echo "Stopping old container if exists..."
                docker stop zipgo-svc || true
                docker rm zipgo-svc || true

                echo "Starting new container..."
                docker run -d -p 12184:5000 --name zipgo-svc zipgo-svc:4

                echo "Container started on port 12184!"
                '''
            }
        }
    }
}

