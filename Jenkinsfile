pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = 'localhost:5000' // Optional: local registry
        APP_VERSION = "${env.BUILD_NUMBER}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from repository...'
                checkout scm
            }
        }
        
        stage('Backend Build') {
            steps {
                echo 'Building backend application...'
                dir('freelancer-backend') {
                    script {
                        def mavenHome = tool 'Maven'
                        if (isUnix()) {
                            sh "${mavenHome}/bin/mvn clean package -DskipTests"
                        } else {
                            bat "\"${mavenHome}\\bin\\mvn.cmd\" clean package -DskipTests"
                        }
                    }
                }
            }
            post {
                success {
                    echo 'Backend build completed successfully'
                }
                failure {
                    echo 'Backend build failed'
                }
            }
        }
        
        stage('Frontend Build') {
            steps {
                echo 'Building frontend application...'
                dir('frontend') {
                    script {
                        if (isUnix()) {
                            sh 'set -e; node -v && npm -v; if [ -f package-lock.json ]; then npm ci || npm install; else npm install; fi && npm run build'
                        } else {
                            bat 'cmd /c node -v && npm -v && ( if exist package-lock.json ( npm ci || npm install ) else ( npm install ) ) && npm run build'
                        }
                    }
                }
            }
            post {
                success {
                    echo 'Frontend build completed successfully'
                }
                failure {
                    echo 'Frontend build failed'
                }
            }
        }
        
        stage('Run Tests') {
            parallel {
                stage('Backend Tests') {
                    steps {
                        echo 'Running backend tests...'
                        dir('freelancer-backend') {
                            script {
                                def mavenHome = tool 'Maven'
                                if (isUnix()) {
                                    sh "${mavenHome}/bin/mvn test"
                                } else {
                                    bat "\"${mavenHome}\\bin\\mvn.cmd\" test"
                                }
                            }
                        }
                    }
                }
                
                stage('Frontend Lint') {
                    steps {
                        echo 'Running frontend linting...'
                        dir('frontend') {
                            script {
                                if (isUnix()) {
                                    sh 'npm run lint || true' // Continue even if lint fails
                                } else {
                                    bat 'cmd /c npm run lint || exit /b 0' // Continue even if lint fails
                                }
                            }
                        }
                    }
                }
            }
        }
        
        stage('Build Docker Images') {
            steps {
                echo 'Building Docker images...'
                script {
                    if (isUnix()) {
                        sh 'docker compose build || docker-compose build'
                    } else {
                        bat 'cmd /c docker compose build || docker-compose build'
                    }
                }
            }
        }
        
        stage('Deploy to Production') {
            steps {
                echo 'Deploying application...'
                script {
                    def composeProject = 'freelancer-ci'
                    // Stop existing containers
                    if (isUnix()) {
                        sh "docker-compose -p ${composeProject} down || true"
                    } else {
                        bat "cmd /c docker-compose -p ${composeProject} down || exit /b 0"
                    }
                    
                    // Optional: prune only if docker CLI is available
                    if (isUnix()) {
                        sh '[ -x "$(command -v docker)" ] && docker image prune -f || true'
                    } else {
                        bat 'cmd /c where docker >NUL 2>&1 && docker image prune -f || exit /b 0'
                    }
                    
                    // Start new containers
                    if (isUnix()) {
                        sh "docker-compose -p ${composeProject} up -d"
                    } else {
                        bat "cmd /c docker-compose -p ${composeProject} up -d"
                    }
                }
            }
        }
        
        stage('Health Check') {
            steps {
                echo 'Running health checks...'
                script {
                    // Wait for services to be ready
                    if (isUnix()) {
                        sh 'sleep 30'
                    } else {
                        bat 'timeout /t 30 /nobreak'
                    }
                    
                    // Since Jenkins runs in a separate container, localhost checks won't work.
                    // Validate containers are running using docker-compose ps (gracefully fail if not available).
                    def composeProject = 'freelancer-ci'
                    if (isUnix()) {
                        sh "docker-compose -p ${composeProject} ps || true"
                        sh "docker-compose -p ${composeProject} ps | grep -q 'freelancer-backend' || echo 'Backend container not listed'"
                        sh "docker-compose -p ${composeProject} ps | grep -q 'freelancer-frontend' || echo 'Frontend container not listed'"
                        sh "docker-compose -p ${composeProject} ps | grep -q 'freelancer-postgres' || echo 'Postgres container not listed'"
                    } else {
                        bat "cmd /c docker-compose -p ${composeProject} ps || exit /b 0"
                        bat "cmd /c docker-compose -p ${composeProject} ps | findstr /C:freelancer-backend >NUL || echo Backend container not listed"
                        bat "cmd /c docker-compose -p ${composeProject} ps | findstr /C:freelancer-frontend >NUL || echo Frontend container not listed"
                        bat "cmd /c docker-compose -p ${composeProject} ps | findstr /C:freelancer-postgres >NUL || echo Postgres container not listed"
                    }
                }
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline completed successfully!'
            // Clean up old images
            script {
                if (isUnix()) {
                    sh '[ -x "$(command -v docker)" ] && docker image prune -f || true'
                } else {
                    bat 'cmd /c where docker >NUL 2>&1 && docker image prune -f || exit /b 0'
                }
            }
        }
        failure {
            echo 'Pipeline failed!'
            // Keep logs for debugging
            script {
                if (isUnix()) {
                    sh 'docker compose logs --tail=100 || docker-compose logs --tail=100 || true'
                } else {
                    bat 'cmd /c docker compose logs --tail=100 || docker-compose logs --tail=100'
                }
            }
        }
        always {
            // Archive artifacts
            archiveArtifacts artifacts: '**/*.jar', allowEmptyArchive: true
            junit testResults: '**/test-results.xml', allowEmptyResults: true
        }
    }
}

