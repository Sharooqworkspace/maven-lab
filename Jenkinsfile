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
                // -B enables Batch mode (prevents slow download progress logging)
                sh 'mvn clean package -DskipTests -B'
            }
        }
        stage('3. SonarQube Analysis') {
            steps {
                // Changed localhost to 127.0.0.1 (prevents IPv6 DNS timeouts)
                // Added -Dsonar.scm.disabled=true to bypass slow git blame scanning
                sh 'mvn sonar:sonar -B -Dsonar.host.url=http://localhost:9000 -Dsonar.token=sqa_b6142ed6d34d27d766f9fb79ace9dfef487213d0 -Dsonar.scm.disabled=true'
            }
        }
        stage('4. Build Direct to Minikube Engine') {
            steps {
                sh '''
                    export PATH=$PATH:/usr/local/bin
                    export MINIKUBE_HOME=/home/ubuntu
                    export KUBECONFIG=/var/lib/jenkins/.kube/config
                    
                    # Direct in-engine build (Instant: replaces slow minikube image load)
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
                    
                    # Apply Manifests & perform quick rolling update
                    kubectl apply -f k8s-deployment.yaml
                    kubectl rollout restart deployment/java-app-deployment
                    kubectl rollout status deployment/java-app-deployment --timeout=30s
                '''
            }
        }
    }
}
