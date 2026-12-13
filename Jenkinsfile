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
                        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_TOKEN')]) {
                            hubConfigured = true
                        }
                    } catch (org.jenkinsci.plugins.credentialsbinding.impl.CredentialNotFoundException ignored) {
                        if (params.PUBLISH_TO_HUB) {
                            error('The Jenkins credential dockerhub is required for Docker Hub publication.')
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
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_TOKEN')]) {
                    powershell '''
$hubUser = ([string]$env:HUB_USER).Trim()
$hubToken = ([string]$env:HUB_TOKEN).Trim().Trim([char]0xFEFF).Trim()
$repoOwner = $env:HUB_REPOSITORY.Split('/')[0]
if ($hubUser -cne $repoOwner) { throw 'The Docker Hub credential username does not match the image repository owner.' }
if ([string]::IsNullOrWhiteSpace($hubToken)) { throw 'The Jenkins credential dockerhub contains an empty token.' }
if ($hubToken -cne $env:HUB_TOKEN) {
    Write-Output 'Removed surrounding whitespace from the Docker Hub token supplied by Jenkins.'
}

$registryConfig = Join-Path $env:WORKSPACE_TMP ('course21-docker-config-' + [Guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Force -Path $registryConfig | Out-Null
$env:DOCKER_CONFIG = $registryConfig
$login = New-Object System.Diagnostics.Process
$loginSucceeded = $false
try {
    $dockerExecutable = Get-Command docker.exe -CommandType Application -ErrorAction Stop | Select-Object -First 1
    $login.StartInfo.FileName = $dockerExecutable.Path
    $login.StartInfo.Arguments = "login --username $hubUser --password-stdin"
    $login.StartInfo.UseShellExecute = $false
    $login.StartInfo.CreateNoWindow = $true
    $login.StartInfo.RedirectStandardInput = $true
    [void]$login.Start()
    try {
        $tokenBytes = [System.Text.Encoding]::UTF8.GetBytes($hubToken)
        $login.StandardInput.BaseStream.Write($tokenBytes, 0, $tokenBytes.Length)
    } finally {
        $login.StandardInput.Close()
    }
    $login.WaitForExit()
    if ($login.ExitCode -ne 0) { throw 'Docker Hub rejected the token stored in Jenkins credential dockerhub.' }
    $loginSucceeded = $true
    docker push $env:COURSE_IMAGE
    if ($LASTEXITCODE -ne 0) { throw 'Docker Hub push failed' }
    docker pull $env:COURSE_IMAGE
    if ($LASTEXITCODE -ne 0) { throw 'Docker Hub pull failed' }
} finally {
    if ($loginSucceeded) { docker logout | Out-Null }
    $login.Dispose()
    $configFile = Join-Path $registryConfig 'config.json'
    if (Test-Path -LiteralPath $configFile) { Remove-Item -LiteralPath $configFile }
    Remove-Item -LiteralPath $registryConfig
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
