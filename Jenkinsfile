pipeline {
    agent any

    tools {
        nodejs 'nodejs'
    }

    stages {
        stage('Instalação das dependencias') {
            steps{
                echo 'Instalando os pacotes node...'
                bat 'npm install'

            }
        }

        stage('Execução dos testes') {
           parallel {
                stage ('Testes no Chrome') {
                    steps{
                        bat 'npm run test-chrome'
                    }
                }
                stage ('Testes no Electron') {
                    steps{
                        bat 'npm run test-electron'
                    }
                }
           }
        }
    }

    post {
        success {
            echo 'Build e testes executados com sucesso'

        }
        failure {
            echo 'Falha na execução do pipeline'
        }
    }


    }








