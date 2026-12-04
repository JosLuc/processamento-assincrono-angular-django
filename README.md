# Processamento Assíncrono com Fila | Angular · Django · RabbitMQ · Celery

Aplicação full-stack em que o usuário envia três números por uma tela em Angular e o cálculo da **média** e da **mediana** acontece em segundo plano, num worker Celery alimentado por uma fila no RabbitMQ. A tela mostra o item como `Processing` assim que ele é criado e atualiza para `Successfully`, com os resultados, quando o worker termina.

O projeto demonstra o fluxo completo de uma tarefa assíncrona: front-end → API REST → fila de mensagens → worker → banco → consulta de status pelo front-end.

## Funcionalidades

- Formulário com três campos numéricos obrigatórios (Reactive Forms + Angular Material)
- Criação do processamento pela API, que responde na hora com `id` e status `Processing`
- Cálculo de média e mediana em segundo plano (Celery + RabbitMQ), com resultado arredondado em 2 casas
- Acompanhamento do status pela tela, consultando a API a cada 2 segundos até a conclusão
- Tabela com os envios, status e resultados (Angular Material + virtual scroll do CDK)
- Remoção de um item, permitida apenas depois que o processamento terminou (regra validada na API)

## Fluxo

```
Angular ──POST /core/processing/──▶ Django REST ──salva (Processing)──▶ SQLite
   │                                     │
   │                                     └── numbers_processing.delay(id) ──▶ RabbitMQ ──▶ worker Celery
   │                                                                                         │
   └──GET /core/status/{id}/ (a cada 2 s)◀── Django REST ◀── salva média, mediana e Successfully ┘
```

## Tecnologias

- **Front-end:** Angular 19 (standalone components), TypeScript, Reactive Forms, Angular Material, Angular CDK, RxJS (HttpClient)
- **Back-end:** Python, Django 4.2, Django REST Framework, django-cors-headers
- **Processamento assíncrono:** Celery 5.5, RabbitMQ 3 (com painel de gerenciamento), django-celery-results
- **Banco de dados:** SQLite
- **Testes:** `APITestCase` do Django REST Framework
- **Infraestrutura:** Docker e Docker Compose

## Endpoints da API

| Método | Rota | O que faz |
|---|---|---|
| `POST` | `/core/processing/` | Recebe `num1`, `num2` e `num3`, cria o registro com status `Processing` e envia a tarefa para a fila. Responde `201` com `id` e `status`, ou `400` se a entrada for inválida. |
| `GET` | `/core/status/{id}/` | Retorna os números, o status e, quando concluído, a média e a mediana. |
| `DELETE` | `/core/processing_delete/{id}/` | Remove o registro se o status for `Successfully`; caso contrário, responde `400`. |

Exemplo de criação:

```http
POST /core/processing/
Content-Type: application/json

{ "num1": 10, "num2": 20, "num3": 33.5 }
```

```json
{ "id": 1, "status": "Processing" }
```

## Como executar

**Pré-requisito:** [Docker](https://www.docker.com/) com Docker Compose. No Windows, o Docker Desktop precisa estar aberto.

```bash
git clone https://github.com/JosLuc/processamento-assincrono-angular-django.git
cd processamento-assincrono-angular-django
docker compose up -d --build
```

| Serviço | Endereço |
|---|---|
| Aplicação (Angular) | http://localhost:4200 |
| API (Django) | http://localhost:8000/core/ |
| Painel do RabbitMQ | http://localhost:15672 (usuário e senha padrão `guest`) |

Para parar: `docker compose down`.

O Docker Compose sobe quatro serviços: `frontend`, `backend`, `celery` (worker) e `rabbitmq`. O SQLite não tem container próprio porque é um arquivo dentro do back-end.

## Organização do código

```
backend/
├── django_api/      # configuração do projeto Django e do Celery (celery.py, settings.py, urls.py)
└── core/
    ├── models.py       # ModelsProcessing: números, status, média, mediana e data de criação
    ├── serializers.py  # validação da entrada e serialização da resposta
    ├── views.py        # endpoints de criação, consulta de status e remoção
    ├── tasks.py        # tarefa Celery que calcula média e mediana
    └── tests.py        # testes da API
frontend/src/app/
├── services/api.service.ts                 # chamadas HTTP para a API
└── features/components/form-number/        # formulário, tabela e acompanhamento do status
docker-compose.yml
```

## Decisões técnicas

- **Fila em vez de cálculo na própria requisição:** a API só registra o pedido e devolve a resposta na hora; o processamento fica com o worker. É o mesmo padrão usado quando a tarefa é demorada e não pode travar a requisição do usuário.
- **Status persistido no banco:** o worker grava o resultado e o status no mesmo registro, e o front-end consulta esse status pela API. Assim a tela não depende de manter uma conexão aberta com o worker.
- **Regra de remoção na API, não só na tela:** o botão de remover só aparece para itens concluídos, mas é a API que garante a regra, devolvendo `400` para itens ainda em processamento.
- **Arredondamento no model:** média e mediana são arredondadas em 2 casas no `save()`, então todo consumidor recebe o mesmo valor.
- **Worker no Windows:** o Celery usa o pool `solo` quando roda no Windows, que não suporta o pool padrão.

## Testes

O arquivo `backend/core/tests.py` tem 5 testes de API com `APITestCase` cobrindo criação, consulta de status, arredondamento e a regra de remoção (item concluído pode ser removido; item em processamento não). No teste de criação, a chamada para a fila é substituída por um mock, que também confere se a tarefa foi enviada com o `id` certo; assim a suíte não depende do RabbitMQ estar no ar.

```bash
docker compose exec backend python manage.py test core
```

## Melhorias futuras

- Testar a tarefa `numbers_processing` diretamente (cálculo de média e mediana e mudança de status)
- Trocar a consulta periódica por WebSocket ou Server-Sent Events
- Mover `SECRET_KEY`, `DEBUG` e CORS para variáveis de ambiente, com um `.env.example`
- Trocar o SQLite por PostgreSQL em um serviço do Docker Compose
- Adicionar testes de front-end e um pipeline de CI que rode as suítes a cada push

## Status

Concluído.
