# VozFinanceira AI

API inteligente para registrar e consultar receitas e despesas usando comandos em linguagem natural e áudio.

Projeto educacional inspirado no desafio final de Spring AI da DIO. A aplicação separa responsabilidades em `domain`, `application` e `infrastructure`.

## Funcionalidades
- Receber arquivo de áudio por endpoint REST.
- Transcrever áudio com Spring AI (`TranscriptionModel`).
- Interpretar comandos com `ChatClient`.
- Executar operações reais por Tool Calling (`@Tool`).
- Registrar receitas e despesas com Spring Data JPA.
- Consultar transações e resumo financeiro.
- Gerar resposta em áudio com `TextToSpeechModel`.

## Tecnologias
Java 21, Spring Boot 4.2.1, Spring AI 2.1.1, Spring Web MVC, Spring Data JPA, H2, OpenAI e Maven.

## Pré-requisitos
- JDK 21
- Maven 3.9+
- Chave de API da OpenAI

## Configuração
Crie uma chave em https://platform.openai.com/api-keys e configure a variável de ambiente. Não coloque a chave no código nem publique no GitHub.

Windows PowerShell:
```powershell
$env:OPENAI_API_KEY="sua-chave"
```

Linux/macOS:
```bash
export OPENAI_API_KEY="sua-chave"
```

## Executar
```bash
mvn spring-boot:run
```
Testes:
```bash
mvn test
```
A API ficará em `http://localhost:8080`.

## Endpoints

### Criar transação
`POST /api/transactions`
```json
{
  "type": "DESPESA",
  "description": "Almoço",
  "category": "Alimentação",
  "amount": 32.50
}
```

### Listar transações
`GET /api/transactions`

### Resumo financeiro
`GET /api/transactions/summary`

### Enviar comando em texto
`POST /api/assistant/text`
```json
{
  "message": "Registre uma despesa de 45 reais com combustível"
}
```

### Enviar comando de voz
`POST /api/assistant/voice` com `multipart/form-data`, campo `file`, contendo áudio.

```bash
curl -X POST http://localhost:8080/api/assistant/voice -F "file=@comando.mp3"
```
A resposta JSON contém a transcrição, a resposta do assistente e o áudio MP3 em Base64.

## Exemplos de comandos
- "Registre uma despesa de 80 reais com mercado."
- "Cadastre uma receita de 2500 reais referente ao salário."
- "Quanto eu gastei no total?"
- "Liste minhas transações."

## Arquitetura
- `domain`: modelo e contrato do repositório.
- `application`: casos de uso e serviço de assistente.
- `infrastructure`: API REST, persistência JPA, integração Spring AI e áudio.

## Observações
- Os modelos de IA dependem de uma chave OpenAI válida. O uso pode gerar custos no provedor.
- O banco H2 é em memória e reinicia quando a aplicação é encerrada.
- Os lançamentos são registros demonstrativos; não movimentam dinheiro.
- Antes de uso real, implemente autenticação, autorização, auditoria e proteção de dados.
- A integração com os modelos externos deve ser testada com credenciais válidas antes da apresentação.

## Referências
- https://github.com/digitalinnovationone/dio-spring-boot-learning-track
- https://github.com/digitalinnovationone/dio-spring-boot-learning-track/tree/main/05-spring-ai
- https://docs.spring.io/spring-ai/reference/index.html
