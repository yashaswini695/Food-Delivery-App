
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        STAGING_DIR = 'C:\\Jenkins\\staging\\Food-Delivery-App'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validation') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    foreach ($file in @("index.html", "style.css", "script.js")) {
                        if (!(Test-Path $file)) {
                            throw "Missing file: $file"
                        }
                    }

                    $content = Get-Content "index.html" -Raw

                    if ($content -notmatch "Food Delivery Application") {
                        throw "Validation failed"
                    }

                    Write-Host "Application validation successful"
                '''
            }
        }

        stage('Build and Package') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    Compress-Archive -Path "index.html","style.css","script.js" -DestinationPath "food-delivery.zip" -Force

                    Write-Host "Application package created"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip',
                                 fingerprint: true
            }
        }

        stage('Deploy to Staging') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    New-Item -ItemType Directory -Path $env:STAGING_DIR -Force | Out-Null

                    Expand-Archive -Path "food-delivery.zip" -DestinationPath $env:STAGING_DIR -Force

                    Write-Host "Deployment to staging successful"
                '''
            }
        }

        stage('Smoke Testing') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    $app = Join-Path $env:STAGING_DIR "index.html"

                    if (!(Test-Path $app)) {
                        throw "Deployment failed"
                    }

                    $content = Get-Content $app -Raw

                    if ($content -notmatch "Food Delivery Application" -or
                        $content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Smoke test failed"
                    }

                    Write-Host "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
