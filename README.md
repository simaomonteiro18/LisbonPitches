# LisbonPitches

[![CI](https://github.com/simaomonteiro18/LisbonPitches/actions/workflows/ci.yml/badge.svg)](https://github.com/simaomonteiro18/LisbonPitches/actions/workflows/ci.yml)

Plataforma de descoberta e reserva de campos de futebol na Área Metropolitana de Lisboa, construída em Java/Spring Boot no backend e React/Vite no frontend.

**53 campos reais catalogados · 18 endpoints REST · 5 entidades · 102 testes (JUnit 5, Mockito, MockMvc, TestRestTemplate)**

🌐 **[Demo online](https://lisbonpitches.vercel.app)**

🔗 **[API em produção](https://lisbonpitches-production.up.railway.app/pitches)**
— `GET /pitches` devolve uma página de campos (parâmetros `page`, `size` e `sort`, com filtros opcionais por `city`, `name` e `pitchAccess`).

![Página inicial do LisbonPitches](docs/lisbonpitches-website.jpg)

## Foco do projeto

O foco do LisbonPitches é o backend: a API em Java/Spring Boot, o modelo de
domínio, a segurança com JWT e os testes. O frontend em React existe para
demonstrar a API de ponta a ponta. O redesign visual (animações, mapas e
adaptação a telemóvel) foi feito com apoio de IA, a partir das minhas
decisões de produto e de design.

## O que resolve

Encontrar campos de futebol reais na AML — públicos (acesso livre) e
privados (normalmente de clubes ou empresas, pagos) — com morada, mapa,
tipo de jogo e contacto, sem ter de procurar caso a caso. Nos campos que já
suportam reserva online pelo site, também é possível marcar hora e
convidar outros jogadores, com o custo dividido automaticamente por quem
confirmar presença.

### Histórias de utilizador

- **Como jogador**, quero encontrar campos perto de mim, filtrar por
  cidade, nome e se são públicos ou privados, e ver a informação relevante
  (preço, tipo de jogo, contacto) antes de decidir.
- **Como organizador**, quero reservar um campo que suporte reserva
  online, e convidar outros jogadores para essa reserva.
- **Como participante**, quero aceitar convites e saber quanto tenho de
  pagar, com o valor dividido automaticamente por quem confirmou presença.
- **Como jogador interessado num campo privado sem reserva online ainda**,
  quero ver o contacto direto (telefone/email) do campo.

## Dados

**53 campos reais** da Área Metropolitana de Lisboa (Sintra, Amadora,
Oeiras, Loures, Lisboa, entre outros) — aproximadamente 30 privados e 23
públicos — recolhidos manualmente, um a um, sem scraping automático nesta
versão. Cada campo tem tipo (Futebol 5/7/11, Futsal), acesso (público ou
privado) e, quando aplicável, preço, morada, coordenadas, imagem e
contacto. O scope geográfico está limitado à AML por agora; alargar exige
mais campos recolhidos à mão ou submissões de utilizadores.

## Funcionalidades

- **Pesquisa de campos** (`/pitches/todos`) por nome, cidade e acesso
  (público/privado/ambos), entre os 53 campos catalogados.
- **Página de destaque** (`/pitches`) com campos em destaque e um mapa
  interativo de todos os campos, com legenda a distinguir público (verde)
  de privado (laranja).
- **Página de detalhe por campo** (`/pitches/:id`) com morada, tipo, preço
  (quando aplicável), mapa interativo e contacto direto para campos
  privados sem reserva online.
- **Reservas** com validação de sobreposição de horário (ao nível da base
  de dados) e slots definidos por campo (30 ou 60 minutos), convite de
  outros jogadores e divisão automática do custo pelos participantes que
  aceitaram (incluindo o organizador). O pedido de reserva é validado contra
  a disponibilidade: início alinhado com os slots do campo, dentro do
  horário do campo e só em slots livres.
- **Disponibilidade** (`GET /pitches/{id}/availability?date=AAAA-MM-DD`,
  público): devolve os slots de um campo num dia, cada um com a hora de
  início e se está livre, a partir do horário do campo (dia de semana ou
  fim de semana), das reservas existentes e, se o dia for hoje, dos slots
  que já passaram (hora de Lisboa). O estado indica se o campo aceita
  reservas (`BOOKABLE`, `NOT_BOOKABLE`) ou se ainda não tem horário
  definido (`NO_SCHEDULE`).
- **Autenticação por JWT** (registo/login) com Spring Security aplicado a
  todos os 18 endpoints exceto os públicos (`/pitches`, `/pitches/{id}`,
  `/pitches/{id}/availability`, `/users`, `/login`).
- **Rate limiting no login**: no máximo 5 tentativas falhadas por IP em 15
  minutos; à seguinte a API responde `429 Too Many Requests` com o header
  `Retry-After`. Implementado num filtro (`LoginRateLimitFilter`) com
  contadores em memória (Caffeine), por isso reiniciam num novo deploy.
- **Password forte no registo**: mínimo de 8 caracteres com maiúscula,
  minúscula, número e símbolo, validada no backend (`400` a indicar o que
  falta) e com os requisitos mostrados em tempo real no formulário.
- **Paginação** em `GET /pitches` (`page`, `size`, `sort`), usada na página
  de pesquisa do frontend.
- **CI** no GitHub Actions: os testes correm a cada push (ver o badge no
  topo).
- **Cache** da lista de campos do mapa (`/pitches/map`) com Caffeine, com
  validade de 10 minutos.
- **Sugestão de novos campos**, direto da Home, entregue por email via
  FormSubmit (sem backend próprio).

## Documentação da API

A API está documentada com OpenAPI (springdoc) e pode ser explorada e testada diretamente no Swagger UI:

https://lisbonpitches-production.up.railway.app/swagger-ui.html

Os endpoints protegidos aceitam o token JWT através do botão "Authorize".

### Endpoints

Os endpoints públicos não precisam de token. Todos os outros exigem o
header `Authorization: Bearer <jwt>`, obtido no login.

#### Autenticação e utilizadores

| Método | Endpoint | Descrição | Acesso |
|--------|----------|-----------|--------|
| POST | `/login` | Autenticar e receber o JWT | Público |
| POST | `/users` | Registar um utilizador | Público |
| GET | `/users/{id}` | Resumo do próprio utilizador | JWT |

#### Campos

| Método | Endpoint | Descrição | Acesso |
|--------|----------|-----------|--------|
| GET | `/pitches` | Página de campos (`page`, `size`, `sort`), com filtros opcionais `city`, `name` e `pitchAccess` | Público |
| GET | `/pitches/{id}` | Detalhe de um campo | Público |
| GET | `/pitches/featured` | Campos em destaque | Público |
| GET | `/pitches/map` | Campos para o mapa (em cache) | Público |
| GET | `/pitches/{id}/availability?date=AAAA-MM-DD` | Slots do campo nesse dia (`status`, `slots` e `slotMinutes`) | Público |

#### Reservas

| Método | Endpoint | Descrição | Acesso |
|--------|----------|-----------|--------|
| POST | `/reservations` | Criar uma reserva, validada contra a disponibilidade | JWT |
| GET | `/reservations?userId={id}` | Reservas do próprio utilizador | JWT |
| GET | `/reservations/{id}` | Detalhe de uma reserva | JWT |
| DELETE | `/reservations/{id}` | Cancelar uma reserva (só o organizador, antes de começar) | JWT |

#### Convites

| Método | Endpoint | Descrição | Acesso |
|--------|----------|-----------|--------|
| POST | `/invitations` | Convidar um jogador para uma reserva | JWT |
| GET | `/invitations?reservationId={id}` | Convites de uma reserva | JWT |
| GET | `/invitations/me` | Os meus convites | JWT |
| PATCH | `/invitations/{id}/accept` | Aceitar um convite | JWT |
| PATCH | `/invitations/{id}/reject` | Recusar um convite | JWT |
| DELETE | `/invitations/{id}` | Apagar um convite | JWT |

### Nota sobre o login

Registo e login estão implementados (Spring Security + JWT, password com
hash BCrypt) e acessíveis em "Entrar ou registar", na navegação. Hoje só
quatro campos (InFoot, Arena PlaySports Mem Martins, Beloura Soccer e
Quantum Park) suportam reserva online de ponta a ponta; nos restantes
mostra-se o contacto direto do campo.

## Stack

**Backend**
- Java 21
- Spring Boot
- Spring Security + JWT
- Spring Data JPA / Hibernate
- Caffeine (cache e rate limiting)
- PostgreSQL (produção) e H2 (desenvolvimento)
- Docker
- JUnit 5, Mockito, MockMvc, TestRestTemplate — 102 testes em 21 classes,
  três camadas (unidade, mocks e integração HTTP, incluindo um teste com
  servidor real)
- Maven

**Frontend**
- React 19
- Vite
- React Router
- Mapbox GL JS (mapas interativos)

## Estrutura do repositório

```
backend/             API em Java/Spring Boot (Maven, Dockerfile)
docs/                diagramas e documentação
frontend/            React/Vite
docker-compose.yml   PostgreSQL e API para desenvolvimento local
```

## Como correr localmente

### Backend (H2, sem dependências externas)

1. Clona o repositório
2. Tens de ter o Java 21 instalado
3. A partir de `backend/`, corre:
   ```
   cd backend
   ./mvnw spring-boot:run
   ```
   (ou abre a pasta `backend/` numa IDE e corre a classe `LisbonPitchesApplication`)
4. O perfil `test` já vem activo por defeito, com H2 em memória e dados de
   exemplo inseridos automaticamente (incluindo os campos reais do
   `pitches-import.csv`)
5. A aplicação sobe em `http://localhost:8080`

### Frontend

1. A partir de `frontend/`, corre `npm install`
2. Cria um `.env` com `VITE_API_URL` (ex.: `http://localhost:8080`) e
   `VITE_MAPBOX_TOKEN` (token público do Mapbox, necessário para os mapas)
3. Corre `npm run dev`
4. A aplicação sobe em `http://localhost:5173`

### Produção (PostgreSQL via Docker)

1. Com o Docker a correr, copia `.env.example` para `.env` na raiz e
   preenche `POSTGRES_PASSWORD` e `JWT_SECRET`
2. Na raiz do repositório, corre:
   ```
   docker compose up --build
   ```
3. O Docker Compose arranca o PostgreSQL 18 e a API com o perfil `prod`; o
   Flyway aplica as migrações no arranque
4. A API sobe em `http://localhost:8080`

## Modelo de domínio

![Diagrama UML](docs/LisbonPitches%20Architecture.drawio.png)

Cinco entidades principais: `User`, `Pitch`, `Reservation`, `Invitation` e
`OpeningHours`, expostas através de 18 endpoints REST e 9 DTOs. O convite
(`Invitation`) é a entidade de ligação entre utilizador e reserva, e guarda
o estado do convite. `Pitch` guarda tipo, acesso (público/privado), morada/coordenadas,
preço, contacto e se suporta reserva online (`reservable`). `OpeningHours`
guarda o horário de abertura de cada campo, por tipo de dia (dia de semana
ou fim de semana).

## Decisões técnicas

As escolhas principais do backend, o problema que resolvem e o custo que
aceitei em cada uma.

### Reservas

- **Duas reservas no mesmo horário.** Dois pedidos em simultâneo podiam ver
  o mesmo horário livre e reservá-lo os dois. A criação da reserva usa
  bloqueio pessimista na base de dados, com um teste de concorrência que o
  comprova. Custo: pedidos para o mesmo campo esperam uns pelos outros, o
  que com o volume atual não se nota.
- **Horários depois da meia-noite.** Há campos que fecham à 01:00 e reservam
  de 30 em 30 minutos. O horário pertence ao dia em que abre, abertura e
  fecho são `LocalTime` (se o fecho é anterior à abertura, fecha no dia
  seguinte) e a disponibilidade devolve cada slot com data e hora
  completas. Rejeitei devolver também o resto do dia anterior na resposta
  de cada dia, porque repetia slots e obrigava a consultar o dia anterior
  em todos os pedidos. Há um caso limite conhecido (dia seguinte sem
  horário) que ficou documentado e não corrigido, porque não acontece com
  os dados atuais.
- **Duração do slot por campo.** Cada campo tem `slotMinutes` (60 por
  omissão), em vez de um enum de 30 ou 60, para suportar outras durações
  sem mudar o modelo. O início da reserva tem de coincidir com a grelha, a
  duração é múltipla do slot e o preço é proporcional aos minutos.
- **Mudar a API sem partir produção.** Backend e frontend fazem deploy em
  separado, por isso a mudança foi feita em sete PRs pequenos: o backend
  devolveu os campos novos ao lado dos antigos, o frontend passou a usar os
  novos e só no fim os antigos foram removidos.

### Dados e migrações

- **Flyway com o esquema validado.** A primeira migração regista o esquema
  de produção que já existia, e em produção o Hibernate corre com
  `ddl-auto=validate`. Uma migração aplicada nunca se edita: quando a V6
  foi para produção vazia por engano, a correção foi a V7.
- **Integridade.** Email único garantido por restrição na base de dados
  (V8). O utilizador de demonstração saiu do seed de produção.

### Segurança

- **Autenticação.** JWT com Spring Security e passwords com BCrypt. Um token
  inválido não devolve erro por si só: o pedido segue como não autenticado
  e as rotas protegidas recusam-no.
- **Password forte**, validada no registo, no `UserService`.
- **Limite de tentativas de login por IP**, num filtro com contadores em
  Caffeine. Limitar por email deixava qualquer pessoa bloquear a conta de
  outra. Os contadores ficam em memória porque há uma só instância; com
  várias teriam de passar para um sítio partilhado.
- **Cada utilizador só lê os seus dados** pessoais e as suas reservas.

### Desempenho e API

- **Cache com Caffeine em vez de Redis.** Com uma só instância, o Redis
  seria mais um serviço para manter sem ganho. Expira ao fim de 10 minutos
  e guarda DTOs, não entidades.
- **Paginação, e uma pesquisa sem resultados devolve `200` com `[]`**, não
  `404`: não encontrar nada não é um erro.
- **Swagger público em produção**, para quem avalia o projeto poder
  explorar a API.

### Entrega

- **Docker multi-stage**, com a imagem final a correr sem root.
- **CI no GitHub Actions** e `main` protegida: tudo entra por PR.
- **Deploy** do backend no Railway e do frontend na Vercel, com as origens
  de CORS definidas por configuração.

## Fora do MVP

- **Backoffice** para gerir campos e ver reservas, com autenticação por
  papéis. Campos continuam a vir por seed/csv, não por criação direta de
  utilizadores.
- **Sistema de amigos.** Convites são por username ou email.
- **Notificações.**
- **Pagamentos reais.**
- **App móvel.**
- **Upload de imagem próprio** (imagens vêm de URLs externos por agora).

---

> "Some people think football is a matter of life and death. I don't like that
> attitude. I can assure them it is much more serious than that."
> — Bill Shankly
