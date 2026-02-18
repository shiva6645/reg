pipeline {
    agent any

    stages {
        stage('registration') {
            steps {
                echo 'publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, icon: '', keepAll: false, reportDir: '', reportFiles: 'registration.html', reportName: 'registrationform.html', reportTitles: '', useWrapperFileDirectly: true])'
            }
        }
    }
}
