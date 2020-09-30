Classificação: Conteúdo público para devs para finalidade de troca de experiências.

Ponto de atenção:

1-VSCode e GitBash instalados no Hd externo

2-Pasta local sincronizada

Possíveis erros conexão:

git fatal: remote origin already exists.

Sign in failed: Error: network error

Notice: This extension is bundled with Visual Studio Code. It can be disabled but not uninstalled.

Solução:

1-Remover GitBash e instalar novamente https://git-scm.com/download/win

2-Digitar comandos abaixo na sequência

git remote add origin https://...(repositório)

git branch -M master

git push -u origin master

3-Conectar no GitHub

Aguardar atualização após refresh na página
