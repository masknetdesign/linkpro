# LINK-PRO

Este projeto é um sistema de cadastro com integração ao Google Sheets e upload de arquivos.

## Como funciona
- Formulário HTML para cadastro de usuários e upload de arquivos.
- Backend Node.js recebe os dados, salva arquivos localmente e registra as informações na planilha do Google Sheets.

## Como rodar
1. Instale as dependências:
   ```powershell
   cd LINK-PRO/server
   npm install
   ```
2. Adicione o arquivo `credentials.json` (não subir para o GitHub!) na pasta `server`.
3. Compartilhe sua planilha do Google Sheets com o e-mail da conta de serviço.
4. Inicie o servidor:
   ```powershell
   node index.js
   ```
5. Acesse o formulário em:
   ```
   http://localhost:3000/forms.html
   ```

## Segurança
- O arquivo `credentials.json` e a pasta `uploads` estão protegidos pelo `.gitignore`.

## Observações
- O Google Sheets só armazena texto. Os arquivos enviados ficam na pasta `server/uploads` e o nome aparece na planilha.
- Para links diretos aos arquivos, acesse: `http://localhost:3000/uploads/NOME_DO_ARQUIVO`

---

Se precisar de ajuda para configurar ou usar, consulte o README ou abra uma issue!
