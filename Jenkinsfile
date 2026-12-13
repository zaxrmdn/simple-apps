
pipeline {
    agent { label 'devops' }

    stages {
        stage('Pull SCM') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/zaxrmdn/simple-apps.git'
            }
        }

        stage('Build') {
            steps {
                dir('apps') {
                    sh '''
                        npm install
                    '''
                }
            }
        }

        stage('Create ENV') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'unit-test-credential',
                        variable: 'ENV_FILE'
                    )
                ]) {
                    sh '''
                        set +x
                        cp "$ENV_FILE" apps/.env
                        chmod 600 apps/.env
                    '''
                }
            }
        }

        stage('Testing') {
            steps {
                dir('apps') {
                    sh '''
                        npm test
                        npm run test:coverage
                    '''
                }
            }
        }

        stage('Code Review') {
            steps {
                withCredentials([
                    string(credentialsId: 'sonar-key', variable: 'SONAR_PROJECT_KEY'),
                    string(credentialsId: 'sonar-host', variable: 'SONAR_HOST_URL'),
                    string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')
                ]) {
                    dir('apps') {
                        sh '''
                            set +x

                            sonar-scanner \
                              -Dsonar.projectKey="$SONAR_PROJECT_KEY" \
                              -Dsonar.sources=. \
                              -Dsonar.host.url="$SONAR_HOST_URL" \
                              -Dsonar.token="$SONAR_TOKEN"
                        '''
                    }
                }
            }
        }

        stage('Approval') {
            steps {
                input(
                    message: 'Yakin Deploy production? Cek dulu gan',
                    ok: 'Deploy bossku!'
                )
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    string(credentialsId: 'apps-db', variable: 'APPS_DB'),
                    string(credentialsId: 'apps-db-host', variable: 'APPS_DB_HOST'),
                    string(credentialsId: 'apps-db-user', variable: 'APPS_DB_USER'),
                    string(credentialsId: 'apps-db-password', variable: 'APPS_DB_PASSWORD')
                ]) {
                    sh '''
                        set +x

                        export APPS_DB
                        export APPS_DB_HOST
                        export APPS_DB_USER
                        export APPS_DB_PASSWORD

                        docker compose up -d --build
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''
                rm -f apps/.env
            '''
        }
    }
}
