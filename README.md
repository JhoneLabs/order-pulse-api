# order-pulse-api

Plataforma de gerenciamento de pedidos com processamento assíncrono e notificações em tempo real.

## Sobre o projeto

O order-pulse-api expande os conceitos do projeto anterior introduzindo filas, cache e comunicação assíncrona. O sistema gerencia o ciclo de vida completo de pedidos, disparando notificações e atualizando estoques de forma desacoplada via Celery.

## Tecnologias

- Python & Django
- Django REST Framework
- PostgreSQL
- Celery + Redis
- Docker & Docker Compose
- React (painel de visualização)
- Pytest

## Funcionalidades

- Criação e acompanhamento de pedidos
- Atualização de status com histórico de eventos
- Processamento assíncrono via filas (Celery)
- Envio de notificações por e-mail ao mudar status
- Cache de consultas frequentes com Redis
- Painel React para visualização dos pedidos em tempo real
- Logs estruturados por operação

## Arquitetura

O projeto adota uma arquitetura orientada a eventos internamente. Ao criar ou atualizar um pedido, eventos são publicados em filas do Celery, que disparam workers responsáveis por notificações e atualizações de estoque de forma independente da requisição principal.

```
Requisição → API Django → Banco de dados
                       ↓
                  Fila (Redis)
                       ↓
              Worker Celery → E-mail / Estoque
```

## Serviços (Docker Compose)

| Serviço  | Descrição              |
|----------|------------------------|
| api      | Django + DRF           |
| db       | PostgreSQL             |
| redis    | Cache e broker Celery  |
| worker   | Celery worker          |
| frontend | Painel React           |

## Como rodar

```bash
git clone https://github.com/sua-org/order-pulse-api
cd order-pulse-api
cp .env.example .env
docker compose up --build
```

A API estará disponível em `http://localhost:8000` e o painel em `http://localhost:3000`.
