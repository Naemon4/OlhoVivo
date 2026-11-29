# Sistema de Recomendação com a API Olho Vivo

Dadas uma coordenada de origem e uma de destino, o sistema recomenda uma linha de ônibus de São Paulo usando a API Olho Vivo (SPTrans): linha, sentido, ponto de embarque, ponto de desembarque, previsão do próximo ônibus, distâncias e mapa interativo.

## Estrutura

- `notebook.ipynb`: notebook final, já executado
- `mapa.html`: mapa interativo salvo à parte (o GitHub costuma não exibir mapas folium no notebook)
- `fluxograma.png`: fluxograma do algoritmo
- `requirements.txt`: dependências
- `.env.example`: modelo do arquivo `.env` (o `.env` com o token real não vai para o GitHub)
- `rascunhos/`: notebooks individuais de cada membro, usados durante o desenvolvimento

## Como executar

1. Instale as dependências: `pip install -r requirements.txt`
2. Copie `.env.example` para `.env` e coloque o token da SPTrans:
   ```
   OLHOVIVO_TOKEN=seu_token_aqui
   ```
3. Abra o `notebook.ipynb` e execute de ponta a ponta (*Run All*).

## Integrantes

- Membro 1: Victor Afonso (integração com a API)
- Membro 2: Matheus Bonato (coordenadas e linhas candidatas)
- Membro 3: Lucas Gabriel (seleção e previsão)
- Membro 4: Athos Jasper (resultados, mapa e repositório)
