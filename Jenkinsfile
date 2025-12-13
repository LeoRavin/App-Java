pipeline{
    agent{
        label 'Server'
    }
    stages{
        stage("checkout"){
            steps{
		//give your repository url
                git branch: 'main', url: 'https://github.com/siddudev/Java-App.git'
            }
        }
        stage("docker clean first"){
            steps{
                sh 'echo y | docker system prune -a'
            }
        }
        stage("build"){
            steps{
                sh 'docker-compose up -d'
            }
        }
        stage("docker clean last"){
            steps{
                sh 'echo y | docker system prune -a'
            }
        }
        stage("access application"){
            steps{
		//update ip address
                echo "frontend ---> http://98.92.93.247:3000"
                echo "backend ---> http://98.92.93.247:9090/api/employees"
            }
        }
    }
    
}
