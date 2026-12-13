pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
        timeout(time: 20, unit: 'MINUTES')
    }

    triggers { pollSCM('H/2 * * * *') }

    parameters {
        booleanParam(name: 'PUBLISH_TO_HUB', defaultValue: false, description: 'Require Docker Hub publication even if the Jenkins credential has not been configured')
    }

    environment {
        HUB_REPOSITORY = 'ivanoivan/flask-todolist'
        COMPOSE_FILE = 'compose.ci.yaml'
        COURSE_FLASK_SECRET_KEY = credentials('course21-flask-secret')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.REVISION = bat(script: '@git rev-parse HEAD', returnStdout: true).trim()
                    def hubConfigured = false
                    try {
                        withCredentials([usernamePassword(credentialsId: 'course21-dockerhub', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_TOKEN')]) {
                            hubConfigured = true
                        }
                    } catch (org.jenkinsci.plugins.credentialsbinding.impl.CredentialNotFoundException ignored) {
                        if (params.PUBLISH_TO_HUB) {
                            error('The Jenkins credential course21-dockerhub is required for Docker Hub publication.')
                        }
                        echo 'Docker Hub credential pending. Deploying a local image on this run.'
                    }
                    env.PUBLISH_TO_HUB_ENABLED = hubConfigured.toString()
                    env.COURSE_IMAGE = (hubConfigured ? env.HUB_REPOSITORY : 'course21-todolist') + ':' + env.REVISION.take(12)
                }
                echo "Git revision: ${env.REVISION}"
            }
        }

        stage('Tests') {
            steps { bat 'docker compose -f %COMPOSE_FILE% --profile test run --build --rm tests' }
        }

        stage('SonarQube Quality Gate') {
            steps {
                withCredentials([string(credentialsId: 'course21-sonar-token', variable: 'SONAR_TOKEN')]) {
                    bat '''@echo off
docker run --rm --network course21-quality --mount "type=bind,source=%WORKSPACE%,target=/usr/src,readonly" -e SONAR_HOST_URL=http://sonarqube:9000 -e SONAR_TOKEN sonarsource/sonar-scanner-cli:latest -Dsonar.working.directory=/tmp/course21-scanner -Dsonar.qualitygate.wait=true -Dsonar.qualitygate.timeout=180 -Dsonar.projectVersion=%REVISION%
'''
                }
            }
        }

        stage('Build Image') {
            steps { bat 'docker build --target base --label org.opencontainers.image.revision=%REVISION% --tag %COURSE_IMAGE% .' }
        }

        stage('Publish to Docker Hub') {
            when { expression { env.PUBLISH_TO_HUB_ENABLED == 'true' } }
            steps {
                withCredentials([usernamePassword(credentialsId: 'course21-dockerhub', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_TOKEN')]) {
                    powershell '''
$registryConfig = Join-Path $env:WORKSPACE_TMP 'course21-docker-config'
New-Item -ItemType Directory -Force -Path $registryConfig | Out-Null
$env:DOCKER_CONFIG = $registryConfig
try {
    $env:HUB_TOKEN | docker login --username $env:HUB_USER --password-stdin
    if ($LASTEXITCODE -ne 0) { throw 'Docker Hub login failed' }
    docker push $env:COURSE_IMAGE
    if ($LASTEXITCODE -ne 0) { throw 'Docker Hub push failed' }
    docker pull $env:COURSE_IMAGE
    if ($LASTEXITCODE -ne 0) { throw 'Docker Hub pull failed' }
} finally {
    docker logout | Out-Null
}
'''
                }
            }
        }

        stage('Deploy via NGINX') {
            steps { bat 'docker compose -f %COMPOSE_FILE% up -d --pull never todolist nginx' }
        }

        stage('Verify') {
            steps {
                powershell '''
$container = (docker compose -f $env:COMPOSE_FILE ps -q todolist).Trim()
if (-not $container) { throw 'Application container is missing' }
$labels = docker inspect --format '{{json .Config.Labels}}' $container | ConvertFrom-Json
$revision = $labels.'org.opencontainers.image.revision'
if ($revision -ne $env:REVISION) { throw "Unexpected revision: $revision" }
for ($attempt = 0; $attempt -lt 15; $attempt++) {
    try {
        $response = Invoke-WebRequest 'http://127.0.0.1:8081/' -UseBasicParsing -TimeoutSec 4
        if ($response.StatusCode -eq 200 -and $response.Content.Contains('<title>Flodolist</title>')) {
            Write-Output "NGINX HTTP 200, deployed Git revision $revision"
            exit 0
        }
    } catch {
        if ($attempt -eq 14) { throw }
    }
    Start-Sleep -Seconds 2
}
throw 'Application did not pass the HTTP check'
'''
            }
        }
    }
}
