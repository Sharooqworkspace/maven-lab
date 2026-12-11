pipeline {
    agent any

    options {
        // Hard cap on the entire pipeline & prevents parallel runs from exhausting EC2 RAM
        timeout(time: 10, unit: 'MINUTES')
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        // Cap Maven RAM, speed up JVM startup on low-CPU EC2, and force IPv4 to avoid DNS/network hangs
        MAVEN_OPTS = '-Xms128m -Xmx512m -XX:+TieredCompilation -XX:TieredStopAtLevel=1 -Djava.net.preferIPv4Stack=true'
        MINIKUBE_HOME = '/home/ubuntu'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
        MINIKUBE_WANTUPDATENOTIFICATION = 'false'
        MINIKUBE_WANTREPORTERRORPROMPT = 'false'
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    checkout scm
                }
            }
        }

        stage('2. Maven Build & Package') {
            steps {
                timeout(time: 4, unit: 'MINUTES') {
                    // -B: Batch mode
                    // connectTimeout/requestTimeout: Fails fast instead of hanging if Maven Central stalls
                    sh 'mvn clean package -DskipTests -B -Daether.connector.connectTimeout=10000 -Daether.connector.requestTimeout=30000'
                }
            }
        }

        stage('3. SonarQube Analysis') {
            steps {
                timeout(time: 3, unit: 'MINUTES') {
                    // Fixed localhost -> 127.0.0.1 (prevents IPv6 DNS timeouts)
                    // Added -Dsonar.scm.disabled=true to bypass slow git blame scanning
                    sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -B -Dsonar.host.url=http://127.0.0.1:9000 -Dsonar.token=sqa_2f0ef02f3d19dda1dba02b3c64abe4b392cee1f4 -Dsonar.scm.disabled=true'
                }
            }
        }

        stage('4. Build Direct to Minikube Engine') {
            steps {
                timeout(time: 3, unit: 'MINUTES') {
                    sh '''
                        export PATH=$PATH:/usr/local/bin
                        minikube image build -t java-app:latest .
                    '''
                }
            }
        }

        stage('5. Deploy to Kubernetes Cluster') {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    sh '''
                        export PATH=$PATH:/usr/local/bin
                        kubectl apply -f k8s-deployment.yaml
                        kubectl rollout restart deployment/java-app-deployment
                        kubectl rollout status deployment/java-app-deployment --timeout=60s
                    '''
                }
            }
        }
    }
}
