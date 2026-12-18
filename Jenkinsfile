pipeline {
    agent any

    environment {
        SUM_PY_PATH    = "sum.py"
        TEST_FILE_PATH = "test_variables.txt"
        DIR_PATH       = "."
    }

    stages {
        stage('Build') {
            steps {
                sh "docker build -t sum-app ${DIR_PATH}"
            }
        }

        stage('Run') {
            steps {
                script {
                    def output = sh(script: 'docker run -d sum-app', returnStdout: true)
                    echo "RAW docker run output: [${output}]"
                    def id = output?.trim()
                    if (!id) {
                        error "Docker did not return a container ID"
                    }
                    env.CONTAINER_ID = id
                    echo "Started container: ${env.CONTAINER_ID}"
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    def testLines = readFile(TEST_FILE_PATH).split('\n')
                    for (line in testLines) {
                        if (line.trim() == "") continue
                        def vars = line.trim().split('\\s+')
                        def arg1 = vars[0]
                        def arg2 = vars[1]
                        def expectedSum = vars[2].toFloat()

                        def output = sh(script: "docker exec ${env.CONTAINER_ID} python /app/sum.py ${arg1} ${arg2}", returnStdout: true)
                        def result = output.split('\n')[-1].trim().toFloat()
                        if (Math.abs(result - expectedSum) < 0.0001) {
                            echo "SUCCESS: ${arg1} + ${arg2} = ${result} (expected ${expectedSum})"
                        } else {
                            error "FAILURE: ${arg1} + ${arg2} returned ${result}, expected ${expectedSum}"
                        }
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials', 
                        usernameVariable: 'DOCKER_USERNAME', 
                        passwordVariable: 'DOCKER_TOKEN')]) {
                    sh 'echo $DOCKER_TOKEN | docker login -u $DOCKER_USERNAME --password-stdin'
                    sh 'docker tag sum-app $DOCKER_USERNAME/sum-app:latest'
                    sh 'docker push $DOCKER_USERNAME/sum-app:latest'
                }
            }
        }
    }

    post {
        always {
            script {
                if (env.CONTAINER_ID?.trim()) {
                    sh "docker stop ${env.CONTAINER_ID} || true"
                    sh "docker rm ${env.CONTAINER_ID} || true"
                }
            }
        }
    }
}