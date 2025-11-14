# Documentação do Projeto: Jogo Survivors em Python com Pygame

## 1. Visão Geral:

**Tecnologia Utilizada**: Python (3.12.10) + Pygame (2.6.1)   
**Descrição**: Implementação de um jogo utilizando a biblioteca Pygame para renderização gráfica e lógica do jogo.  
**Objetivo**: Criar uma versão funcional e modular do jogo com recursos básicos (controle da personagem, fases) e aberta a melhorias.

***


## 2. Descrição prévia do projeto:
**O que é o jogo?**  
O Survivors é um jogo de fases com aumento gradual de velocidade criado em 2025 por Wemylly Joice Dutra Saraiva, Mariana Sâmara Azevedo Santos e Arthur Vinícius Medeiros. O objetivo é desviar dos obstáculos (que surgem aleatoriamente na tela) até alcançar o próximo estágio e chegar cada vez mais perto da formatura.
### 2.1 Funcionalidades Principais
* Motor do Jogo:  
    - geração de obstáculos (bolinhas de papel, bancos, aves, pedras, etc).
    - movimentação (pular e abaixar)
    - detecção de colisões e fim de fase.
    - aumento gradual da velocidade/dificuldade
    - Comando de voz.  
* Interface Gráfica:  
    - Renderização do grid e obstáculos.  
    - Telas de: início, game over, mapa de fases  
* Extras:
    - Efeitos sonoros (game over, movimentação, mudança de fase, finalização do jogo)  
### 2.2 Arquitetura do Código  
```  
Survivors/  
├── principal.py                # Ponto de entrada (inicialização do Jogo)  
├── fase_1.py                   # Fase 1 do Jogo   
├── fase_2.py                   # Fase 2 do Jogo
|   └── easter_egg.py           # easter egg                   
├── fase_3.py                   # Fase 3 do Jogo  
├── fase_4.py                   # Fase 4 do Jogo
└── ferramentas/                # Ferramentas
    └── constantes.py           # Constantes (cores, tamanhos, sons)
```
## 3. Etapas de Entrega (Cronograma detalhado)  
### Etapa 1: Protótipo Básico (Semana 1-4)  
* Configuração do ambiente (Python 3.12.10, Pygame 2.6.1).  
* Estrutura inicial do projeto (Tela inicial do Jogo e fundo das fases).
* Implementação do grid e renderização básica.
### Etapa 2: Lógica do Jogo (Semana 5-8)  
* Personagens completos (com pelo menos alguma movimentação implementada).
* aumento progressivo da velocidade do background.
* background de todas as fases renderizados.
### Etapa 3: Desenvolvimento das fases (Semana 9-12)
* Geração de osbstáculos na tela 
* colisões e limite de tela
* obstaculos
### Etapa 4: Termino das fases (Semana 13-16) 
* implementação de efeitos sonoros
* Sistema de pontuação
### Etapa 5: Polimento ( semana 17-20)
* implementação de comando de voz 
* telas auxiliares ( fase finalizada, game over, história do jogo, conclusão do jogo)
* música de fundo
* Easter egg
* implementação e renderização das telas auxiliares
### Etapa 6: Testes e Entrega Final (Semana 21-24)
* Testes de usabilidade (feedback dos jogadores).
* Correção de bugs ( ex: falha no comando de voz)
* Documentação final (README.md + comentários no código).
## 4. Requisitos técnicos
### 4.1 Dependências
```
python == 3.12.10
pygame == 2.6.1

```
  
