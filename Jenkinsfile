pipeline {
    agent any
    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('2. Maven Build & Package') {
            steps {
                sh 'mvn clean package -DskipTests -B'
            }
        }
        stage('3. SonarQube Analysis') {
            steps {
                sh 'mvn sonar:sonar -B -Dsonar.host.url=http://localhost:9000 -Dsonar.token=sqa_b4ff68e9c82b01b07415a0bbce783b70af33a0e7 -Dsonar.scm.disabled=true'
            }
        }
        stage('4. Build Direct to Minikube Engine') {
            steps {
                sh '''
                    export PATH=$PATH:/usr/local/bin
                    export MINIKUBE_HOME=/home/ubuntu
                    export KUBECONFIG=/var/lib/jenkins/.kube/config
                    
                    minikube image build -t java-app:latest .
                '''
            }
        }
        stage('5. Deploy to Kubernetes Cluster') {
            steps {
                sh '''
                    export PATH=$PATH:/usr/local/bin
                    export MINIKUBE_HOME=/home/ubuntu
                    export KUBECONFIG=/var/lib/jenkins/.kube/config
                    
                    kubectl apply -f k8s-deployment.yaml
                    kubectl rollout restart deployment/java-app-deployment
                    kubectl rollout status deployment/java-app-deployment --timeout=30s
                '''
            }
        }
    }
}
