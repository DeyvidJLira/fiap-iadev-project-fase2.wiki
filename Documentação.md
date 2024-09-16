## Executando a aplicação

`Basta executar o arquivo main.py`

## Como configurar a aplicação
Em setup.py você pode encontrar várias constantes que serão utilizadas por todo o projeto.

***

## Modelo de Atração
Dentro de attraction.py você encontrará o modelo utilizado no projeto que representa uma atração turística dentro do itinerário.

`class Attraction`
* Como instanciar: `Attraction("Nome aqui", "caminho da imagem", custo, pontuação, [latitude,longitude])`

***

## Algoritmos genéticos
Dento de genetic_algorithm.py você encontra o código fonte dos algoritmos genéricos:


`calculate_fitness(roadmap: List[Attraction], budget_max: float) -> float`

`create_roadmap(attractions) -> List[Attraction]`

`class CrossoverMethod(Enum):
    OX = 1
    PMX = 2
    CX = 3
    OX1 = 4`

`crossover(method: CrossoverMethod, roadmap1: List[Attraction], roadmap2: List[Attraction]) -> tuple[List[Attraction], List[Attraction]]`

`class MutateMethod(Enum):
    SWAP = 1
    INVERSION = 2
    INSERTION = 3
    SHUFFLE = 4`

`mutate(method: MutateMethod, roadmap: List[Attraction], mutation_probability: float) -> List[Attraction]`

***

## Funções para renderização
Dentro de draw_functions.py você encontrará funções para auxiliar a renderização de alguns elementos:

`def draw_plot(x: list, y: list, x_label: str = 'Generation', y_label: str = 'Fitness') -> None:`

`def draw_attractions(map: folium.Map):`

***

## Funções utilitárias
Dento de util.py você encontrará funções úteis para o projeto:

`def calculate_distance(p_from: Tuple[float, float], p_target: Tuple[float, float])`
* Calcula a distância entre dois pontos (cada ponto indentificado por duas coordenadas).

`def calculate_total_distance(roadmap: List[Attraction]) -> float`
* Calcula a distância total de se percorrer todas atrações de um roteiro em ordem.

`def calculate_total_events_until_budget(roadmap: List[Attraction], budget_max: float) -> int`
* Calcula o total de eventos que estariam dentro do orçamento na ordem daquela lista.

`def calculate_total_cost_limited(roadmap: List[Attraction], budget_max: float) -> float`
* Calcula o total de custo limitado ao orçamento.

`def calculate_total_score_limited(roadmap: List[Attraction], budget_max: float) -> float`
* Calcula o total de score limitado ao orçamento.
