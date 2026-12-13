pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
        timeout(time: 20, unit: 'MINUTES')
    }

    triggers { pollSCM('H/2 * * * *') }

    environment {
        HUB_REPOSITORY = 'ivanoivan/flask-todolist'
        COMPOSE_FILE = 'compose.ci.yaml'
        COURSE_FLASK_SECRET_KEY = credentials('flask-secret')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.REVISION = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
                    env.COURSE_IMAGE = env.HUB_REPOSITORY + ':' + env.REVISION.take(12)
                }
                echo "Git revision: ${env.REVISION}"
            }
        }

        stage('Tests') {
            steps { sh 'docker compose -f "$COMPOSE_FILE" --profile test run --build --rm tests' }
        }

        stage('SonarQube Quality Gate') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        docker run --rm --network course21-quality \
                            --mount "type=bind,source=$WORKSPACE,target=/usr/src,readonly" \
                            -e SONAR_HOST_URL=http://sonarqube:9000 -e SONAR_TOKEN \
                            sonarsource/sonar-scanner-cli:latest \
                            -Dsonar.working.directory=/tmp/course21-scanner \
                            -Dsonar.qualitygate.wait=true -Dsonar.qualitygate.timeout=180 \
                            "-Dsonar.projectVersion=$REVISION"
'''
                }
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build --target base --label "org.opencontainers.image.revision=$REVISION" --tag "$COURSE_IMAGE" .'
            }
        }

        stage('Publish to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_TOKEN')]) {
                    sh '''
                        set +x
                        if [ "$HUB_USER" != "${HUB_REPOSITORY%%/*}" ] || [ -z "$HUB_TOKEN" ]; then
                            echo 'Check the username and token in Jenkins credential dockerhub.' >&2
                            exit 1
                        fi

                        registry_config=$(mktemp -d)
                        trap 'rm -rf -- "$registry_config"' EXIT
                        printf '%s' "$HUB_TOKEN" |
                            docker --config "$registry_config" login --username "$HUB_USER" --password-stdin
                        docker --config "$registry_config" push "$COURSE_IMAGE"
                        docker --config "$registry_config" pull "$COURSE_IMAGE"
'''
                }
            }
        }

        stage('Deploy via NGINX') {
            steps { sh 'docker compose -f "$COMPOSE_FILE" up -d --pull never todolist nginx' }
        }

        stage('Verify') {
            steps {
                sh '''
                    set +x
                    container=$(docker compose -f "$COMPOSE_FILE" ps -q todolist)
                    if [ -z "$container" ]; then
                        echo 'Application container is missing.' >&2
                        exit 1
                    fi
                    revision=$(docker inspect --format '{{index .Config.Labels "org.opencontainers.image.revision"}}' "$container")
                    if [ "$revision" != "$REVISION" ]; then
                        echo "Unexpected revision: $revision" >&2
                        exit 1
                    fi
                    for attempt in $(seq 15); do
                        if page=$(curl --noproxy '*' --fail --silent --max-time 4 http://127.0.0.1:8081/); then
                            case "$page" in
                                *'<title>Flodolist</title>'*)
                                    echo "NGINX responded successfully, deployed Git revision $revision"
                                    exit 0
                                    ;;
                            esac
                        fi
                        sleep 2
                    done
                    echo 'Application did not pass the HTTP check.' >&2
                    exit 1
'''
            }
        }
    }
}
