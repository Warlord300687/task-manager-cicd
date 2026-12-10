pipeline {
    agent {
        label 'windows-java21-agent'
    }
    parameters {
        booleanParam(
            name: 'RUN_VERIFY',
            defaultValue: true,
            description: 'Включить этап сборки и запуска тестов (Build and Verify)'
        )
        booleanParam(
            name: 'RUN_REPORTS',
            defaultValue: true,
            description: 'Включить этап генерации HTML-отчётов Surefire и JaCoCo'
        )
    }
    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(
            logRotator(numToKeepStr: '20')
        )
    }
    stages {
        stage('Checkout') {
            steps {
                echo 'Получение исходного кода из Git'
                checkout scm
            }
        }
        stage('Toolchain') {
            steps {
                echo 'Проверка окружения: Java, Maven, Git'
                bat 'java -version'
                bat 'mvn -version'
                bat 'git --version'
            }
        }
        stage('Build and Verify') {
            when {
                expression { return params.RUN_VERIFY }
            }
            steps {
                echo 'Запуск полной проверки проекта (модульные и интеграционные тесты)'
                bat 'mvn -B -ntp clean verify'
            }
        }
        stage('Generate Reports') {
            when {
                expression { return params.RUN_REPORTS }
            }
            steps {
                echo 'Формирование HTML-отчёта Surefire'
                bat 'mvn -B -ntp surefire-report:report-only'
                echo 'Формирование HTML-отчёта JaCoCo'
                bat 'mvn -B -ntp jacoco:report'
            }
        }
    }
    post {
        always {
            junit(
                allowEmptyResults: true,
                testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'
            )
            archiveArtifacts(
                artifacts: 'target/surefire-reports/**,target/failsafe-reports/**,target/site/**',
                allowEmptyArchive: true
            )
        }
        success {
            archiveArtifacts(
                artifacts: 'target/task-manager-cicd-1.0.0.jar',
                allowEmptyArchive: true,
                fingerprint: true
            )
        }
        failure {
            echo 'Pipeline завершился с ошибкой. Изучите Console Output.'
        }
    }
}