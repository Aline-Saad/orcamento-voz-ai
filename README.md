# Orçamento por Voz: API Inteligente com Spring Boot e Spring AI

API de orçamento financeiro pessoal que entende comandos de voz. A pessoa fala (ou escreve), a API
transcreve o áudio, o modelo decide qual função da aplicação chamar (Tool Calling), os dados são
persistidos e a resposta volta em texto ou em áudio.

```
áudio ─► transcrição (Whisper) ─► ChatClient + Tools ─► JPA/H2 ─► resposta ─► síntese de voz (TTS) ─► áudio
```

## Tecnologias

Java 21, Spring Boot 3.4, Spring AI 1.0, Spring Data JPA, H2, OpenAI (chat, Whisper e TTS).

## Estrutura

| Pacote | Responsabilidade |
|---|---|
| `controller` | Endpoints REST e tratamento de erros |
| `service` | Regras de negócio, `AssistenteService` (ChatClient) e `VozService` (STT/TTS) |
| `ai` | `OrcamentoTools`: funções expostas ao modelo com `@Tool` |
| `repository` / `model` | Persistência com JPA |
| `dto` | Objetos de entrada e saída |

## Como rodar

```bash
export OPENAI_API_KEY=sua-chave
./mvnw spring-boot:run      # ou: mvn spring-boot:run
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| POST | `/api/assistente/texto` | `{"mensagem": "gastei 35 reais no almoço"}` |
| POST | `/api/assistente/voz/texto` | Envia áudio (`audio`), recebe transcrição e resposta em JSON |
| POST | `/api/assistente/voz` | Envia áudio (`audio`), recebe a resposta em MP3 |
| POST | `/api/transacoes` | Cadastro manual de receita/despesa |
| GET | `/api/transacoes` | Últimas transações |
| GET | `/api/transacoes/resumo` | Receitas, despesas e saldo |
| GET | `/api/transacoes/despesas-por-categoria` | Gastos agrupados |

Exemplos:

```bash
curl -X POST localhost:8080/api/assistente/texto \
  -H 'Content-Type: application/json' \
  -d '{"mensagem":"gastei 35 reais no almoço hoje"}'

curl -X POST localhost:8080/api/assistente/voz \
  -F audio=@comando.mp3 --output resposta.mp3
```

## Tools disponíveis para o modelo

`registrarDespesa`, `registrarReceita`, `consultarSaldo`, `consultarGastosPorCategoria`, `listarUltimasTransacoes`.

## Próximos passos

Usuários e autenticação, orçamentos por categoria com alertas, memória de conversa (`ChatMemory`) e troca do H2 por PostgreSQL.
