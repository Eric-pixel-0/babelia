# 🏛️ Biblioteca de Babel

**Um templo de pedra infinito em 3D, no navegador, onde tudo o que pode ser escrito já está em algum tablete.**

### [▶ Entrar na biblioteca](https://eric-pixel-0.github.io/babelia/)

<img width="963" height="604" alt="Interior da Biblioteca de Babel" src="https://github.com/user-attachments/assets/e712c505-3a82-480b-92ed-ea4c709f3134" />

Inspirada no conto *A Biblioteca de Babel*, de Jorge Luis Borges. Em vez de livros, as estantes guardam tabletes de argila. Cada um contém cerca de 50 MB, que podem ser lidos como texto, imagem, som, vídeo, modelo 3D, código, partitura, planilha, molécula e mais.

Sua foto favorita, uma música que ninguém compôs e este README já estão lá. Falta achar.

## O que dá para fazer

- **Ler** qualquer tablete, com três interpretadores prontos ou um que você mesmo monta.
- **Pesquisar** um texto ou arquivo e descobrir em que tablete ele está. Nada sai do seu aparelho.
- **Compartilhar** um achado por link, guardar marcadores e abrir o tablete do dia, igual para todo mundo.
- **Explorar** salas raras, como o Observatório, com um telescópio para ver o Sol, os planetas e as luas.
- **Mudar o mundo:** hora do dia, clima, nuvens, auroras, eclipses e fogos de artifício.
- **Descer ao nível zero**, onde a atmosfera invade as salas: mares, deserto, espelho de sal, grama alta, floresta, montanhas nevadas, nuvens ou espaço. Dá para nadar, voar e escalar.
- **Ligar o modo de ação** e enfrentar aliens com uma besta.
- **Só assistir:** no passeio automático, o personagem caminha sozinho e a câmera o filma como no cinema.

Interface em português, inglês, espanhol, francês, italiano e alemão.

## Controles

| Ação | Computador | Celular |
| --- | --- | --- |
| Andar | `W` `A` `S` `D` ou setas | Um dedo |
| Girar a câmera | Arrastar, ou `Q` e `E` | Dois dedos |
| Zoom e 1ª pessoa | Roda do mouse | Pinça |
| Pegar um tablete | Clicar nele, ou `F` para o mais próximo | Tocar nele |
| Pular ou subir | Espaço | Botão na tela |

Os controles do modo de ação aparecem na aba **Modos**.

## Como funciona

Os tabletes não ficam armazenados: cada um é calculado na hora, a partir do endereço.

Uma permutação reversível liga cada endereço a um conteúdo do mesmo tamanho (50.331.648 bytes). Como todos os passos podem ser desfeitos:

- o mesmo endereço sempre mostra o mesmo conteúdo;
- todo conteúdo possível desse tamanho existe em exatamente um lugar;
- a pesquisa faz a conta ao contrário e chega direto ao endereço, sem procurar.

Um **interpretador** é a regra que transforma esses bytes em algo para ver, ler ou ouvir. Na leitura **Crua**, você vê os bytes diretamente.

O motor 3D é WebGL2 puro, sem bibliotecas externas. A música e os sons ambientes são sintetizados na hora.

## Usar sem internet

Baixe o [`biblioteca-de-babel.html`](https://eric-pixel-0.github.io/babelia/biblioteca-de-babel.html) (cerca de 15 MB) e abra com dois cliques. Está tudo nesse arquivo.

## Rodar o projeto localmente

Não há nada para instalar ou compilar, mas o `index.html` precisa de um servidor local para carregar a pasta `dados/`:

```bash
git clone https://github.com/Eric-pixel-0/babelia.git
cd babelia
python3 -m http.server 8000
```

Depois, abra <http://localhost:8000>. É preciso um navegador com WebGL2, de preferência com a aceleração por placa de vídeo ativada.

| Caminho | O que é |
| --- | --- |
| `index.html` | Versão do site, que carrega os dados aos poucos |
| `dados/` | Modelos 3D, estrelas e imagens dos astros |
| `biblioteca-de-babel.html` | Versão completa em um arquivo só |

## Aviso

Quem escreveu os tabletes foi o acaso, e o acaso não testou nada. Não tente em casa as receitas, as dicas e os conselhos que encontrar.

## Créditos

- **Sol:** cortesia da NASA/SDO e das equipes científicas AIA, EVE e HMI.
- **Planetas e luas:** projeto Celestia, com mapas de Askaniy Anpilogov, ItzImcool, ShadowDragon777, AstroChara, Paul Schenk, Björn Jónsson, Phil Stooke, Ted Stryk, Kevin M. Gill e outros, a partir de imagens da NASA, JPL-Caltech, ESA e USGS.
- **Estrelas:** catálogo Hipparcos, do [d3-celestial](https://github.com/ofrohn/d3-celestial), de Olaf Frohn.

## Licença

O código está sob a [licença MIT](LICENSE). Os materiais de terceiros mantêm as próprias licenças: os mapas dos astros usam CC BY, CC BY-SA e CC BY-NC-SA, e algumas delas não permitem uso comercial. O aviso de licença do d3-celestial está no início dos arquivos HTML.

---

Gostou? Deixe uma ⭐ e mande para um amigo.
