# Appai Design System

Fonte: um arquivo Figma, **"DS Appai — 2026 owner.fig"** (montado somente para leitura e explorado via `/README.md`, `/METADATA.md`, `index.jsx` de cada frame e `fig_materialize`). Não foram anexados codebase de produção, apresentações ou outros links. Tudo aqui vem desse arquivo e dos 16 arquivos `.ttf` da Roboto enviados diretamente pelo usuário.

A Appai é uma plataforma brasileira de benefícios e bem-estar (o texto das fundações está em português: "As cores primitivas representam os valores base do sistema de cores da **APPAI**"). O produto organiza os benefícios em cinco "pilares": **Saúde**, **Educação**, **Lazer**, **Social** e **PPP**, que ganham uma família de cores própria (veja Cores abaixo). O arquivo Figma é **apenas uma biblioteca de fundações e componentes**: 8 frames de fundações (Tipografia, Cores primitivas, Cores semânticas, Espaçamento, Raio, Sombra, Grids, Foco), cerca de 26 páginas de componentes (Buttons, Checkbox, Dropdown, Header, Footer, Modal etc.) e uma página extensa de referência de ícones. Ele **não contém telas reais de app ou site**, por isso este design system não tem UI kit. Veja "O que não está aqui" abaixo.

## O que está aqui

- `styles.css`: folha de estilo raiz, faz `@import` de todo o resto. Basta linkar este arquivo.
- `tokens/fonts.css`: `@font-face` dos arquivos Roboto / Roboto Condensed enviados, mais um `@import` do Google Fonts para Inter e DM Sans (não enviadas; veja a observação em Fontes).
- `tokens/fig-tokens.css`: as 325 Figma Variables (cores, espaçamento, raio, gaps, padding, tamanhos tipográficos), geradas a partir das 8 coleções de tokens do arquivo. Inclui escopo de tema escuro (`[data-theme="dark"]`) e escala tipográfica mobile (`[data-mode="mobile"]`).
- `tokens/fig-typography.css`: vazio. O arquivo não define text styles nomeados no Figma; a escala tipográfica existe só como variáveis de tamanho e peso, já cobertas acima.
- `components/`: 72 famílias de componentes do arquivo, em pares `<Nome>.jsx` + `<Nome>.d.ts` (lista abaixo). `components/rating/Icones.jsx` é o ícone de avaliação "estrela-desejo", com 85 variantes.
- `assets/logo-mark.svg`: o símbolo abstrato "Union" usado no círculo do header/footer das fundações.
- `assets/appai-logo.svg`, `assets/appai-logo-simplificada.svg`, `assets/appai-logo-40anos.png`: as três versões reais do logo enviadas pelo usuário (não vêm do Figma): logo completa (wordmark "appai" + triângulo), logo simplificada e logo comemorativa de 40 anos ("40 anos ❤ appai — Portal do Associado"). As três estão liberadas para uso em todo o design system.
- `assets/icons/`: o conjunto de ícones SVG enviado pelo usuário, organizado por categoria.
- `assets/fonts/`: os 16 arquivos `.ttf` da Roboto enviados.
- `guidelines/`: cards de fundações (cores, tipografia, espaçamento, raio, sombras, logo) exibidos na aba Design System.
- `thumbnail.html`: miniatura do projeto na página inicial.

## Componentes

Buttons, ButtonsLink, IconButtons, Links, Cards, BadgesItems, BadgesHero, BadgeDot, Checkbox, RadioButton, Switch, Textarea, InputText, Dropdown, Divider, Tabs, Tooltip, Accordion, Alerts, Breadcrumb, Pagination, Header, Footer, Modal, OptionsMenuDesktop, OptionsTabbar, MenuDropdown, Select, Label, Label2, CheckboxBase, RadioBase, SwitchBase, InternLabel, TextHelper, TextHelper2, CharacterCounter, DropdownBase, DropdownListBase, TabBase, PaginationBase, BreadcrumbItens, FooterFooterBase, Logos, IconLabelLinkText. Também há componentes de ícone com a geometria exata, trazidos como dependências dos componentes: ActionHome, ActionLock, ActionInfo, ActionFavoriteBorder, ActionCalendarMonth, ActionMenuRounded, ActionResize, AlertError, NavigationChevronLeft, NavigationChevronRight, NavigationArrowBack, NavigationArrowForward, NavigationClose, NavigationHome, HardwareKeyboardArrowLeft, HardwareKeyboardArrowRight, HardwareKeyboardArrowDown, CommunicationPhone, CommunicationLocationOn, ImageRemoveRedEye, SocialUser, SocialFacebook, SocialNstagram (Instagram, nome da camada original), SocialYoutube, SocialLinkedin, SocialTiktokLogoBlock. `components/rating/Icones` é a estrela de avaliação com 85 estados. `components/icons/Icon.jsx` envolve o conjunto de SVGs enviado.

Os nomes dos componentes e das props seguem os nomes das camadas no Figma e permanecem em inglês, para manter a correspondência com o arquivo.

### Adições intencionais
- `Icon` (`components/icons/Icon.jsx`): wrapper para o conjunto de SVGs enviado, para usar qualquer glifo pelo nome (`<Icon category="Action" name="settings" />`).

Nenhum outro componente foi inventado. Todos correspondem a uma família nomeada ou a um ícone instanciado no arquivo.

Sobre a contagem: a seção "Component families" do `/METADATA.md` agrupa os componentes em 49 conjuntos nomeados (alguns nomes, como `_Label` e `Footer`, cobrem dois conjuntos cada). Os 49 estão construídos, diretamente ou como dependência do componente pai. Uma varredura automática do arquivo aponta 136 "famílias". A diferença vem de dois fatores: as categorias da biblioteca de ~2139 ícones (Action, Alert, AV, Communication, Content, Editor, File, Hardware, Image, Maps, Navigation, Notification, Places, Social, Toggle) e cópias locais da mesma peça repetidas em várias páginas com nomes genéricos (cada página traz sua própria cópia de `header/`, `Label*/` e `Logo*/`, com o mesmo desenho, mais de 20 vezes). Ambos já estão cobertos pelos componentes construídos.

Também foram construídos `Components` (de `_Components`, 6 variantes) e `Component1` (de `Component 1`, 14 variantes): conjuntos com nomes genéricos e sem instâncias visíveis nos frames lidos, materializados por serem conjuntos de componentes reais do arquivo.

## Fontes

- **Roboto Condensed**: a fonte dominante do kit (quase todos os títulos e a maior parte do texto de interface). Foram enviados apenas os pesos Regular e Bold. O peso mais usado no kit (**Medium/500**, 721 usos) e o SemiBold (600, 120 usos) não têm arquivo correspondente e aparecem no peso disponível mais próximo até que os arquivos sejam enviados. **Envie `Roboto Condensed Medium` e `Roboto Condensed SemiBold`, se tiver.**
- **Roboto** (normal): totalmente coberta pelo envio (Thin a Black, com itálicos). Pouco usada no kit (2 ocorrências).
- **Inter**: a segunda fonte mais usada (labels, texto corrido, cabeçalhos das páginas de fundação). Não estava entre os arquivos enviados e é carregada do Google Fonts. É a fonte real, só não está hospedada no projeto.
- **DM Sans**: usada em 4 lugares, carregada do Google Fonts pelo mesmo motivo.
- Archivo, Noto Sans, IBM Plex Mono, IBM Plex Sans e Segoe UI Symbol aparecem de 1 a 4 vezes no arquivo (provavelmente camadas avulsas). Não viraram tokens; componentes que as referenciam caem para a sans-serif do sistema.

## FUNDAMENTOS DE CONTEÚDO

Todo o texto das páginas de fundação está em **português do Brasil**, em registro simples e instrutivo: frases curtas e declarativas que explicam por que cada camada de tokens existe, seguidas de regras em tópicos marcados com 📌 ("Cores primitivas não devem ser usadas diretamente em componentes ou layouts"). É a voz de documentação interna: objetiva, prescritiva e voltada ao time que mantém o sistema, não ao usuário final. Emoji não é usado como decoração. O 📌 e alguns emoji representativos (🎨, 🆎) aparecem só como ícones literais de um conceito (cor, tipografia). O texto de exemplo dos componentes (botões, cards, alertas) é em português ("Inscrever-se", "Título notificação!", endereços como "Sede da Appai - Centro, Rio de Janeiro"), coerente com um público brasileiro. Como quase não há texto de marketing no arquivo, não existe um padrão definido de primeira ou segunda pessoa; só labels de componentes e documentação interna.

## FUNDAMENTOS VISUAIS

- **Cor**: um laranja quente e saturado (`--brand-primary-500`, `rgb(220,100,19)`) é o único acento. Uma secundária ardósia fria (`--brand-secondary-*`) e uma escala neutra suave de off-white e cinza (`--neutral-*`, ancorada em `rgb(251,251,250)` e `rgb(238,240,242)`) sustentam a interface. As cores semânticas (erro, atenção, sucesso, informação) são sóbrias, não neon. Um **sistema de 5 cores dos pilares** (Saúde = verde, Educação = amarelo, Lazer = azul, Social = vermelho-alaranjado, PPP = violeta) serve só para identificar as categorias de benefício e nunca é usado em interface genérica.
- **Tipografia**: duas famílias, divididas por função. **Roboto Condensed Semibold** em todos os títulos (escala de 64 a 20px, line-height justo de 125%, letter-spacing 0). **Inter** para textos e labels de interface e **Roboto Condensed Regular/Medium** para texto corrido, em 20/18/16/14/12px nos pesos Regular, Medium e Semibold.
- **Espaçamento**: escala de gap e padding de 4/8/12/16/20/24/32/64/72/80px (tokens `--gap-xxs`…`--gap-xxxl`, `--padding-xs`…`--padding-xxll`). Não é um grid de 8px estrito; alguns valores (20, 12) ficam fora dele de propósito.
- **Raio**: pequeno e consistente: 4/8/16/20/24px (xs a xl), mais `999px` (pill) para botões, badges e o círculo do logo. Elementos interativos não têm cantos retos (0px).
- **Sombras**: muito suaves e de baixo contraste. A elevação de card é `0px 1px 4px rgba(0,0,0,0.05)`. O círculo do logo usa uma sombra composta (anel fino, brilho interno e duas sombras quase invisíveis em `rgba(102,112,133,0.04–0.1)`). Nada pesado ou direcional; as sombras são ambientes.
- **Bordas**: bordas finas (1px) em neutral-200/300 são o separador padrão. Os cards de cabeçalho das páginas de fundação têm uma **borda superior de 12px** em laranja e 1px laranja nos outros três lados.
- **Fundos**: apenas preenchimentos chapados. Nenhum gradiente, foto, ilustração, textura ou padrão nos componentes. O único gradiente do arquivo é um leve branco→neutral-200 dentro do círculo de 32px do logo.
- **Animação e estados**: o arquivo define estados discretos por variante (default, hover, focus, pressed, disabled, error), sem especificação de movimento ou easing. Trate hover e press como trocas instantâneas de estado (cor ou borda), a menos que você opte por adicionar easing.
- **Hover e press**: o hover em geral desce um tom na escala (ex.: brand-primary-500→600) e o pressed desce mais um (600→700). O desabilitado usa preenchimentos e textos neutros de baixo contraste, não opacidade.
- **Transparência e blur**: mínimos. Só as camadas de sombra e um token `rgba` "purple-11" de estado desabilitado usam transparência. Não há blur nem backdrop-filter no arquivo.
- **Cards**: fundo branco, raio de 8px, sombra fina (`rgba(0,0,0,0.05)`), sem borda e sem faixa lateral de destaque.
- **Raios, em uma linha**: 4 · 8 · 16 · 20 · 24 · 999 (pill).

## ICONOGRAFIA

O conjunto de ícones do arquivo segue as categorias dos **Material Icons** clássicos do Google (Action, Alert, AV, Communication, Content, Editor, File, Hardware, Image, Maps, Navigation, Notification, Places, Social, Toggle) e usa os mesmos nomes de glifo (`home`, `chevron_right`, `keyboard_arrow_left`, `account_balance`…). São cerca de 2139 glifos, todos monocromáticos. O usuário enviou os SVGs reais desse conjunto por categoria: `assets/icons/Action/`, `Alert/`, `Av/`, `Communication/`, `Content/`, `Device/`, `Editor/`, `File/`, `Hardware/`, `Home/`, `Navigation/`, `Image/`, `Notification/`, `Maps/`, `Places/`, `Search/`, `Social/`, `Toggle/`. Eles estão no projeto sem alteração, acessíveis por `components/icons/Icon.jsx` (`<Icon category="Action" name="settings" />`) e exibidos no card "Conjunto de ícones (categorias enviadas)". Esses arquivos usam `fill="black"` fixo em vez de `currentColor`, então hoje renderizam só em preto; mudar a cor exigiria editar o fill de cada SVG, o que ainda não foi feito. Os ícones usados dentro dos componentes têm versões próprias com geometria exata (lista acima). Emoji aparece só duas vezes, como representação literal nos cabeçalhos das fundações (🎨 nas páginas de cor, 🆎 na de tipografia), nunca como decoração de interface.

## Princípios de design da fonte

- Cores primitivas são de uso interno; componentes e layouts devem consumir tokens semânticos, não primitivos.
- Tokens semânticos são "o contrato entre design e desenvolvimento"; qualquer mudança visual acontece no nível primitivo.
- Toda tipografia deve consumir tokens tipográficos, nunca valores fixos de tamanho, peso ou line-height.

## O que não está aqui (e por quê)

- **Não há UI kit nem telas de produto.** O arquivo Figma contém só fundações e páginas da biblioteca de componentes (confirmado: `/page`, `/page2` e `/page3` são páginas divisórias vazias, sem frames). Não há home, tela de app ou dashboard para recriar. Se você tiver outro arquivo Figma ou codebase com telas reais da Appai, anexe-o e este design system pode ganhar um UI kit.

## Correções aplicadas na importação

Os componentes materializados vieram com alguns artefatos da exportação do Figma, corrigidos manualmente. Todas as correções são de layout e geometria; nenhum valor de token, cor, tamanho tipográfico ou espaçamento do arquivo foi alterado.

- **Slots de ícone** (~490 em Buttons, ButtonsLink, Links, IconButtons, Alerts, Badges, Tabs, Accordion, Inputs, Select, Footer, Header, Cards, Labels): os glifos têm 24×24, mas os slots exportados tinham 12–20px de largura com `height:auto`, então os ícones saíam da caixa e pareciam desalinhados em relação ao texto. Agora os slots são caixas fixas que centralizam o glifo, e glifos reduzidos usam `transform-origin:center` em vez de `0 0`.
- **Setas laterais** (Breadcrumb, `_Breadcrumb_Itens`, linhas de contato do Footer): os frames originais têm glifos ←/→ em slots que o design não exibe, mas que a exportação deixou visíveis, sobrepostos aos textos. Agora ficam atrás da prop `showArrows` (padrão `false`); use `true` para voltar ao frame original.
- **Tamanhos fixos de instância**: ~100 slots de componentes aninhados e vários contêineres de texto estavam travados no tamanho medido da instância no Figma (ex.: uma célula de 20px com um grupo "…" de 48px, uma célula de 98px com "Breadcrumb link", texto de alerta de 256px empurrando o ícone de fechar para fora da caixa, um wrapper de 68px cortando o link do alerta). Agora eles se ajustam ao conteúdo, e a linha longa de local no card é truncada com reticências em vez de vazar.
- **Dois tamanhos tipográficos vazados**: o label do badge md e o da tabbar vieram em `56px`, contra `14px` nos 35 labels irmãos. Corrigidos para 14.
- **Últimas instâncias não substituíveis**: a última célula de página do `Pagination` era fixa; agora é `icon5`, como `icon1`–`icon4`. O `IconLabelLinkText` renderiza `\n` como quebra de linha (`white-space: pre-line`), então os dois telefones do rodapé aparecem empilhados como no design.

Se alguma dessas mudanças não for desejada, cada uma é uma edição isolada e reversível. Basta indicar o componente para voltar à exportação original.

## SKILL.md
Veja `SKILL.md` na raiz do projeto: um wrapper de skill compatível com o Claude Code.
