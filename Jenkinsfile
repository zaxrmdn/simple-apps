pipeline {
    agent { label 'devops' }

    stages {
        stage('Pull SCM') {
            steps {
                git branch: 'main', url: 'https://github.com/zaxrmdn/simple-apps.git'
            }
        }
        
        stage('Build') {
            steps {
                sh'''
                cd apps
                npm install
                '''
            }
        }

        stage('Create ENV') {
            steps {
                withCredentials([
                    file(credentialsId: 'unit-test-credential', variable: 'ENV_FILE')
                ]) {
                    sh '''
                        cp "$ENV_FILE" apps/.env
                    '''
                }
            }
        }
        
        stage('Testing') {
            steps {
                sh'''
                cd apps
                npm test
                npm run test:coverage
                '''
            }
        }
        
        stage('Code Review') {
            steps {
                sh'''
                cd apps
                sonar-scanner \
                  -Dsonar.projectKey=simple-apps \
                  -Dsonar.sources=. \
                  -Dsonar.host.url=http://172.23.1.52:9000 \
                  -Dsonar.token=sqp_6abca0baff03a96e036876c2619aef2761a28432
                '''
            }
        }

        stage('Approval') {
            steps {
                input message: 'Yakin Deploy production? Cek dulu gan', ok:'Deploy bossku!'
            }
        }

        
        stage('Deploy') {
            steps {
                sh'''
                docker compose up --build -d
                '''
            }
        }
        
        
    }
}