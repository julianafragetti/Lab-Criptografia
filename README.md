# 🛡️ Relatório de Investigação: Criptografia e Recuperação de Dados
**Certificação:** Google Cybersecurity Professional Certificate  
**Ambiente:** Linux Bash (Zorin OS / Debian-based)

## 📋 Descrição do Cenário
Neste laboratório, realizei a simulação de resposta a um incidente de sequestro de dados (Ransomware). O objetivo central foi realizar a análise forense de diretórios, quebrar cifras de substituição clássicas e aplicar descriptografia simétrica moderna (AES-256) para restaurar arquivos críticos do sistema.

## 🛠️ Metodologia e Execução

### 1. Reconhecimento e Identificação de Vetores
A investigação começou com a análise do arquivo `README.txt`. Utilizando o comando `ls -a`, identifiquei o arquivo oculto `.leftShift3` dentro do subdiretório `caesar`. 

![Reconhecimento de Arquivos Ocultos](images/labcripto1.png)

### 2. Quebra da Cifra de César
O arquivo oculto revelou uma mensagem cifrada. Utilizei o comando `tr` (translate) para reverter o deslocamento de 3 posições à esquerda (Cifra de César).
* **Comando:** `cat .leftShift3 | tr "d-za-cD-ZA-C" "a-zA-Z"`
* **Resultado:** Descoberta da senha mestra `ettubrute`.

![Quebra da Cifra e Revelação da Senha](images/labcripto4.png)

### 3. Descriptografia Profissional com OpenSSL
Com a senha recuperada, utilizei a ferramenta **OpenSSL** para descriptografar o arquivo de dados principal utilizando o algoritmo **AES-256-CBC**.
* **Comando:** `openssl aes-256-cbc -pbkdf2 -a -d -in Q1.encrypted -out Q1.recovered -k ettubrute`

![Recuperação de Dados Final](images/labcripto6.png)

## 🎯 Conclusão e Aprendizados
O sucesso na recuperação dos dados demonstrou que a segurança baseada apenas em "obscuridade" (esconder arquivos) é ineficaz. Este laboratório reforçou habilidades práticas em manipulação de arquivos via linha de comando Linux, análise de criptografia e uso de padrões simétricos modernos.
---
## 🛡️ Bônus: Verificação de Integridade (Hashing)

Nesta etapa, utilizei algoritmos de **Hashing** para garantir que os arquivos não foram alterados.

- **Ferramenta:** `sha256sum`
- **O que foi feito:** Gerado o hash SHA-256 de dois arquivos. Mesmo que o conteúdo pareça idêntico visualmente, o comando `cmp` provou que as assinaturas digitais eram diferentes, confirmando que a integridade de um deles foi comprometida.

![Lab Hashing](./images/lab_hashing.png)
