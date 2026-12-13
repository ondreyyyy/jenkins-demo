pipeline {
    agent any
    environment {
        APP_NAME = 'demo-app'
    }
    stages {
        stage('Build') {
            steps {
                echo "Сборка приложения ${env.APP_NAME}..."
                sh 'ls -la'
            }
        }
        stage('Test') {
            steps {
                echo 'Тестирование приложения...'
                sh 'sh test.sh'
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo 'Развёртывание на staging...'
                sh 'sh deploy.sh staging'
            }
        }
        stage('Deploy to Production') {
            steps {
                echo 'Развёртывание на production...'
                sh 'sh deploy.sh production'
            }
        }
    }
    post {
        always {
            echo 'Конвейер завершён'
            deleteDir()
        }
        success {
            echo 'Сборка выполнена успешно'
        }
        failure {
            echo 'Сборка провалилась, проверьте лог'
        }
    }
}
