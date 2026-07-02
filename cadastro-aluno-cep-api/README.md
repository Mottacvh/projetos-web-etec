# 📋 Cadastro de Aluno com Busca Automática de CEP

Sistema de cadastro que consome uma **API pública (ViaCEP)** para preencher o endereço automaticamente a partir do CEP digitado, e permite vincular o aluno a um curso. Os dados podem ser exportados e importados em formato JSON.

## Funcionalidades

- Busca de endereço em tempo real via `fetch` na API do ViaCEP, com tratamento de erros (CEP inválido, falha de conexão).
- Cadastro de dados pessoais do aluno (nome, documento, telefone, e-mail, endereço).
- Exportação do cadastro para um arquivo `.json` (usando `Blob` e `URL.createObjectURL`).
- Importação de um cadastro salvo, populando os campos automaticamente a partir do JSON.
- Vínculo do aluno a um curso, gerando um segundo arquivo JSON de matrícula.

## Tecnologias

- HTML5 + CSS (W3.CSS para o layout responsivo)
- JavaScript (`async/await`, `fetch`, manipulação de arquivos com `FileReader`)
- API pública: [ViaCEP](https://viacep.com.br/)

## Como rodar

Basta abrir o arquivo `index.html` em um navegador. É necessário estar conectado à internet para a busca de CEP funcionar (a API é externa).

---
Projeto desenvolvido durante o curso técnico em Desenvolvimento de Sistemas — ETEC Pedro D'Arcádia Neto.
