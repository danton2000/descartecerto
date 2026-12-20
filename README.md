# DescarteCerto

Plataforma web para conectar cidadãos a pontos de coleta de resíduos recicláveis.

## Problema
Muitas pessoas não encontram locais confiáveis para descarte adequado, principalmente quando precisam saber quais materiais são aceitos e como chegar ao ponto mais próximo.

## Funcionalidades
- Busca de pontos de coleta por cidade.
- Cadastro de novos pontos com seleção de localização no mapa.
- Geocodificação reversa para preenchimento de endereço.
- Cards com materiais aceitos, modal de detalhes e filtro por material.
- Cálculo de distância e ordenação por proximidade quando há geolocalização do usuário.
- Interface responsiva.

## Arquitetura
Aplicação web simples em camadas:
- **Apresentação:** views Nunjucks em `src/views/` e assets em `public/`.
- **Controle:** rotas e servidor Express em `src/server.js`.
- **Persistência:** SQLite com acesso em `src/database/db.js`.
- **APIs externas:** IBGE para estados/cidades e OpenStreetMap/Nominatim para geocodificação.

Documentação completa do projeto final em [`documentacao.md`](documentacao.md), requisitos em [`leventamento_requisitos.md`](leventamento_requisitos.md) e estrutura do backend em [`estrutura_backend.md`](estrutura_backend.md).

## Stack
Node.js, Express, Nunjucks, SQLite3, HTML5, CSS3 e JavaScript.

## Como rodar
```bash
npm install
npm start
```
Depois acesse `http://localhost:3000/`.

## Aprendizados
Transformar levantamento de requisitos em aplicação completa, do wireframe ao banco de dados, integrando mapas, APIs públicas e busca por proximidade.

## Limitações conhecidas
Sem autenticação de usuários, sem edição/exclusão pela interface e com validação básica de campos, conforme a documentação do projeto.
