def checkSonarQualityGate(){
    // Get properties from report file to call SonarQube 
    def sonarReportProps = readProperties  file: 'target/sonar/report-task.txt'
    def sonarServerUrl = sonarReportProps['serverUrl']
    def ceTaskUrl = sonarReportProps['ceTaskUrl']
    def ceTask

    // Get task informations to get the status
    timeout(time: 4, unit: 'MINUTES') {
        waitUntil {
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
                        script{
                            checkSonarQualityGate()
                        } 
                     }
                }
            }
            
        }
            
        stage('Déploiement intération') {
            input {
                message 'should we deploy ?'
                ok 'Yes deploy'
            }
            steps {
                
                unstash 'app'
                script{
                    def config  = readJSON file: 'deployment.json'
                    def dataCenters = config.dataCenters
                    for (def dataCenter in dataCenters){
                        sh "cp *.jar ${config.integrationURL}/${dataCenter}.jar"
                        echo "Deployed in ${dataCenter} "
                    }
                }
                
            }
        }

     }
    
}
