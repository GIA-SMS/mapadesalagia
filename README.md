# Mapa de Sala GIA

Site da escala da sala de computadores da GIA, protegido por senha.

## Arquivos

- `index.html`: tela de senha. O site inteiro está guardado dentro dele de forma criptografada (AES-256) e só abre com a senha da equipe.
- `img/`: logos da Prefeitura, da GIA e do DIA.

## Publicar no GitHub Pages

1. Envie `index.html` e a pasta `img` para o repositório (substituindo os arquivos antigos).
2. Apague o `dados.json`, se existir: ele não é criptografado.
3. Settings > Pages: Source "Deploy from a branch", branch `main`, pasta `/ (root)`.

## Registrar ausências e trocas de horário

O formulário do site grava na aba Ausências da planilha da escala, por meio do Apps Script instalado na planilha (Extensões > Apps Script). Se o script for reimplantado com um endereço novo, o `index.html` precisa ser gerado de novo.

## Senha

- Quem marcar "Lembrar neste computador" não precisa digitar de novo naquele navegador.
- Para trocar a senha, gere um novo `index.html` com a nova senha e substitua o arquivo.

## Dados

O site lê as planilhas da escala e de férias direto do Google, que precisam estar como "Qualquer pessoa com o link: Leitor".
