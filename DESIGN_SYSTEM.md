# Bob Lost UI Showcase — padrão visual global

## Regra de aceitação

Todas as páginas, subpáginas, abas, menus, modais, painéis, editores, estados vazios, telas de carregamento e configurações devem reproduzir o mesmo frontend de referência fornecido pelo proprietário. As referências são o alvo visual, não inspiração.

Não aprovar uma tela apenas por compartilhar cores ou estilo. A composição, hierarquia, proporções, alinhamentos, espaçamentos, tipografia, materiais, iluminação, bordas, sombras, ícones e estados dos controles devem corresponder às referências.

## Escopo

- Login e autenticação.
- Inicialização e carregamento.
- Dashboard e Deck / Chat.
- Início, Cenas, Overlays e Áudio.
- CLIPS e MOD CENTER.
- Conexões.
- Ajustes / Stinger.
- Relatórios de problemas e Central de suporte.
- Todas as subpáginas e estados responsivos dessas áreas.

## Componentes globais

1. Um único sistema de tokens visuais e superfícies compartilhadas.
2. Botões, seletores, campos, abas e controles clicáveis com acabamento físico coerente com as teclas do Deck.
3. Estados hover, foco, pressionado, selecionado, desabilitado e carregando consistentes.
4. O botão Clipar é uma ação momentânea: dispara a ação correspondente e nunca permanece selecionado.
5. Nenhuma página pode introduzir paleta, linguagem de componentes ou navegação visual concorrente.

## Layout responsivo

- Preservar a composição de referência em retrato e paisagem.
- Redimensionar proporcionalmente o conjunto da página para caber na viewport, sem rolagem interna ou externa nas telas que foram definidas como canvas integral.
- Não cortar, ocultar ou sobrepor conteúdo para simular ausência de rolagem.
- Validar em viewport móvel real, incluindo mudanças de orientação.

## Integridade funcional

- Não apresentar dados fictícios, integrações simuladas ou ações sem implementação como funcionalidades reais.
- Preservar o comportamento existente que esteja funcional.
- Não conectar este projeto ao Bob Lost Studio de produção; este repositório é independente.
- Mudanças devem ser verificadas antes de serem consideradas concluídas.

## Critério de conclusão por tela

Uma tela só é aceita quando sua estrutura e aparência foram comparadas com a referência, todos os controles têm comportamento definido, não há overflow/cortes em viewport alvo e não foram introduzidos estilos locais que contrariem o sistema global.
