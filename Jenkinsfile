pipeline{
    agent any

    stages{
        stage('checkout'){
            steps{
                git branch:'main',
                url:'https://github.com/mohiturkude8237/git-hands-on.git'
            }
        }
        stage('Update index.html'){
            steps{
                sh 'cp index.html /var/www/html/'
                echo 'index file updated'
            }
        }

    }
}