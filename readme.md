# Aula GIT
 
## Após instalção
Sempre configurar as credênciais do git.
 
```bash
git config --global user.name "Davi Santana"
git config --global user.gmail davi.santana@alunos.sc.senac.br
```
 
## Inicializar uma pasta com git
```bash
git init
```
 
## Adicionar arquivos para gerar uma versão do git
 
```bash
git add nome_do_arquivo
```
 
## Para gerar uma versão
 
```bash
git commit -m "Uma mensagem do que foi feito"
```
 
## Verificar arquivos que foram alterados
 
```bash
git status
```
 
## Verificar o log das modificações
 
```bash
git log
```
 
# Comandos basicos do linux
 
## Entrar em uma pasta
```bash
cd projetos
```
## Lista de conteuso
```bash
ls projetos
```
##
```bash
mkdir projetos
```
## Renomear pasta
```bash
mv projetos
```
## Mover pasta
```bash
mv projetos caminho_para_ir
```
## Excluir pasta
```bash
rm projetos
```
## Copiar arquivo
```bash
cp projetos novo_nome
```
 🚀 Como Publicar sua Página no GitHub Pages
1. Crie uma conta no GitHub (se ainda não tiver)

👉 Acesse github.com e crie sua conta.

2. Crie um novo repositório

Clique em New Repository.

Nomeie como quiser (ex: nocta-site).

Marque Public.

Clique em Create Repository.

3. Envie seu site para o repositório

Existem 2 formas: upload pelo navegador (mais fácil) ou usando Git.

✔️ Método fácil (via navegador)

Dentro do repositório, clique em Add file → Upload files.

Envie seu arquivo index.html (e outros arquivos do site).

Clique em Commit changes.

💡 Importante:
O GitHub Pages procura automaticamente um arquivo index.html.

4. Ativar o GitHub Pages

Dentro do repositório, clique em Settings.

No menu lateral, clique em Pages.

Na seção “Build and Deployment”:

Source: escolha Deploy from a branch

Branch: selecione main e depois /root

Clique em Save.
Felipe Poerner
publicar aplicações web