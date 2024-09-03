## Executando a aplicação

`Basta executar o arquivo main.py`

## Como configurar a aplicação
Em setup.py você pode encontrar várias constantes que serão utilizadas por todo o projeto.


***

## Funções utilitárias
Dento de util.py você encontrará funções úteis para o projeto:

* `calculate_distance(p_from: Tuple[float, float], p_target: Tuple[float, float])`
* * Calcula a distância entre dois pontos (cada ponto indentificado por duas coordenadas).

* `geolocation_to_pixel(lat, lon, lat_min, lat_max, lon_min, lon_max, width, height)`
* * Converte uma geolocalização para unidade em pixel com o objetivo de facilitar o posicionamento dos elementos na tela.

* `calculate_total_distance(roadmap: List[Attraction]) -> float`
* * Calcula a distância total de se percorrer todas atrações de um roteiro em ordem.