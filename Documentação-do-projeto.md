# Documentação do Projeto: Jogo Top-Down com Pygame 

## **1. Visão Geral**
**Tecnologia Utilizada**: Python + Pygame

**Descrição**: Um jogo 2D top-down de ação, envolvendo suspense e tiro

**Objetivo**: Criar um jogo funcional utilizando conceitos e paradigmas de Programação Orientada a Objetos, também aplicando conceitos usuais de jogos de plataforma (combate, progressão de n


***


## **2. Descrição Detalhada do Projeto**
### **ECOS**
Nosso jogo será um top-down de suspense e combate, com controles básicos de movimento e captação de som.
A história do jogo é a seguinte:  Você perdeu sua filha neste local e agora precisa achá-la, monstros estão por toda a parte, alguns aparentes e outros escondidos, em algumas partes o microfone vai ser ativado e monstros vão ser atraídos por som. Em outras partes eles são ativados só pela sua presença, quando eles te atacarem, basta revidar com uma lanterna que será a arma do jogo. Quando você encontrar sua filha, o jogo acaba.


### **2.1 Funcionalidades Principais**
**Jogabilidade:**
Movimentação livre pelo mapa (setas).
Comando de voz ativa monstros ocultos em áreas escuras.
Sistema de combate com lanterna: a luz revela e afasta monstros.
Personagem com vida limitada.
Final do jogo ao encontrar a filha perdida.

**Inimigos:**
Monstros visíveis: ativados ao serem vistos.
Monstros ocultos: ativados por som e só visíveis quando iluminados.
Ataques por presença ou som.

**Mapa:**
5 áreas diferentes conectadas em um único mapa.
Progressão linear (semelhante a fases).

**Extras:**
Áudio planejado (efeitos de monstros).
Sistema de comando de voz com ativação específica.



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
## **3. Etapas de Entrega**

## **4. Requisitos Técnicos**
### **4.1 Dependências técnicas**
```python
pygame==2.6.1 # Renderização e lógica do jogo

```
