## Executando a aplicação

`Basta executar o arquivo main.py`

## Como configurar a aplicação
Em setup.py você pode encontrar várias constantes que serão utilizadas por todo o projeto.

***

## Modelo de Atração
Dentro de attraction.py você encontrará o modelo utilizado no projeto que representa uma atração turística dentro do itinerário.

`class Attraction`
* Como instanciar: `Attraction("Nome aqui", "caminho da imagem", custo, pontuação, [latitude,longitude])`
* `draw(self, screen: pygame.Surface, x: int, y: int):`
* `__init__(self, name: str, image_path: str,  cost: int, score: float, location: Tuple[float, float])`

***

## Algoritmos genéticos
Dento de genetic_algorithm.py você encontra o código fonte dos algoritmos genéricos:


`calculate_fitness(roadmap: List[Attraction], budget_max: float) -> float`

`create_roadmap(attractions) -> List[Attraction]`

`crossover(roadmap1: List[Attraction], roadmap2: List[Attraction]) -> tuple[List[Attraction], List[Attraction]]`

`class MutateMethod(Enum):
    SWAP = 1
    INVERSION = 2
    INSERTION = 3
    SHUFFLE = 4`

`mutate(method: MutateMethod, roadmap: List[Attraction], mutation_probability: float) -> List[Attraction]`

`mutateSwap(roadmap: List[Attraction]) -> List[Attraction]`

`mutateInversion(roadmap: List[Attraction]) -> List[Attraction]`

`mutateInsertion(roadmap: List[Attraction]) -> List[Attraction]`

`mutateShuffle(roadmap: List[Attraction]) -> List[Attraction]`

***

## Funções para renderização
Dentro de draw_functions.py você encontrará funções para desenhar conteúdo na tela:

***

## Funções utilitárias
Dento de util.py você encontrará funções úteis para o projeto:

`calculate_distance(p_from: Tuple[float, float], p_target: Tuple[float, float])`
* Calcula a distância entre dois pontos (cada ponto indentificado por duas coordenadas).

`geolocation_to_pixel(lat, lon, lat_min, lat_max, lon_min, lon_max, width, height)`
* Converte uma geolocalização para unidade em pixel com o objetivo de facilitar o posicionamento dos elementos na tela.

`calculate_total_distance(roadmap: List[Attraction]) -> float`
* Calcula a distância total de se percorrer todas atrações de um roteiro em ordem.

`calculate_total_events_until_budget(roadmap: List[Attraction], budget_max: float) -> int`
* Calcula o total de eventos que estariam dentro do orçamento na ordem daquela lista.

`calculate_total_cost_limited(roadmap: List[Attraction], budget_max: float) -> float`
* Calcula o total de custo limitado ao orçamento.

`calculate_total_score_limited(roadmap: List[Attraction], budget_max: float) -> float`
* Calcula o total de score limitado ao orçamento.
