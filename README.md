# Automação de Desktop com Python e OpenCV

Atividade da aula prática "Um robô que enxerga a tela". O robô localiza o editor de texto na tela, clica nele, escreve um relatório e salva uma captura da tela, com planos B e tecla de emergência (Esc).

## Requisitos

- Python 3.10 ou superior
- VS Code com a extensão Python
- Bloco de Notas (ou outro editor de texto simples)
- Bibliotecas: `pynput`, `mss`, `opencv-python`, `numpy`

## Instalação

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Arquivos

| Arquivo | O que faz |
|---|---|
| `visao.py` | Funções de localização usadas pelos scripts |
| `teste.py` | Confirma a instalação e mostra o fator de escala |
| `01_posicao_fixa.py` | Mostra a falha da coordenada fixa |
| `02_indicacao.py` | Posição indicada com F8 |
| `03_teclado.py` | Clica no alvo antes de digitar |
| `04_referencia.py` | Recorta a imagem de referência |
| `05_localizar.py` | Localiza o alvo com template matching |
| `06_esperar.py` | Espera o alvo com limite de tempo |
| `07_multiescala.py` | Template matching em vários tamanhos |
| `08_alvo_verde.py` | Abre o botão verde de teste |
| `09_localizar_cor.py` | Detecção por cor (HSV) |
| `10_projeto.py` | Projeto final com plano B em cadeia |

## Como executar o projeto final

1. Abra o Bloco de Notas e deixe a barra de título visível.
2. Gere a referência: `python 04_referencia.py`
3. Rode o robô: `python 10_projeto.py`

A `referencia.png` precisa ser recortada em cada computador.

## Plano B em cadeia

1. OpenCV em escala única
2. OpenCV multiescala
3. Indicação manual com F8

A tecla **Esc** interrompe o robô (também dá para usar Ctrl+C no terminal).

## Perguntas de verificação

**1. Por que uma coordenada fixa falha em outro computador?**
Porque a coordenada é da tela, não do alvo. Ela deixa de valer quando mudam a posição da janela, a resolução ou o computador.

**2. Qual limitação da indicação o OpenCV resolve, e qual limitação ele traz?**
Ele dispensa uma pessoa apontando o alvo a cada execução. Em troca, só acha o alvo se ele estiver visível e parecido com a imagem de referência.

**3. O que significa uma similaridade de 0,95? E de 0,40?**
0,95 indica região muito parecida, quase certamente o alvo. 0,40 indica pouca semelhança, provavelmente outra coisa.

**4. Por que clicamos no centro do alvo e não no canto?**
O OpenCV devolve o canto superior esquerdo. O centro fica com certeza dentro do alvo, e o canto pode acertar a borda ou errar.

**5. O texto do robô apareceu dentro do editor de código. O que aconteceu e como evitar?**
O teclado escreve na janela em foco, que era o editor de código. Para evitar, o robô clica no alvo antes de digitar.
