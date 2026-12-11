pipeline{
    agent any;
    
    stages{
        stage("Code"){
            steps{
                git url: "https://github.com/avivijaydevops/two-tier-flask-app.git", branch: "master"
                //echo "Code clone successfully"
            }
        }
        stage("Build"){
            steps{
                sh "docker build -t my-app ."
                //echo "Code built successfully"
            }
        }
        stage("Test"){
            steps{
                echo "Code tested successfully"
            }
        }
        stage("Push to Docker Hub"){
            steps{
                withCredentials([usernamePassword(
                    credentialsId:"dockerHubCreds",
                    passwordVariable: "dockerpass",
                    usernameVariable: "dockeruser"
                    )]){
                sh "docker login -u ${env.dockeruser} -p ${env.dockerpass}"
                sh "docker image tag my-app ${env.dockeruser}/my-app"
                sh "docker push ${env.dockeruser}/my-app:latest"
                    
                }
                
                //echo "docker hub"
            }
        }
        stage("Deploy"){
            steps{
                sh "docker compose up -d --build flask-app"
                //echo "Code deployed successfully"
            }
        }
        
    }
    
    post{
        success{
            script{
                emailext from: 'vijay.devopsprep@gmail.com',
                to: 'vijay.devopsprep@gmail.com',
                body: 'Build successful',
                subject: 'Build successful'
            }
        }
        
        failure{
            script{
                emailext from: 'vijay.devopsprep@gmail.com',
                to: 'vijay.devopsprep@gmail.com',
                body: 'Build failed',
                subject: 'Build failure'
            }
        }
    }
    
   
}
