# Operação do projeto

Use esta pasta para documentar como preparar e usar os ambientes do projeto. Consulte o [roteiro de ambientes e testes](roteiro.md) para decidir quais capacidades o projeto precisa e como verificar cada uma. A equipe escolhe as ferramentas e organiza as instruções, as configurações e os scripts de operação conforme as necessidades do projeto.

Mantenha o código da aplicação no local adotado pelo projeto. Em projetos novos que precisem definir um diretório para esse código, prefira `src/`. Use `fontes/` ou outro caminho quando essa for a convenção adotada pela equipe.

Mantenha o padrão `.env*` no `.gitignore` da raiz para excluir do Git arquivos locais como `.env` e `.env.local`. Documente quais configurações são necessárias e como obtê-las pelo processo da equipe. Mantenha credenciais, tokens e valores sensíveis fora dos arquivos versionados.
