# Pipeline Steps
[Jenkinsfile](https://github.com/isaiasrider/devops_project/blob/master/Jenkinsfile)
### Passo 1 - Checkout
O checkout aqui é feito diretamente pelo job, porém temos como opção utilizar: github webhooks, spinnaker ou bamboo.

```
stage('Checkout Branch') {
              steps {
                 sh "echo 'checkout feito pelo proprio job'"
                        }
                    }
```
### Passo 2 - Build
Nesse passo realizamos o build da aplicação utilizando o [Dockerfile](https://github.com/isaiasrider/devops_project/tree/master/build) contido na pasta **build** do projeto. Como o deploy é feito de forma contíua, é interessante mantermos informações de commits relacionados ao mesmo, com isso utilizamos a variavel **GIT_COMMIT** provinda do ambiente do jenkins para a identificação dos builds.

```
stage('Build') {
             steps {
                sh 'docker build -t web_app:${GIT_COMMIT} ./build'
                sh 'docker images'
                    }
                }
```

### Passo 3 - Test
Realização dos testes utilizando da imagem anteriormente criada. Em caso de falha no teste o pipeline é encerrado.
```
stage('Test') {
             steps {

                sh "docker run web_app:${GIT_COMMIT} npm test"

                    }
                }
```

### Passo 4 - Delivery
Entregamos o software **TAGeado** para o ECR. Vamos colher esses insumos no próximo passo.
```
stage('Delivery') {
             steps {
               sh "aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin 622021885326.dkr.ecr.us-east-2.amazonaws.com"
               sh "docker tag web_app:${GIT_COMMIT} 622021885326.dkr.ecr.us-east-2.amazonaws.com/devops:${GIT_COMMIT}"
               sh "docker push 622021885326.dkr.ecr.us-east-2.amazonaws.com/devops:${GIT_COMMIT}"

                             }
                        }
```

### Passo 5 - Deployment
Na pasta raiz do projeto existem dois arquivos responsaveis por esse deploy, são eles:
[application_deployment.tf](https://github.com/isaiasrider/devops_project/blob/master/application_deployment.tf)
[deployment_variables.tf](https://github.com/isaiasrider/devops_project/blob/master/deployment_variables.tf). 

```
stage('Deployment') {
             steps {
              sh "terraform init && terraform get"
              sh "terraform plan -var=container_version=${GIT_COMMIT} -var build=\$(echo $GIT_COMMIT|cut -c 1-5) && terraform apply -var container_version=${GIT_COMMIT} -var build=\$(echo $GIT_COMMIT|cut -c 1-5) --auto-approve"

                             }
                        }
```
O deploy foi feito utilizando um módulo bem flexível que eu escrevi á alguns dias atrás. <br>
[module](https://github.com/isaiasrider/terraform-modules/tree/devops_project/modules/services/webserver_cluster) <br>

Diante a essas informações preencha o arquivo **application_deployment.tf** de acordo com suas informações de deployment(ex: tamanho o asg, instance_profile, user_data script e etc).
