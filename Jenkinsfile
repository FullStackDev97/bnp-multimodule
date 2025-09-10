def integrationURL
def dataCenters

pipeline {
   agent none 

    stages {
        stage('Compile et tests') {
            agent {
                docker{
                    image 'maven:3-openjdk-17'
                    args '-v $HOME/.m2:/root/m2'
                } 
            }
            steps {
                echo 'Unit test et packaging'
                sh 'mvn -Dmaven.test.failure.ignore=true clean package'
                dir('application/target') {
                    stash includes: '*.jar', name: 'app'
                }
            }
            post {
                always {
                    // One or more steps need to be included within each condition's block.
                    junit '**/target/surefire-reports/*.xml'
                }
                success {
                    // One or more steps need to be included within each condition's block.
                    archiveArtifacts artifacts: '**/target/*.jar', followSymlinks: false
                }
                unsuccessful {
                    // One or more steps need to be included within each condition's block.
                    mail bcc: '', body: 'Please connect to jenkins to see what has happenned !', cc: '', from: '', replyTo: '', subject: 'Build has a problem', to: 'david.thibau@gmail.com'
                }
            }

             
        }
        stage('Deploy Docker hub'){
            agent any
            steps{
                unstash 'app'
                script{
                    def dockerImage = docker.build("fullstackdev97/multi-module",".")
                    docker.withRegistry('https://registry.hub.docker.com','DOCKER_CRED'){
                        dockerImage.push("${BRANCH_NAME}")
                    } 
                    echo 'Hello docker'
                } 
            } 
        } 
        stage('Analyse qualité et vulnérabilités') {
            
            parallel {
                stage('Vulnérabilités') {
                    agent any
                    tools {
                        maven 'MAVEN3'
                        jdk 'jdk 21'
            }
                    steps {
                        echo 'Tests de Vulnérabilités OWASP'
                        sh 'mvn -Dnvd.api.key=311a727c-b9e3-4932-be4f-e3f2651de65c -DskipTests -Dformats=XML verify'
                        dependencyCheckPublisher pattern: '**/target/dependency-check-report.xml'
                    }
                    
                }
                 stage('Analyse Sonar') {
                    agent any
                    tools {
                        maven 'MAVEN3'
                        jdk 'jdk 21'
            }
                    environment {
                        SONAR_TOKEN = credentials('SONAR_CRED')
                    }
                     steps {
                        echo 'Analyse sonar'
                        sh "mvn -Dsonar.token=${SONAR_CRED} clean integration-test sonar:sonar"
                        script {
                            checkSonarQualityGate()
                        }
                     }
                    
                }
            }
            
        }
        stage('Read config') {
            agent any
            steps {
                echo 'Lecture du fichier de config'
                script {
                    def config = readJSON file: 'deployment.json'
                    integrationURL = config.integrationURL
                    dataCenters = config.dataCenters
                }
            }
        }  
        stage('Avant déploiement') {
            agent none
            
            steps {
                script {
                    input "Voulez vous déployer vers les ${dataCenters} ?"
                }
                echo "Déploiement accepté"
            }
        }
        stage('Déploiement réel') {
            agent any
            steps {
                echo "Déploiement vers tous les datacenters"
                unstash 'app'
                script {
                    for (def dataCenter in  dataCenters) {
                        sh "cp *.jar ${integrationURL}/${dataCenter}.jar"
                    }
                }
            }
        }

     }
    
}

def checkSonarQualityGate(){
    // Get properties from report file to call SonarQube 
    def sonarReportProps = readProperties  file: 'target/sonar/report-task.txt'
    def sonarServerUrl = sonarReportProps['serverUrl']
    def ceTaskUrl = sonarReportProps['ceTaskUrl']
    def ceTask

    // Get task informations to get the status
    timeout(time: 4, unit: 'MINUTES') {
        waitUntil(initialRecurrencePeriod: 1000)  {
            withCredentials ([string(credentialsId: 'SONAR_CRED', variable : 'token')]) {
                def response = sh(script: "curl -u ${token}: ${ceTaskUrl}", returnStdout: true).trim()
                ceTask = readJSON text: response
            }

            echo ceTask.toString()
              return "SUCCESS".equals(ceTask['task']['status'])
        }
    }

    // Get project analysis informations to check the status
    def ceTaskAnalysisId = ceTask['task']['analysisId']
    def qualitygate

    withCredentials ([string(credentialsId: 'SONAR_CRED', variable : 'token')]) {
        def response = sh(script: "curl -u ${token}: ${sonarServerUrl}/api/qualitygates/project_status?analysisId=${ceTaskAnalysisId}", returnStdout: true).trim()
        qualitygate =  readJSON text: response
    }

    echo qualitygate.toString()
    if ("ERROR".equals(qualitygate['projectStatus']['status'])) {
        error "Quality Gate failure"
    }
}
