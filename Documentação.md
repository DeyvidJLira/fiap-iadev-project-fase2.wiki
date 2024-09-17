## São dependências desse projeto:
* FastAPI (https://fastapi.tiangolo.com/)
* Folium (https://python-visualization.github.io/folium/latest/)
* Uvicorn (https://www.uvicorn.org/)
* AntPath (https://rubenspgcavalcante.github.io/leaflet-ant-path/)

## Executando a aplicação

`Basta executar o arquivo main.py`

## Como configurar a aplicação
Em setup.py você pode encontrar várias constantes que serão utilizadas por todo o projeto.

***

## Funcionamento geral
A aplicação a ser executada se encontra em app.py, é uma aplicação feita usando FastAPI em que ela contém a função de algoritmo genético, além disso expões rotas a serem consumidas. Além disso temos algumas pastas importantes:

* static/images - Contém as imagens utilizadas no projeto;
* templates - Contém os htmls a serem utilizados como template, nesse caso temos o map.html que é onde o mapa será carregado e todo visual durante a execução do algoritmo genético será exibida.

**Função destinada a criar o mapa, incluir as atrações e retornar em HTML**

`def create_map()`

**Função destinada a execução do algoritmo genético objetivando alcançar a melhor solução**

`async def execute_genetic_algorithm()`

**Rota destinada a inicialização e retornar página contendo o mapa**

`@app.get('/')`
`def index(request: Request)`

**Rota destinada a gerar o gráfico de geração x fitness e retornar como imagem png (em map.html ela é chamada a cada 150ms)**

`@app.get("/plot")`
`async def get_plot():`

**Rota destinada a gerar o relatório da melhor solução e retornar em texto com sintaxe HTML**
`@app.get("/report")`
`def get_report()`

**Websocket destinado a cada geração enviar o path da melhor solução encontrada**

`@app.websocket('/ws')`
`async def update(websocket: WebSocket)`

***

## Modelo de Atração
Dentro de attraction.py você encontrará o modelo utilizado no projeto que representa uma atração turística dentro do itinerário.

`class Attraction`
* Como instanciar: `Attraction("Nome aqui", "caminho da imagem", custo, pontuação, [latitude,longitude])`

***

## Algoritmos genéticos
Dento de genetic_algorithm.py você encontra o código fonte dos algoritmos genéricos:

**Função destinada a gerar um valor para comparar essa solução com outras. Ela toma consideração a distância, o total de eventos que se encaixam no orçamento e qual a melhor pontuação**

`def calculate_fitness(roadmap: List[Attraction], budget_max: float) -> float`

**Cria um roteiro aleatório sem evento repetido**

`def create_roadmap(attractions) -> List[Attraction]`

**Estabelece identificador para os métodos de cruzamento que estão implementado nesse projeto**

`class CrossoverMethod(Enum):
    OX = 1 # Order Crossover
    PMX = 2 # Partially Mapped Crossover
    CX = 3 # Cycle Crossover
    OX1 = 4 # Ordered Crossover`

**Executa o cruzamento genético e devolve dois filhos**

`def crossover(method: CrossoverMethod, roadmap1: List[Attraction], roadmap2: List[Attraction]) -> tuple[List[Attraction], List[Attraction]]`

**Estabelece identificador para os métodos de mutação que estão implementado nesse projeto**

`class MutateMethod(Enum):
    SWAP = 1
    INVERSION = 2
    INSERTION = 3
    SHUFFLE = 4`

**Executa a mutação da solução**

`mutate(method: MutateMethod, roadmap: List[Attraction], mutation_probability: float) -> List[Attraction]`

***

## Funções para renderização
Dentro de draw_functions.py você encontrará funções para auxiliar a renderização de alguns elementos:

**Função destinada a gerar imagem do gráfico de Geração X Fitness e retornar o buf da imagem**

`def draw_plot(x: list, y: list, x_label: str = 'Generation', y_label: str = 'Fitness') -> None`

**Função destinada a gerar os marcadores e adicionar no mapa**

`def draw_attractions(map: folium.Map)`

***

## Funções utilitárias
Dento de util.py você encontrará funções úteis para o projeto:

**Calcula a distância entre dois pontos cartesianos:**

`def calculate_distance(p_from: Tuple[float, float], p_target: Tuple[float, float])`

**Calcula a distância total que seria pecorrida naquele roteiro, eventos que estejam dentro do orçamento, considerando uma reta entre dois pontos cartesianos:**

`def calculate_total_distance_limited(roadmap: List[Attraction], budget_max: float) -> float`

**Calcula a total dos eventos de um roteiro que estejam dentro do orçamento:**

`def calculate_total_events_until_budget(roadmap: List[Attraction], budget_max: float) -> int`

**Calcula o custo total dos eventos de um roteiro que estejam dentro do orçamento:**

`def calculate_total_cost_limited(roadmap: List[Attraction], budget_max: float) -> float`

**Calcula a pontuação total dos eventos de um roteiro que estejam dentro do orçamento:**

`def calculate_total_score_limited(roadmap: List[Attraction], budget_max: float) -> float`