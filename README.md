# m7-futebol
exp02&amp;03

# ⚽ Gestor de Clubes e Jogadores

Aplicação web em JavaScript e Supabase para gerir clubes e jogadores de futebol. Permite visualizar clubes e jogadores, com filtros por clube e posição, pesquisa por nome e página de detalhes de cada jogador.

## 🚀 Funcionalidades

- Listagem de clubes com logo, cor do clube e número de jogadores
- Listagem de jogadores com foto, bandeira do país e cor do clube
- Filtro por clube e por posição
- Pesquisa por nome de jogador
- Jogadores agrupados por posição (Guarda-redes, Defesa, Médio, Avançado)
- Estatísticas: total de jogadores, média de idades, mais velho e mais novo
- Página de detalhes ao clicar num jogador

## 🛠️ Tecnologias

- HTML, CSS, JavaScript
- [Supabase](https://supabase.com) (base de dados PostgreSQL)

## 📁 Estrutura

projeto/

├── index.html

├── style.css

├── script.js

├── clube_logos.js

├── logos/

│   ├── fcporto.png

│   ├── realmadrid.png

│   ├── manchesterunited.png

│   ├── barcelona.png

│   ├── benfica.png

│   └── juventus.png

└── fotos/

└── ...

## ⚙️ Configuração

1. Clona o repositório
2. Cria um projecto no [Supabase](https://supabase.com)
3. Cria as tabelas `clube` e `jogador` com as colunas necessárias
4. Substitui o `SUPABASE_URL` e `SUPABASE_KEY` no `script.js` com os teus dados
5. Adiciona as imagens nas pastas `logos/` e `fotos/`
6. Abre o `index.html` com o Live Server no VS Code

## 🗄️ Estrutura da Base de Dados

### Tabela `clube`
| Coluna | Tipo |
|--------|------|
| nomeclube | text |
| pais | text |
| estadio | text |
| idade | integer (capacidade em mil) |

### Tabela `jogador`
| Coluna | Tipo |
|--------|------|
| nomejogador | text |
| nomeclube | text |
| posicao | text |
| pais | text |
| idade | integer |

## 👤 Autor

Afonso Almeida | 14768
