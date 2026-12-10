# Changelog

As alterações publicadas do RizakH Addons serão registradas neste arquivo.

## [1.0.49] - 2026-12-10

- Atualização do script a partir da fonte 1.0.49 fornecida pelo autor.

## [1.0.47] - 2026-12-03

### Opção -teste

- Intervalos entre ações aumentados para 350 a 600 ms e espera de seleção ampliada para 8 segundos.
- A venda automática completa continua sem validação: o jogo bloqueou o clique em Vender tudo em teste anterior.

## [1.0.46] - 2026-12-01

### Opção -teste

- Valores de peso mais compactos e intervalos de 200 a 400 ms entre as ações.
- Pausa o Hunt durante o processo e restaura seu estado anterior; tenta novamente até três vezes em falhas recuperáveis.
- Após uma venda confirmada, mantém a opção habilitada.
- A venda automática completa ainda não foi validada: o jogo bloqueou o clique em Vender tudo no teste real.

## [1.0.45] - 2026-12-01

### Opção -teste

- Permite iniciar com 50%, 70% ou 90% do peso.
- Pausa o Autopilot antes da loja e tenta retomá-lo após a venda, quando ele estava ligado.
- Usa a escolha de venda do próprio jogo e aguarda a redução do peso antes de fechar a loja.

## [1.0.44] - 2026-11-29

### Auto Sell

- Ativação protegida por senha; a atualização desliga a opção até ser ativada novamente.

## [1.0.43] - 2026-11-29

### Auto Sell

- Intervalo mínimo de 100 ms entre as ações, aguardando o jogo apresentar a etapa seguinte.

## [1.0.42] - 2026-11-29

### Auto Sell

- Nova opção em Caça, desligada por padrão, para usar a Loja de Bolso no atalho 9 e vender itens elegíveis ao atingir 90% de peso.
- A automação interrompe a sequência diante de uma interação manual, seleção inesperada ou etapa não reconhecida.

## [1.0.41] - 2026-11-25

### HP do alvo

- Barra de HP flutuante sem caixa de fundo, com nome, valores e percentual em uma linha.
- A barra pode ser arrastada e redimensionada, com posição e tamanho salvos no navegador.

## [1.0.40] - 2026-11-25

### Chat

- Oculta as linhas padrão de EXP de monstros enquanto EXP no chat ou Chaos no chat estiver habilitado.
- Preserva avisos de sistema, mensagens de missão e mensagens do próprio addon.

## [1.0.39] - 2026-11-25

### Interface e combate

- Janelas destacadas podem ser redimensionadas pelas bordas e cantos.
- Opção para mostrar no chat local os ganhos de EXP de base e classe, agrupados por segundo.
- Opção para mostrar uma barra e os dados de HP do alvo recebidos do jogo; HP desconhecido é indicado como indisponível.

## [1.0.38] - 2026-11-21

### Monstros do mapa

- Separa abates da sessão atual e o total acumulado, inclusive por espécie.
- Adiciona opção para reiniciar apenas a sessão sem apagar o total do mapa.
- Mantém MVPs e chefes no topo da lista.

## [1.0.37] - 2026-11-21

### Interface

- A bolinha do addon minimizado tem borda mais visível e pode ser arrastada para outra posição.
- A posição é salva, e um arraste não abre o painel acidentalmente.

## [1.0.36] - 2026-11-21

### Atualização e distribuição

- Verifica a versão também ao reabrir o painel ou restaurar painéis destacados.
- Ao detectar uma versão antiga ou falha de verificação na reabertura, recarrega a página e mostra o aviso de bloqueio antes de iniciar o addon.
- Limita os avisos de estilo gerados pela ofuscação no editor, mantendo as demais verificações.
- Corrige a versão exibida no painel.

## [1.0.35] - 2026-11-21

### Atualização obrigatória

- Antes de iniciar, o addon verifica a versão publicada no repositório.
- Quando há versão mais recente, o addon fica bloqueado e oferece o link de instalação.
- Se a versão não puder ser verificada, o aviso permite tentar novamente.

## [1.0.34] - 2026-11-21

### Monstros e privacidade

- Mostra o tempo da sessão no mapa junto das taxas de abates.
- Usa valores neutros e detecção automática de taxas para novas instalações, sem incluir ajustes pessoais na distribuição.

## [1.0.33] - 2026-11-21

### Taxas de EXP e drops

- Mostra os bônus atuais de EXP base e classe quando o jogo disponibiliza os detalhes, preservando os ganhos reais já recebidos.
- A previsão de drops aceita taxa total com casas decimais e oferece leitura automática dos bônus informados pelo jogo, com valor manual de reserva.
- A taxa total pode ser ajustada manualmente, sem somar novamente a taxa base.

## [1.0.32] - 2026-11-21

### Previsão de drops

- A estimativa de Frio dos Mortos e Sonho Angelical permite informar o bônus total de drop e limita a chance de cada abate a 100%.
- A taxa por hora usa as quantidades da sessão ativa do Analisador de Farm, com identificação adicional por ID para Frio dos Mortos e nomes alternativos.
- A interface distingue a estimativa pelos abates registrados do ritmo de itens coletados no Analisador.

## [1.0.31] - 2026-11-20

### Publicação inicial

- Primeira distribuição do addon neste repositório.
- Instalador para Tampermonkey e instruções de instalação no README.
- Verificação de atualizações pelo Tampermonkey e aviso no jogo para novas releases.
- Distribuição ofuscada para compartilhamento.

Esta publicação registra a versão existente; não representa uma lista completa de alterações anteriores ao repositório.

[1.0.31]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.31

[1.0.32]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.32

[1.0.33]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.33

[1.0.34]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.34

[1.0.35]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.35

[1.0.36]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.36

[1.0.37]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.37

[1.0.38]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.38

[1.0.39]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.39

[1.0.40]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.40

[1.0.41]: https://github.com/Rizakhh/yggaddons/releases/tag/v1.0.41
