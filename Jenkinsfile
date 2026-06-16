pipeline{

agent any
tools{
maven 'Maven'
}
stages{
stage('Check out'){
steps{
git branch: 'master' , url: 'https://github.com/TATIKONDASOWMYA/MyMavenWebApp01.git'
}
}
stage('Build'){
steps{
sh 'mvn clean package'
}
}
stage('Archive'){
steps{
archiveArtifacts artifacts: 'target/*.war', fingerprint:true
}
}
stage('Deploy'){
steps{
sh 'mvn clean package'
}
}
}
post {
success{
echo 'Build and Deployment success'
}
failure{
echo 'Build failed'
}
}
}
