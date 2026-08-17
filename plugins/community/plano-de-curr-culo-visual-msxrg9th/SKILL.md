# Plano de currículo visual

## Intenção

Criar um currículo executivo em HTML, com aparência editorial e pronto para exportação em PDF, usando as referências visuais como direção de composição e o preset MiniMax como sistema visual ativo. O resultado deve comunicar senioridade, clareza e cuidado tipográfico sem parecer um template genérico.

## Direção creative-director

### O que significa um bom design neste currículo

- **Audiência:** recrutadores, hiring managers e líderes que precisam entender escopo, senioridade e impacto em uma leitura rápida.
- **Objetivo de negócio:** aumentar a clareza do posicionamento de Guto como Head of Marketing / CMO e facilitar a decisão de avançar para uma conversa.
- **Sensação de marca:** executivo, internacional, crypto-native, articulado e seguro, sem parecer agressivo ou promocional.
- **Densidade ideal:** alta o suficiente para provar trajetória, baixa o suficiente para permitir escaneamento. Cada página precisa ter uma função editorial própria.
- **Critério de beleza:** hierarquia evidente, ritmo tipográfico consistente, espaço em branco suficiente e um detalhe distintivo que não compete com o conteúdo.

### Direção de estilo consolidada

**Editorial executive cockpit.** A estrutura vem das referências: página A4, duas colunas, retrato no eixo lateral, regras finas e leitura sequencial. O MiniMax entra como acabamento: branco estrutural, Outfit para display, DM Sans para leitura, bordas suaves, controles discretos e azul restrito a sinalização. O currículo não deve reproduzir cards de produto, gradientes ou uma estética de landing page.

### Recursos selecionados e por quê

- **`DESIGN.md`:** fonte de tokens, tipografia, espaçamento, estados e geometria.
- **`brand-spec.md`:** tradução operacional dos tokens em seis papéis OKLCH e regras visuais duráveis.
- **`guto-martino-cv.md`:** fonte factual do conteúdo, sem criação de métricas ou credenciais.
- **`guto-martino-resume.html`:** implementação atual a ser mantida alinhada ao plano.
- **Referências PNG:** evidência de composição editorial e proporção de sidebar, não fonte para copiar a fotografia ou a decoração botânica.
- **Skill frontend-design:** referência de execução HTML, responsividade, estados e acabamento de interface.
- **Skill creative-director:** fluxo de diagnóstico, direção, seleção de recursos e verificação aplicado neste plano.

### Padrões a evitar

- Gradiente hero, glow decorativo ou paleta multicolorida sem função.
- Currículo com aparência de dashboard ou galeria de cards de produto.
- Barras de habilidade, métricas sem fonte, ícones redundantes ou copy genérica.
- Terceira página tratada como depósito de experiência antiga.
- Uso da foto placeholder como se fosse uma fotografia real.

### Decisões de execução

- Página 1 vende posicionamento e prova recente.
- Página 2 demonstra profundidade de distribuição, institucional e liderança de equipe.
- Página 3 mostra amplitude, contexto internacional, projetos e formação, com composição mais respirada.
- Motion só existe na navegação de preview e não aparece na impressão.
- O estado de foco precisa ser mais visível que o estado padrão, sem clarear o texto.
- O HTML permanece sem dependências externas e com texto real para leitura semântica e ATS.

## Referências analisadas

- `Screenshot-2026-08-17-at-17.12.06.png`: currículo de uma página, formato vertical, composição em duas colunas e retrato circular no topo da coluna lateral.
- `Screenshot-2026-08-17-at-17.11.53.png`: carta de apresentação da mesma família visual, útil para confirmar a linguagem editorial e a consistência entre documentos.

### Regras visuais observadas

- Página clara em tom off-white, cercada por um contexto externo escuro com detalhe botânico discreto.
- Coluna lateral estreita, delimitada por uma borda fina, com dados de contato e blocos de apoio.
- Área principal mais ampla, com nome em caixa alta, peso forte e espaçamento generoso entre letras.
- Hierarquia construída com preto, cinza e linhas finas, sem uso de cor saturada como decoração.
- Retrato circular como elemento humano principal, com alinhamento rigoroso ao grid.
- Rótulos em caixa alta e corpo pequeno; textos longos em corpo neutro e confortável para leitura.
- Sensação geral: editorial, profissional, silenciosa e refinada.

## Escopo do primeiro handoff

- Três páginas de currículo em formato A4 vertical, com continuidade visual entre elas.
- Versão responsiva para visualização no navegador, sem rolagem horizontal.
- HTML autocontido, com dados reais quando fornecidos e marcadores `[PENDENTE]` para informações ainda ausentes.
- Estrutura preparada para impressão e exportação em PDF.
- Interações mínimas e úteis: alternância de visualização/ impressão e foco acessível nos links de contato.

## Público e objetivo

- **Público:** recrutadores, hiring managers e lideranças que avaliam candidaturas executivas.
- **Objetivo:** apresentar rapidamente posicionamento profissional, escopo de liderança, trajetória e evidências de impacto.
- **Leitura prioritária:** nome e posicionamento, resumo profissional, experiências recentes, competências e dados de contato.

## Estrutura de conteúdo

### Conteúdo recebido

- **Nome:** Guto Martino
- **Posicionamento:** Head of Marketing / CMO. Crypto-native since 2019.
- **Base:** Rio de Janeiro, Brazil. Remote, open to relocation. Seven years operating from Berlin.
- **Contato:** gutomartino@gmail.com · +55 21 97258 9501
- **Links:** linkedin.com/in/gutomartino · x.com/gutomartino
- **Idioma do conteúdo recebido:** inglês
- **Experiência principal:** Replicats, Astaria, TokenSight, Arkis, Hathor Network e Ethereum Rio
- **Projetos paralelos:** Hermes Agents Brasil e There is an Open Source for That
- **Formação:** FGV Executive MBA, ESPM Rio MA e BA em Communication & Media Studies
- **Idiomas:** português, inglês, alemão, italiano e espanhol
- **Evidências de impacto já disponíveis:** crescimento de waitlist, TVL, usuários de lançamento, capital de teste, orçamento de marketing, integrações, captações e escala de comunidade

O conteúdo factual deve ser preservado e apenas editado para hierarquia, concisão e consistência. Nenhuma métrica adicional será criada.

### Cabeçalho principal

- Nome completo: Guto Martino
- Cargo ou posicionamento-alvo: Head of Marketing / CMO
- Localização e canais principais: Rio de Janeiro, Brazil · Remote · Open to relocation
- Foto profissional circular: placeholder editorial nesta versão; foto real poderá substituir depois

### Coluna lateral

- Contato
- Localização
- Idiomas
- Competências-chave
- Educação e certificações, se forem relevantes para a vaga

### Coluna principal

- Perfil executivo de 3 a 5 linhas
- Experiência profissional em ordem cronológica reversa
- Para cada posição: empresa, cargo, período, localização e 3 a 5 realizações verificáveis
- Formação complementar ou projetos selecionados, se ajudarem o posicionamento

### Fechamento

- Links internos para LinkedIn, portfólio ou projetos relevantes
- Sem seção de carta de apresentação dentro do currículo
- A carta de apresentação da segunda referência fica como possível extensão futura, não como parte do primeiro arquivo

## Sistema visual ativo: MiniMax

O MiniMax será a fonte de verdade para tokens, tipografia, estados e componentes. As referências continuam valendo para a arquitetura editorial, não para substituir o sistema visual.

- **Fundo:** branco estrutural, com superfícies quase brancas para separar áreas sem criar ruído.
- **Texto:** `--fg` e `--fg-2` para leitura e títulos; `--muted` e `--meta` para metadados.
- **Acento:** `--accent` azul MiniMax, usado com parcimônia em links, foco e um único elemento de destaque. Não usar azul como preenchimento de toda a página.
- **Bordas:** `--border` e `--border-soft`, preferindo divisórias finas em vez de sombras pesadas.
- **Tipografia de display:** `--font-display`, com Outfit para nome e títulos.
- **Tipografia de leitura:** `--font-body`, com DM Sans para corpo, navegação, labels e dados de contato.
- **Monospace:** `--font-mono` apenas para datas, tags ou metadados quando melhorar a escaneabilidade.
- **Geometria:** cantos de 8px para controles e 13px para painéis; evitar reproduzir literalmente os cards de produto de 20px a 24px quando isso prejudicar o caráter editorial do currículo.
- **Escala:** nome dominante, títulos de seção compactos, corpo de leitura confortável e espaçamento consistente no grid de 8px.
- **Fontes externas:** proibidas. A implementação final deve usar fontes locais ou fallback coerente, sem Google Fonts ou outros CDNs.

## Regras de composição

- Grid fixo de duas colunas em A4: lateral aproximadamente 28% e conteúdo aproximadamente 72%.
- Margens internas generosas para evitar aparência comprimida.
- Cada seção deve ter um identificador `data-od-id` para revisão posterior.
- Nenhum texto será inventado para preencher espaço.
- Evitar barras de proficiência, gráficos decorativos, métricas sem fonte e ícones excessivos.
- O currículo deve continuar legível em preto e branco, mesmo com o azul de ação do MiniMax.
- O azul deve aparecer no máximo em dois focos visíveis por tela: um elemento de identificação e os links/controle de ação.
- O resultado não deve usar gradientes decorativos, barras de proficiência, cards arredondados com borda lateral colorida ou ícones ao lado de todos os títulos.

## Dados que ainda precisam ser fornecidos

- `[DECISÃO]` Confirmar se o currículo final será somente em inglês, como o conteúdo recebido, ou se também deve haver uma versão em português.
- `[DECISÃO]` Confirmar se o alvo principal é Head of Marketing / CMO ou se deve enfatizar liderança LATAM, Country Manager e expansão de mercado.
- `[CONFIRMADO]` Incluir foto profissional circular.
- `[CONFIRMADO]` Usar três páginas, com mais respiro e separação clara entre experiência recente e trajetória anterior.
- `[RESOLVIDO]` Usar placeholder editorial para a foto nesta primeira versão.

## Critérios de aceitação

- O currículo deve ser entendível em uma varredura de 10 segundos.
- A posição desejada deve ficar evidente sem depender da leitura completa.
- O nome, cargo-alvo e contato devem ter a maior prioridade visual.
- A primeira página deve concentrar posicionamento, resumo, competências e as experiências mais relevantes.
- A segunda página deve acomodar a continuidade da experiência principal e os projetos com maior valor estratégico.
- A terceira página deve acomodar experiência anterior, educação, idiomas e reconhecimento sem parecer apêndice.
- Não pode haver texto cortado, colisões, viúvas problemáticas ou páginas vazias na impressão.
- Os links devem ser acessíveis e visualmente distintos sem quebrar a estética limpa do MiniMax.
- O conteúdo deve usar somente informações fornecidas ou marcadas como `[PENDENTE]`.
- O arquivo final deve ser autocontido e não depender de fontes externas.

## Riscos e decisões abertas

- **Densidade:** três páginas resolvem a tensão entre o volume de evidências e a legibilidade, mas exigem uma divisão editorial cuidadosa para que a terceira página não pareça sobras.
- **Fotografia:** o placeholder editorial ocupa o espaço previsto sem fingir ser uma foto real. O HTML deve manter texto semântico e ordem de leitura adequada para ATS.
- **Atmosfera botânica:** continua opcional e não deve entrar no PDF principal se comprometer a leitura ou a compatibilidade com ATS.
- **Conflito de direção:** o preset MiniMax é mais arredondado e colorido que as referências. A solução deve usar a tipografia e os tokens do preset, mas manter uma composição editorial mais contida, adequada a um currículo executivo.
- **ATS:** o design editorial deve manter texto real no HTML, ordem semântica de leitura e hierarquia simples.

## Próximo passo

O plano agora está definido para inglês, posicionamento Head of Marketing / CMO, três páginas e placeholder editorial no lugar da foto. O currículo HTML foi gerado em `guto-martino-resume.html` a partir deste documento e de `guto-martino-cv.md`. A foto real pode substituir o placeholder em uma próxima revisão.

## Status da implementação

- `[CONCLUÍDO]` Estrutura A4 de três páginas, com navegação de visualização e impressão em PDF.
- `[CONCLUÍDO]` Conteúdo factual do currículo incorporado sem métricas adicionais.
- `[CONCLUÍDO]` Placeholder editorial de foto incluído e explicitamente identificado.
- `[CONCLUÍDO]` MiniMax aplicado com branco estrutural, Outfit, DM Sans, bordas finas e azul de ação contido.
- `[CONCLUÍDO]` `DESIGN.md` formalizado como fonte visual em `brand-spec.md`.
- `[NOTA]` A exportação automática de imagem não produziu um arquivo visual neste runtime. A validação entregue foi estática, com checagem de estrutura, conteúdo, links, impressão e fontes externas.

## Provenance

Formalized by Open Design from candidate 1e21b29e-622a-4bf8-a36f-5f489d147a0d.
