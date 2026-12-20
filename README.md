# Mentoria: o Claude ao lado do mentor, do pré-work ao relatório

O plugin **Mentoria** ajuda quem é mentor em quatro momentos do processo com uma pessoa mentorada: antes de começar, antes de cada encontro, depois de cada encontro e no fechamento. Ele parte do que você já tem (objetivos, pré-work, assessments, transcrições) e o propósito é ampliar a agência da pessoa mentorada, com o mentor decidindo cada passo.

O plugin inclui:

- **pre-work:** cria as perguntas que a pessoa mentorada responde antes do primeiro encontro, prontas para colar no seu formulário;
- **preparar-encontro:** mostra as evidências com a origem, ouve a sua leitura, levanta hipóteses com você e monta perguntas socráticas;
- **sintetizar-encontro:** escreve, a partir da transcrição, a síntese que você envia à pessoa mentorada, com pontos principais, tarefas, perguntas para refletir e material de apoio;
- **relatorio-do-processo:** escreve o relatório do processo inteiro, para a pessoa mentorada, para você ou para um terceiro, e muda o conteúdo conforme o destinatário;
- o conector **Mentoria** (`https://mcp.ronaldoramos.com/mcp`), que dá acesso a cerca de 400 resumos de livros, frameworks e teorias. Na primeira consulta você entra com a sua conta Google. O uso é gratuito.

## Como instalar no Claude Code

```
/plugin marketplace add ramos-ronaldo/plugin-mentoria
/plugin install mentoria@mentoria
```

Depois, rode `/mcp`, escolha **mentoria** e entre com a sua conta Google.

## Como usar

Peça direto o que você precisa, indicando os arquivos. Cada pedido aciona a skill do momento. Quatro exemplos:

1. "Vou ter o terceiro encontro com a Marina. Pode ler o pré-work e as duas transcrições que estão na pasta e me ajudar a preparar?"
2. "Estou preparando o encontro com o Davi e já li tudo. O que me chamou atenção foi a fala sobre a apresentação de março. Quais hipóteses levamos?"
3. "Vou começar uma mentoria com alguém em transição de carreira e tenho 15 minutos. Cria um pré-work para mim."
4. "Faça a síntese do encontro de hoje para eu enviar à Marina." ou "Faça o relatório do processo da Marina."

Na preparação, a skill pergunta quais arquivos pode ler, mostra as evidências, pede a sua leitura antes de propor hipóteses e só busca no acervo depois que você escolhe a hipótese. Nada é guardado entre uma conversa e outra.

## Privacidade

Ao usar qualquer skill, o Claude lê os arquivos que você indicar, e o conteúdo deles faz parte da conversa com o Claude, sob os termos e a política de privacidade da Anthropic. Por padrão, nas respostas a você, as skills escrevem a pessoa mentorada e os colegas citados por iniciais; a síntese e o relatório usam o nome da pessoa quando são escritos para ela. A skill de pré-work lembra, como boa prática, de combinar com a pessoa a gravação e a transcrição dos encontros. O servidor da Mentoria **não recebe esses arquivos**: recebe apenas o texto de cada busca e o identificador do item lido. A skill escreve as buscas de forma genérica, sem nome, empresa ou outro dado que identifique a pessoa. A Mentoria guarda só uma contagem anônima de uso, sem o texto das buscas. Veja a [política de privacidade](https://mcp.ronaldoramos.com/privacidade).

## Solução de problemas

- **O conector não aparece ou pede login de novo:** rode `/mcp`, escolha **mentoria** e entre com o Google outra vez.
- **A skill não é acionada:** peça explicitamente, por exemplo "preparar o encontro", "fazer a síntese", "criar o pré-work" ou "fazer o relatório do processo".
- **A busca diz que atingiu o limite do dia:** o limite é um teto técnico contra abuso. Tente de novo no dia seguinte ou escreva para o suporte.
- **Outros problemas:** [suporte@ronaldoramos.com](mailto:suporte@ronaldoramos.com).

## Suporte

[suporte@ronaldoramos.com](mailto:suporte@ronaldoramos.com) · [Documentação do conector](https://mcp.ronaldoramos.com)

## Licença

MIT. Veja [LICENSE](LICENSE).
