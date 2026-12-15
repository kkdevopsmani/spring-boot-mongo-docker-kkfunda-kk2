pipeline{
    agent any
    stages{
        stage("checkout code"){
            steps{
                git branch: 'main', url: 'https://github.com/kkdevopsmani/spring-boot-mongo-docker-kkfunda-kk2.git'
            }
        }
        stage("AWS auth and Kube config update"){
            steps {
                withCredentials([aws(accessKeyVariable: 'AWS_ACCESS_KEY_ID', credentialsId: 'AWS_cred', secretKeyVariable: 'AWS_SECRET_ACCESS_KEY')]) {
    // some block
                sh '''
                    aws eks update-kubeconfig --region ap-south-1 --name my-cluster
                '''
                }
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding',
                                  credentialsId: 'AWS_cred']]) {
                    sh '''
                        kubectl apply -f springBootMongo.yml --validate=false
                        kubectl get all -n prod
                        kubectl get svc -n prod
                        kubectl get pvc -n prod
                        kubectl get pv
                    '''
                }
            }
        }
        stage('Verify Kubernetes Deployment') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'AWS_cred'
                ]]) {
                sh '''
                set -e

                echo "Waiting for MongoDB PVC..."

                kubectl wait \
                  --for=jsonpath='{.status.phase}'=Bound \
                  pvc/mongo-pvc \
                  -n prod \
                  --timeout=50s

                echo "MongoDB PVC is Bound!"

                echo "Waiting for Spring Boot Deployment..."

                kubectl rollout status deployment/springdep \
                  -n prod \
                  --timeout=50s

                echo "Spring Boot Deployment is ready!"

                echo "Waiting for all Pods..."

                kubectl wait \
                  --for=condition=Ready \
                  pods \
                  --all \
                  -n prod \
                  --timeout=50s

                echo "All Pods are Ready!"

                echo "========== FINAL KUBERNETES STATUS =========="

                kubectl get pods -n prod -o wide
                kubectl get svc -n prod
                kubectl get pvc -n prod
                kubectl get pv
                kubectl get deployments -n prod

                echo "========== DEPLOYMENT COMPLETED =========="
            '''
        }
    }
}
    }
}
