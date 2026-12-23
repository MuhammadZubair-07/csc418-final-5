pipeline {
    agent any
    triggers { pollSCM('* * * * *') }
    options { disableConcurrentBuilds() }
    environment {
        NAME   = 'shopcalc-5'
        PORT   = '8005'
        REG_NO = 'FA23-BSE-005'
    }
    stages {
        stage('Build') { steps { sh 'mvn -B clean compile' } }
        stage('Test') {
            steps { sh 'mvn -B test' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }
        stage('Docker Image') { steps { sh 'docker build -t $NAME:$BUILD_NUMBER .' } }
        stage('Approval') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Deploy build ${env.BUILD_NUMBER}?", ok: 'Deploy'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                  docker rm -f $NAME || true
                  docker run -d --name $NAME --restart unless-stopped \
                    -p $PORT:8080 -e REG_NO=$REG_NO $NAME:$BUILD_NUMBER
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                  get() { curl -fsS --retry 10 --retry-delay 2 --retry-all-errors "http://localhost:$PORT/score?x=$1"; }
                  test "$(get 5)" = "40"
                  test "$(get 10)" = "75"
                '''
            }
        }
    }
    post {
        success { echo "SUCCESS: build ${env.BUILD_NUMBER} is live" }
        failure { echo "FAILURE: build ${env.BUILD_NUMBER} failed, check the console log" }
        always  { sh 'docker image prune -af' }
    }
}
