# Chatbot Telegram — Temperatura por Cidade (n8n)

Workflow do n8n que cria um bot no Telegram capaz de receber uma mensagem no formato:

```
Cidade,UF
```

e retornar a temperatura atual usando a API do OpenWeather.

---

## ✅ Como funciona

1. Recebe a mensagem no Telegram
2. Valida e formata `Cidade,UF`
3. Consulta o OpenWeather
4. Retorna a temperatura
5. Envia erro se o formato for inválido

---

## 📦 Requisitos

* n8n rodando
* Bot no Telegram
* API key do OpenWeather

---

## 🚀 Importação

1. Abra o n8n
2. Vá em **Workflows → Import from File**
3. Selecione `workflow-chatbot-telegram.json`
4. Salve

---

## 🔑 Credenciais

### Telegram

1. Crie um bot no telegram através do BotFather e copie o Token gerado
2. Abra o n8n
3. Vá em **Credentials → Create Credential**
4. Selecione o tipo **Telegram API**
5. Insira o Token do seu bot no campo **Access Token**
6. Salve

### OpenWeather

1. Crie uma conta no https://openweathermap.org/, acesse a mesma e vá até o menu My API Keys
2. Copie a Key já criada por padrão ou crie uma nova específica para o seu uso
3. IMPORTANTE: A OpenWeather pode levar de minutos até algumas horas para ativar a sua nova Key, portanto é necessário aguardar a validação para que o fluxo funcione conforme o esperado. Mais informações na sessão API calls return an error 401, em: https://openweathermap.org/faq
4. Abra o n8n
5. Acesse o fluxo `workflow-chatbot-telegram`
6. Abra o nó de **HTTP Request**
7. Na sessão de Query Parameters encontre o parâmetro com o name `appid` e substitua o campo value pela sua API key do OpenWeather
8. Salve

### Se estiver utilizando variáveis de ambiente no n8n

1. Crie as variáveis de ambiente dentro do environment do seu n8n no seu docker-compose.yml ou no seu arquivo .env
```
TELEGRAM_BOT_TOKEN=<Seu Token do Telegram>
OPENWEATHER_API_KEY=<Sua API Key do OpenWeather>
```
2. IMPORTANTE: Lembre-se de que o n8n restringe o uso de variáveis de ambiente por padrão, portanto se deseja utilizar dessa maneira você deve liberar o uso caso ainda não tenha feito:
```
N8N_BLOCK_ENV_ACCESS_IN_NODE=false
```
3. Para a credencial do Telegram, siga o mesmo processo de criação da credencial, porém substitua o valor do campo **Access Token** por:
```
{{ $env.TELEGRAM_BOT_TOKEN }}
```
4. Para a API Key do OpenWeather, siga o mesmo processo, porém substitua o value por:
```
{{ $env.OPENWEATHER_API_KEY }}
```
5. ⚠ Reinicie o container após alterar variáveis de ambiente
6. OBSERVAÇÃO: Se, ao substituir as variáveis, surgir um erro logo abaixo `[ERROR: access to env vars denied]`, teste o fluxo pois mesmo com o erro, se você fez todo o processo de cadastro e liberação das variáveis destacado acima, o fluxo deve funcionar.

---

## 💬 Uso

Exemplo:

```
São Paulo,SP
```

Resposta:

```
🌤️ A temperatura em São Paulo é de 25°C
```

Erro:

```
❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).
```