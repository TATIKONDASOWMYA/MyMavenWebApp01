pipeline{
	agent any
	
	tools{
	maven 'Maven'
	}
	
	stages{
		stage('Checkout'){
		steps{
			git branch:'master',url:'https://github.com/TATIKONDASOWMYA/MyMavenWebApp01.git'
		}
		}
		stage('Build'){
		steps{
			sh 'mvn clean package'
		}
		}
		stage('archive'){
		steps{
			archiveArtifacts artifacts: 'target/*.war', fingerprint=true
		}
		}
		stage('Run'){
		steps{
			sh 'mvn clean package'
		}
		}
	}
	
	post {
	success {echo 'Build Success' }
	failure {echo 'Build failure' }
	}
}
