# Big-Data-Challenge-

# Arquitetura de Software — Sistema de Venda de Ingressos

## 1. Objetivo

Propor uma arquitetura para a venda de ingressos de um evento de grande porte, como o Rock in Rio, capaz de suportar picos de acessos simultâneos, impedir vendas acima do estoque disponível e reduzir a vantagem de usuários com conexões de internet mais rápidas.

## 2. Diagrama da arquitetura

<img width="1600" height="800" alt="image" src="https://github.com/user-attachments/assets/a2f06550-036b-4af0-a22d-7fbadd7fdf92" />


## 3. Componentes e responsabilidades

| Componente | Responsabilidade |
| --- | --- |
| Cloudflare — DNS | Gerenciamento e resolução do domínio. |
| Cloudflare — CDN | Distribuição e cache dos arquivos estáticos, reduzindo a carga sobre a infraestrutura de origem. |
| Cloudflare — WAF e proteção DDoS | Filtragem de requisições maliciosas, mitigação de ataques e controle de requisições excessivas. |
| Amazon S3 | Armazenamento dos arquivos HTML, CSS, JavaScript e imagens do front-end, servindo como origem do conteúdo para a CDN. |
| Load Balancer | Atua como reverse proxy, distribui requisições entre as instâncias da API e verifica sua disponibilidade por meio de health checks. |
| FastAPI (duas instâncias) | Autenticação, autorização, gerenciamento da fila virtual, regras de negócio, reservas, pedidos e integração com pagamentos. As instâncias são stateless e executam o mesmo código. |
| Redis | Cache, sessões temporárias, ordenação da fila virtual, tokens de acesso e controle da quantidade de compradores simultâneos. Compartilha o estado entre as instâncias da API. |
| PostgreSQL | Persistência de usuários, eventos, estoque, reservas, pedidos, pagamentos e ingressos. Garante a integridade e a consistência das transações. |
| RabbitMQ | Mensageria para tarefas assíncronas, desacoplando o processamento secundário das requisições HTTP. Permite confirmações de consumo e retentativas configuradas. |
| Workers | Processos que consomem mensagens do RabbitMQ, emitem ingressos, geram QR Codes e enviam notificações. Também podem executar rotinas agendadas para expirar reservas. |
| Gateway de pagamento | Serviço externo responsável por processar pagamentos e informar seu status ao backend. |

## 4. Fluxo de funcionamento

1. O usuário acessa o domínio através do Cloudflare, que aplica as regras de segurança e distribui o conteúdo estático armazenado no S3.
2. As requisições dinâmicas são encaminhadas ao Load Balancer, que as distribui entre as instâncias FastAPI.
3. A API identifica o usuário e registra sua sessão na fila virtual do Redis. Um cookie seguro permite recuperar a sessão sem perder a posição durante uma desconexão temporária.
4. A API libera usuários para a compra de acordo com a ordem da fila e a capacidade disponível, concedendo uma autorização temporária.
5. O PostgreSQL realiza a reserva do ingresso em uma transação atômica, verificando e reduzindo o estoque disponível.
6. O gateway processa o pagamento. A API valida a confirmação e atualiza o pedido de maneira idempotente, evitando processamento duplicado.
7. Após a confirmação da venda, um evento é encaminhado de forma confiável ao RabbitMQ para que os workers realizem a emissão do ingresso e o envio das notificações.
8. Reservas expiradas são canceladas de forma transacional e retornam ao estoque. Pagamentos recebidos após a expiração devem ser conciliados, com estorno quando não houver uma reserva válida.

## 5. Respostas aos requisitos do desafio

### Como suportar uma grande quantidade de acessos simultâneos?

A CDN absorve grande parte das requisições de conteúdo estático, enquanto o Load Balancer distribui as requisições dinâmicas entre as instâncias FastAPI. A aplicação permite escalabilidade horizontal conforme a demanda.

A fila virtual, cujo estado é mantido no Redis, controla a admissão de compradores, protegendo o backend e o PostgreSQL contra sobrecarga. O RabbitMQ permite executar tarefas secundárias de forma assíncrona, reduzindo o tempo de resposta das APIs.

### Como garantir que não sejam vendidos ingressos acima do estoque disponível?

O PostgreSQL é a fonte oficial do estoque. A disponibilidade é verificada e atualizada dentro de uma mesma transação atômica, utilizando uma atualização condicional ou bloqueio de linha para impedir condições de corrida.

O ingresso permanece reservado durante um prazo determinado. A confirmação do pagamento converte a reserva em venda; caso contrário, a reserva expira e o estoque é recomposto. A confirmação e a expiração devem respeitar o estado da reserva de forma transacional.

Dessa maneira, duas requisições simultâneas não conseguem reservar o mesmo ingresso ou consumir estoque inexistente.

### Como reduzir a vantagem de usuários com internet mais rápida?

Uma sala de espera virtual é aberta antes do início das vendas. No momento da abertura, as posições dos participantes presentes são sorteadas. Novos participantes são adicionados ao final da fila, seguindo o princípio FIFO.

O Redis mantém a ordenação da fila, enquanto um identificador de sessão em um cookie seguro permite recuperar a posição após atualizações da página ou desconexões temporárias. A autorização de compra é vinculada ao usuário e validada pela API, impedindo que alguém simplesmente acesse o endpoint de compra para furar a fila.

A janela de compra e a reserva temporária reduzem a necessidade de competir pela velocidade de cada requisição. Essa abordagem reduz a desigualdade de acesso, mas não elimina integralmente os efeitos da latência, especialmente entre usuários que chegam após a abertura das vendas.

## 6. Considerações para produção

A arquitetura é uma proposta conceitual. As duas instâncias FastAPI representam uma configuração inicial, que deve ser dimensionada mediante testes de carga. Para produção, recomenda-se:

- Alta disponibilidade e replicação dos componentes críticos, incluindo persistência e recuperação da fila no Redis.
- Monitoramento, alertas e escalabilidade horizontal das APIs e dos workers.
- Publicação confiável de eventos com Transactional Outbox e consumidores idempotentes.
- Proteção contra acesso direto às origens, com HTTPS e acesso controlado ao S3.
- Cache restrito a conteúdo público; sessões, posições na fila e compras não devem ser armazenadas em cache compartilhado.
- Controle atômico de admissão e limites de compra por usuário, além de mecanismos antibot.

Nenhuma infraestrutura possui capacidade ilimitada. A combinação de escalabilidade horizontal, controle de admissão e consistência transacional permite atender picos de demanda sem comprometer a integridade das vendas.
