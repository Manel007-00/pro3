# pro3
# 🕵️ Jogo de Detetive

Jogo de mistério full stack feito do zero com **JavaScript**. A cada partida o jogo sorteia uma situação e três suspeitos, e o jogador precisa descobrir o culpado investigando os locais e lendo as pistas. Quem joga logado acumula pontos e aparece no ranking.

Projeto criado para praticar desenvolvimento web de ponta a ponta: servidor, banco de dados, autenticação e interface.

## Funcionalidades

- Situações e suspeitos **sorteados a cada partida**, então o mesmo caso nunca se repete igual
- Pistas por local, geradas com os nomes dos suspeitos sorteados, sempre com solução por eliminação
- **Limite de 2 tentativas** para acusar o culpado
- Botão **Jogar de novo**
- **Cadastro e login** de jogadores, com senha criptografada
- **Ranking** dos melhores detetives
- Visual temático, com fontes e cores de filme noir

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Back-end | Node.js + Express |
| Banco de dados | SQLite (módulo nativo `node:sqlite`) |
| Autenticação | Hash de senha com `scrypt` + token de sessão |
| Front-end | HTML, CSS e JavaScript puro (`fetch`, `localStorage`) |

## Como rodar

**Pré-requisito:** Node.js 22.13 ou superior (testado na v26).

```bash
# 1. Entre na pasta do projeto
cd backend

# 2. Instale as dependências
npm install

# 3. Crie e popule o banco de dados (só na primeira vez)
node seed.js

# 4. Suba o servidor
node index.js
```

Abra **http://localhost:3000** no navegador.

Durante o desenvolvimento, use `node --watch index.js` para o servidor reiniciar sozinho a cada alteração.

## Como jogar

1. Leia a situação na tela
2. Clique nos **locais** para ler as pistas
3. Descubra quem é o culpado por eliminação
4. Clique em **Acusar** no suspeito escolhido. Você tem 2 tentativas.

**Pontuação:** acertar de primeira vale **100 pontos**, acertar na segunda vale **50** e perder vale **0**. Só partidas jogadas com a conta logada entram no ranking.

## Rotas da API

| Método | Rota | Descrição |
| --- | --- | --- |
| POST | `/cadastro` | Cria uma conta (`nome`, `senha` com no mínimo 6 caracteres) |
| POST | `/login` | Entra na conta e devolve um `token` |
| GET | `/caso` | Inicia uma partida: sorteia a situação e os suspeitos |
| GET | `/pistas/:partidaId/:local` | Devolve a pista de um local da partida |
| POST | `/acusar` | Acusa um suspeito (`partidaId`, `suspeito`) |
| GET | `/ranking` | Lista os 10 jogadores com mais pontos |

O token é enviado no cabeçalho `Authorization: Bearer <token>`. O culpado nunca é enviado ao navegador antes do fim da partida.

## Estrutura do projeto

```
backend/
├── public/
│   └── index.html    # Tela do jogo (HTML, CSS e JS)
├── auth.js           # Criptografia e conferência de senha
├── database.js       # Conexão e tabelas do SQLite
├── index.js          # Servidor Express e rotas
├── seed.js           # Carga inicial de personagens, situações e pistas
└── package.json
```

## Banco de dados

Tabelas: `personagens`, `situacoes`, `pistas`, `usuarios`, `sessoes` e `resultados`. As pistas são guardadas como modelos com espaços (`{culpado}`, `{inocente1}`, `{inocente2}`), que o servidor preenche com os nomes sorteados.

## O que este projeto me ensinou

- Criar um servidor com **Express**, usando rotas GET e POST e parâmetros de rota
- Modelar tabelas e escrever consultas **SQL** com `JOIN`, `GROUP BY` e filtros
- Usar consultas preparadas (`?`) para evitar **SQL injection**
- Guardar senhas com **salt e hash**, e não em texto puro
- Manter o estado de cada partida no servidor, para o jogador não conseguir trapacear pelo navegador
- Conectar front-end e back-end com `fetch` e `async/await`

## Limitações conhecidas

- As partidas ficam na memória do servidor, então reiniciar o servidor encerra as partidas em andamento
- Os tokens de sessão não expiram
- A lista de locais e de personagens é fixa no banco e ainda não tem tela para cadastrar novos casos

## Próximos passos

- Caderno de pistas na tela
- Mais situações e personagens
- Expiração das sessões
- Deploy online

## Autor

Feito por **Hewerton Manoel do Nascimento**.
