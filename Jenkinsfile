pipeline {
   agent any 
   
   tools {
       maven "MAVEN3"
       jdk 'jdk 21'
   }
    stages {
        stage('Compile et tests') {
            steps {
                sh 'mvn -Dmaven.test.failure.ignore=true clean package'
                dir('application/target') {
                    stash includes: '*.jar', name: 'app'
                }
            }
            post {
                always {
                    junit '**/target/surefire-reports/TEST-*.xml'
                }
                success {
                    archiveArtifacts artifacts: '**/target/*.jar'
                }
                failure {
                    mail bcc: '', body: 'Step failed ! please check logs', cc: '', from: '', replyTo: '', subject: '', to: 'emiliosensuavictor@gmail.com'
                }
            }
             
        }
        stage('Analyse qualité et vulnérabilités') {
            
            parallel {
                stage('Vulnérabilités') {
                    steps {
                    
                        echo 'Tests de Vulnérabilités OWASP'
                        sh 'mvn -Dnvd.api.key=311a727c-b9e3-4932-be4f-e3f2651de65c -DskipTests -Dformats=XML verify' 
                        dependencyCheckPublisher pattern: '**/target/dependency-check-report.xml'
                    }
                }
                stage('Analyse Sonar') {
                     environment {
                         SONAR_CRED = credentials('SONAR_CRED')
                     }
                     steps {
                        sh 'mvn -Dsonar.token=${SONAR_CRED} clean integration-test sonar:sonar'
                     }
                }
            }
            
        }
            
        stage('Déploiement intération') {
            input {
                message 'In which data center shoul we deploy ?'
                ok 'deploy'
                parameters {
                    choice choices: ['Paris', 'Lyon', 'Lille'], name: 'DATA_CENTER'
                }
            }
            steps {
                echo "Déploiement intégration ${DATA_CENTER}"
                unstash 'app'
                sh "cp *.jar /home/plb/MyWork/jenkins/serveurs/${DATA_CENTER}.jar"
            }
        }

     }
    
}
