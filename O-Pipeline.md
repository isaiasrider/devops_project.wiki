# Pipeline Steps

### Passo 1
O checkout aqui é feito diretamente pelo job, porém temos como opção utilizar: github webhooks, spinnaker ou bamboo.

```
stage('Checkout Branch') {
              steps {
                 sh "echo 'checkout feito pelo proprio job'"
                        }
                    }
```
### Passo 2
Nesse passo realizamos o build da aplicação utilizando o [Dockerfile](https://github.com/isaiasrider/devops_project/tree/master/build) contido na pasta **build** do projeto. Como o deploy é feito de forma contíua, é interessante mantermos informações de commits relacionados ao mesmo, com isso utilizamos a variavel **GIT_COMMIT** provinda do ambiente do jenkins para a identificação dos builds.

```
stage('Build') {
             steps {
                sh 'docker build -t web_app:${GIT_COMMIT} ./build'
                sh 'docker images'
                    }
                }
```

### Passo 3