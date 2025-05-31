# Documentação do Projeto: Jogo Top-Down com Pygame 

## **1. Visão Geral**
**Tecnologia Utilizada**: Python + Pygame

**Descrição**: Um jogo 2D top-down de ação envolvendo suspense e tiro, utilizando a biblioteca Pygame.

**Objetivo**: Criar um jogo funcional utilizando conceitos e paradigmas de Programação Orientada a Objetos, também aplicando funcionalidades comuns a jogos de ação e suspense, incluindo movimentação em múltiplas áreas, detecção de som e colisão, IA básica de inimigos, sistema de combate com iluminação (lanterna), gerenciamento de estado do jogador (barra de vida), entre outros. 


***


## **2. Descrição Detalhada do Projeto**
### **ECOS**
Nosso jogo, _Ecos_, será um top-down de suspense e combate com controles básicos de movimento e captação de som.
A história básica do jogo é a seguinte: Em _Ecos_, o jogador assume o papel de um pai que acorda confuso em um local abandonado. Sua filha desapareceu misteriosamente nesse ambiente sombrio, e ele precisa explorá-lo, enfrentando criaturas monstruosas que reagem à luz da lanterna e ao som. O jogador só possui uma lanterna como meio de defesa. Em alguns momentos, o microfone será ativado, e sons reais (produzidos pelo jogador) atrairão inimigos ocultos. O objetivo é encontrar sua filha antes que os monstros o encontrem.


### **2.1 Funcionalidades Principais**
* **Jogabilidade:**

  * Movimentação livre pelo mapa com cenários exploráveis com controle via teclado (WASD).
  * Sistema de colisão com paredes, obstáculos e inimigos.
  * Comando de voz ativa monstros ocultos em áreas específicas.
  * Sistema de combate com lanterna: Ativado por um controle manual (tecla pra ativar/desligar), a luz revela e afasta monstros.
  * HUD com barra de vida e indicador de lanterna. As colisões com inimigos causam perda de vida; morte ao perder toda a vida (tela de Game Over)
  * Objetivo: Vencer o combate indireto, evitando ou repelindo os monstros com a lanterna, enquanto avança e explora pelas áreas.
  * Ao encontrar a filha, é exibida uma cena final e o jogo termina.

* **Inimigos:**

  * Monstros visíveis: ativados ao serem vistos e pela proximidade do jogador. Tem movimentação simples, perseguindo em linha reta.
  * Monstros ocultos: ativados por som e só visíveis quando iluminados. São mais perigosos e fortes, pois se aproximam sorrateiramente.

* **Mapa:**
  * 5 áreas diferentes conectadas em um único mapa, com cenários exploráveis e cada uma com identidade visual própria.
  * Progressão linear (semelhante a fases), com possíveis pequenas bifurcações para explorações.

* **Extras:**
  * Áudio planejado (efeitos de monstros, sons ambientais e sussurros.)
  * Sistema de comando de voz com ativação específica.


### **2.2 Arquitetura do Código**
```
ecos/
├── main.py             
├── jogo.py             
├── jogador.py           
├── monstro.py            
├── voz.py           
├── lanterna.py           
├── mapa.py             
├── interface/
│   ├── geral.py      
│   └── som.py      
│
└── utils/
    ├── config.py        
    └── assets.py    
```
## **3. Etapas de Entrega** ##
**Semanas 1-4 — Criação do Cenário e Estrutura Inicial**
Configuração do ambiente (Python, Pygame).
Estrutura de pastas e arquivos.
Criar o mapa básico: 5 áreas conectadas (cenas estáticas).
Desenhar o cenário simples (paredes, chão, portas).
Exibir o cenário e testar transições entre áreas.

**Semanas 5-8 — Jogador: Movimentação e Controle**
Implementar personagem principal (sprite básico).
Movimentação com teclado (WASD).
Animação simples (andar/parado).
Colisão do jogador com paredes e objetos.
Testes de movimentação dentro do mapa.

**Semanas 9-12 — Monstros: Movimentação, Spawn e IA básica**
Criar monstros visíveis com sprites básicos.
Implementar spawn em pontos fixos nas salas.
Monstros com movimento simples.
Detecção do jogador: monstros perseguem ao ver.
Colisão entre monstros e jogador (dano).

**Semanas 13-16 — Arma: Lanterna**
Criar a lanterna como arma do jogador (incluindo indicador no HUD.)
Controle de ligar/desligar com tecla.
Efeito visual básico (campo de luz limitado).
Interação da lanterna com monstros (afasta ou causa dano).
Testar uso da lanterna em combate.

**Semanas 17-20 — Detecção de Voz e Ativação de Monstros Ocultos**
Implementar sistema simples de detecção de som/comando de voz.
Criar monstros ocultos em salas escuras.
Ativar monstros ocultos com o comando de voz.
Sincronizar ativação com lanterna (monstro aparece ao ser iluminado).
Testes de detecção e ativação.

**Semanas 21-25 — Sistema de Vida, Vitória e Game Over**
Implementar barra ou contador de vida do jogador.
Criar condições de derrota (perder toda a vida).
Criar condição de vitória (encontrar a filha).
Tela de game over e de vitória.
Testes de condições e transições.

**Semanas 26-29 — Interface e Efeitos Sonoros**
Criar menus: início, retornar após game over.
Mostrar informações na tela (vida, lanterna, instruções).
Adicionar sons básicos: passos, monstros, e a voz da filha.
Trabalhar efeitos visuais e sons para atmosfera.

**Semanas 30-32 — Testes Finais e Documentação**
Testes com usuários.
Correção de bugs e ajustes finais.
Finalizar documentação detalhada do projeto.
Preparar entrega e apresentação (comentários, resumo).

## **4. Requisitos Técnicos**
### **4.1 Dependências técnicas**
```python
pygame==2.6.1 # Renderização e lógica do jogo

```