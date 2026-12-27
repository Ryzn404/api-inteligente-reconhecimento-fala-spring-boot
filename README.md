# Assistente financeiro por voz

[![CI](https://github.com/Ryzn404/api-inteligente-reconhecimento-fala-spring-boot/actions/workflows/ci.yml/badge.svg)](https://github.com/Ryzn404/api-inteligente-reconhecimento-fala-spring-boot/actions/workflows/ci.yml)

API em Spring Boot que registra e consulta gastos por voz. Você envia um áudio dizendo "ontem gastei 80 reais no mercado"; o modelo transcreve, chama a função certa da aplicação e responde em MP3. O mesmo assistente atende por texto.

Fiz no desafio final da trilha Spring Boot da DIO, a partir do módulo [`05-spring-ai`](https://github.com/digitalinnovationone/dio-spring-boot-learning-track/tree/main/05-spring-ai).

```mermaid
flowchart LR
    A[Áudio] --> B[Transcrição] --> C[Modelo de chat]
    T[Texto] --> C
    C -->|Tool Calling| D[Casos de uso] --> E[(Banco)]
    C --> F[Resposta em MP3 ou JSON]
```

O modelo não acessa o banco. Ele só chama os casos de uso marcados com `@Tool`, então as regras de negócio são as mesmas da API REST.

## O que mudei no projeto base

- **Bug dos centavos:** o valor é guardado em centavos, mas a resposta não dividia por 100. R$ 80,50 virava 8050, na API e na fala do assistente.
- **Resumo de gastos** por categoria e por período, na API e como ferramenta do modelo.
- **Data nos gastos.** A data de hoje vai no prompt, porque sem ela o modelo não entende "ontem".
- **Validação no domínio:** valor maior que zero, descrição obrigatória e nada no futuro.
- **Erros explicados:** 400 com o motivo e 502 quando o provedor de IA recusa a chamada.
- **Endpoint de texto**, mais barato para testar, com um formato de resposta próprio.
- **Testes sem chave e sem Docker,** com H2 e os modelos simulados.

## Como rodar

Precisa do JDK 25. O perfil `local` usa H2 em arquivo; sem ele, o Spring Boot sobe um MySQL pelo Docker Compose.

```bash
export OPENAI_API_KEY="sua_chave"
./gradlew bootRun --args='--spring.profiles.active=local'
```

A API da OpenAI cobra por uso. Para testar de graça, crie uma chave na [Groq](https://console.groq.com/keys), defina `GROQ_API_KEY` e use os perfis `local,groq`. Nesse caso, a resposta em áudio continua dependendo da OpenAI.

## Endpoints

| Método | Caminho | O que faz |
| --- | --- | --- |
| `POST` | `/transactions` | Registra um gasto. `amount` em centavos; `date` opcional |
| `GET` | `/transactions/{category}` | Lista por categoria: `GROCERIES`, `PHARMA`, `AUTO`, `RESTAURANT`, `OTHER` |
| `GET` | `/transactions/summary?from=&to=` | Total geral e por categoria, com período opcional |
| `POST` | `/transactions/ai/text` | Conversa por texto: `{"message": "..."}` |
| `POST` | `/transactions/ai` | Recebe um áudio (campo `file`) e devolve MP3 |

```bash
curl -X POST http://localhost:8080/transactions/ai \
  -F "file=@src/test/resources/audio/recording-1.m4a" --output resposta.mp3
```

As outras requisições estão em [`requests.http`](requests.http).

## Testes

```bash
./gradlew test
```

Os testes que chamam o modelo de verdade só rodam com `OPENAI_API_KEY` ou `GROQ_API_KEY`. Eles conferem o que foi gravado no banco, e não o texto da resposta, que muda a cada chamada.

## Limitações

- O esquema usa `ddl-auto=update`, que não altera colunas existentes. Num banco criado antes das categorias novas, é preciso rodar `ALTER TABLE transaction_entity MODIFY category VARCHAR(255)` uma vez. O próximo passo é usar Flyway.
- `amount` entra em centavos e sai em reais.
- Ainda não dá para editar nem excluir um gasto.
