pipeline {
    agent any

    tools {
        maven 'Maven-3.9'
        jdk 'Java-21'
    }

    environment {
        MAVEN_OPTS = '-Dmaven.test.failure.ignore=true'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Récupération du code source...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Compilation du projet...'
                sh 'mvn clean compile'
            }
        }

        //stage('Test') {
          //  steps {
            //    echo 'Exécution des tests...'
              //  sh 'mvn test'
            //}
            //post {
                //always {
                   // junit '**/target/surefire-reports/*.xml'
                    //publishTestResults testResultsFiles: '**/target/surefire-reports/*.xml'
                //}
            //}
        //}

        stage('Package') {
            steps {
                echo 'Création du package JAR...'
                sh 'mvn package -DskipTests'
            }
            post {
                success {
                    archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
                }
            }
        }

        stage('Deploy to Staging') {
            when {
                branch 'main'
            }
            steps {
                echo 'Déploiement vers l\'environnement de staging...'
                sh 'echo "Déploiement simulé vers staging"'
            }
        }
    }

    post {
        always {
            echo 'Pipeline terminé.'
            cleanWs()
        }
        success {
            echo '✅ Pipeline réussi !'
        }
        failure {
            echo '❌ Pipeline échoué !'
        }
        unstable {
            echo '⚠️ Pipeline instable (tests échoués mais build OK)'
        }
    }
}