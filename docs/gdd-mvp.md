# Academia de Magia — GDD do MVP no Roblox

## Decisão

Primeiro jogo da Rafaella no Roblox. Faculdade como base profissional; Roblox como renda, diversão e laboratório de produto.

## Promessa em uma frase

Entre na academia, receba sua varinha, aprenda feitiços em aulas rápidas, ganhe pontos, personalize seu estilo mágico e volte para desbloquear novas aulas, capas, varinhas e vassouras.

## Identidade própria

Evitar copiar franquias: nada de nomes, casas, uniformes, feitiços, brasões ou arquitetura reconhecível de escolas mágicas famosas.

Direção possível:
- Academia brasileira/latino-americana de magia luminosa, com jardins, observatório, biblioteca viva e gatos mascotes.
- Ponte com Witch Whiskers: gatos da academia podem ser mascotes colecionáveis.
- Ponte com NeuroCode: feitiços ensinam sequência, padrão e causa/efeito sem parecer prova.
- Paleta: violeta profundo, verde menta mágico, dourado quente, azul-noite e rosa de poção.
- Tom: acolhedor, curioso, sem punição. Errar o feitiço gera faísca engraçada, não vergonha.

Nomes de trabalho para testar depois: Academia Lume, Escola de Magia Lume, Academia das Luzes, Lume Academy.

## Loop principal

1. Jogador entra e recebe varinha inicial.
2. Escolhe cor da faísca e capa básica.
3. Faz aula rápida de 1–3 minutos.
4. Aprende ou pratica um feitiço.
5. Ganha pontos, estrelas e moeda do jogo.
6. Desbloqueia cosmético, nova sala ou próximo feitiço.
7. Volta para completar coleção, evento ou aula diária.

## MVP enxuto

### Mapa
- Pátio de entrada com portal e quadro de aulas.
- Sala de Luz.
- Sala de Levitação.
- Sala das Cores.
- Loja de cosméticos.
- Cantinho dos gatos mascotes.
- Plataforma de voo curta para vassoura básica.

### Três feitiços iniciais
- **Lume:** acende lanternas e revela símbolos escondidos.
- **Flutua:** levita livros, caixas e chaves por alguns segundos.
- **Pinta:** muda a cor de objetos para resolver padrões.

### Três aulas
- Aula 1 — Luz: acender cinco lanternas na sequência mostrada.
- Aula 2 — Levitação: mover três livros para a prateleira certa.
- Aula 3 — Cores: pintar cristais seguindo padrão visual.

### Progressão
- Pontos de magia.
- Nível de aprendiz.
- Estrelas por aula.
- Moeda interna ganha jogando.
- Coleção de varinhas, capas, chapéus, faíscas e mascotes.

### Social leve
- Mostrar feitiço para amigos.
- Foto no pátio.
- Quadro de conquistas sem ranking punitivo.
- Eventos sazonais: Lua Cheia, Festa das Luzes, Halloween dos Gatos.

## Monetização ética

Vender expressão e conforto, não aprendizado básico nem vantagem injusta.

- Varinhas exclusivas cosméticas.
- Capas brilhantes e chapéus.
- Vassouras com trilhas de luz.
- Mascotes gatos e acessórios.
- Servidor privado.
- Passe de temporada com cosméticos e aulas bônus, mantendo o núcleo gratuito completo.

Evitar: caixa surpresa paga para criança, pressão de tempo artificial, pagar para passar de aula, ranking de beleza/popularidade.

## Construção em sprints pequenos

### Sprint 0 — Papel e protótipo
- Nome provisório, paleta, mapa em caixas, fluxo das três aulas.
- Critérios de aceite de cada feitiço.

### Sprint 1 — Varinha que funciona
- Ferramenta varinha, clique/toque, faísca, som, cooldown.
- Um objeto que acende com Lume.

### Sprint 2 — Três aulas jogáveis
- Lanternas, livros levitantes, cristais de cor.
- Pontos e tela de conclusão.

### Sprint 3 — Progressão salva
- DataStore para pontos, nível, feitiços e cosméticos.
- Loja com moeda interna.

### Sprint 4 — Beleza e teste
- Iluminação, partículas, sons, ícones grandes, tutorial visual.
- Teste privado com poucas pessoas: entender sem ajuda, querer repetir, onde trava.

### Sprint 5 — Publicação cuidadosa
- Questionário de maturidade, descrição clara, ícone e miniaturas.
- Monetização só depois de o loop estar divertido sem pagar.

## Métricas de verdade

- Jogador entende a primeira aula sem explicação longa?
- Termina pelo menos uma aula?
- Quer fazer a segunda?
- Volta outro dia?
- Personaliza avatar/varinha?
- Convida amigo ou tira foto?
- Onde abandona?

Se ninguém volta, não adianta adicionar dez salas. Corrige-se o loop primeiro.

## Riscos e cuidados

- Propriedade intelectual: identidade visual e nomes próprios.
- Público infantil: segurança, chat, compras e classificação.
- Escopo: três aulas boas valem mais que vinte salas vazias.
- Energia da criadora: um sprint por vez, com critério de pronto e descanso.
