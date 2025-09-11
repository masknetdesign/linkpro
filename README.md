# Integração com Google Sheets

## Passo a passo

1. **Crie um projeto no Google Cloud**
   - Acesse https://console.cloud.google.com/
   - Crie um novo projeto.

2. **Ative as APIs necessárias**
   - No painel do projeto, vá em “APIs e serviços” > “Biblioteca”.
   - Procure e ative:
     - Google Sheets API
     - Google Drive API (opcional, mas recomendada)

3. **Crie credenciais de serviço**
   - Vá em “APIs e serviços” > “Credenciais”.
   - Clique em “Criar credenciais” > “Conta de serviço”.
   - Siga os passos e baixe o arquivo JSON das credenciais (exemplo: `credentials.json`).

4. **Compartilhe a planilha com o e-mail da conta de serviço**
   - Crie uma planilha no Google Sheets.
   - Compartilhe a planilha com o e-mail que aparece no campo `client_email` do seu arquivo de credenciais.

5. **Instale as dependências no seu projeto Node.js**
   - No terminal, rode:
     ```powershell
     npm install googleapis
     ```

6. **Exemplo de uso básico em Node.js**
   ```javascript
   const { google } = require('googleapis');
   const credentials = require('./LINK-PRO/server/credentials.json');

   const sheets = google.sheets('v4');
   const auth = new google.auth.GoogleAuth({
     credentials,
     scopes: ['https://www.googleapis.com/auth/spreadsheets'],
   });

   async function readSheet() {
     const client = await auth.getClient();
     const spreadsheetId = 'ID_DA_SUA_PLANILHA'; // copie da URL da planilha
     const range = 'Página1!A1:B10'; // ajuste conforme necessário

     const res = await sheets.spreadsheets.values.get({
       auth: client,
       spreadsheetId,
       range,
     });

     console.log(res.data.values);
   }

   readSheet();
   ```

7. **Execute o código**
   - No terminal:
     ```powershell
     node seu-arquivo.js
     ```

---

Se quiser exemplos para escrever na planilha ou integrar com rotas do seu servidor, consulte a documentação ou peça ajuda!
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
