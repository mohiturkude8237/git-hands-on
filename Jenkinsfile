pipeline{
    agent any

    stages{
        stage('checkout'){
            steps{
                git branch:'master',
                url:'https://github.com/mohiturkude8237/git-hands-on.git'
            }
        }
        stage('Update index.html'){
            steps{
                sh 'cp index.html /var/www/html/'
                echo 'index file updated'
                sh 'cp style.css /var/www/html'
            }
        }

    }
}