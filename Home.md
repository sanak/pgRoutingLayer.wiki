PgRouting Layer is a plugin for QGIS that serves as a GUI for [pgRouting](http://www.pgrouting.org/) - a popular routing solution for PostGIS databases.

Currently, it supports pgRouting 1.x non wrapper functions only.

# Supported functions

## pgRouting-1.x
<table>
<tr><th>module</th><th>function</th><th>runnable</th><th>exportable</th>
<tr><td rowspan="3">(lib)routing.*</td><td>shortest_path</td><td>yes</td><td>yes</td></tr>
<tr><td>shortest_path_astar</td><td>yes</td><td>yes</td></tr>
<tr><td>shortest_path_shooting_star</td><td>yes(<a href="https://github.com/sanak/pgrouting4w/commit/19c4244951e90cead1509b00c73ecba33b2c14f8">core fix</a> is necessary)</td><td>yes</td></tr>
<tr><td rowspan="2">(lib)routing_dd.*</td><td>driving_distance</td><td>yes</td><td>no</td></tr>
<tr><td>alphashape</td><td>yes</td><td>no</td></tr>
<tr><td>(lib)routing_tsp.*</td><td>tsp</td><td>yes</td><td>no</td></tr>
</table>

## pgRouting-2.x
<table>
<tr><th>module</th><th>function</th><th>runnable</th><th>exportable</th>
<tr><td rowspan="8">(lib)routing.*</td><td>pgr_dijkstra</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_astar</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_trsp(Node)</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_trsp(Edge)</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_apspJohnson</td><td>no</td><td>-</td></tr>
<tr><td>pgr_apspWarshall</td><td>no</td><td>-</td></tr>
<tr><td>pgr_kDijkstra(Cost)</td><td>yes</td><td>no</td></tr>
<tr><td>pgr_kDijkstra(Path)</td><td>yes(comming soon)</td><td>yes(comming soon)</td></tr>
<tr><td rowspan="2">(lib)routing_dd.*</td><td>pgr_drivingDistance</td><td>yes</td><td>no</td></tr>
<tr><td>pgr_alphashape</td><td>yes</td><td>no</td></tr>
<tr><td rowspan="2">(lib)routing_tsp.*</td><td>pgr_tsp(Euclidean distances)</td><td>yes</td><td>no</td></tr>
<tr><td>pgr_tsp(Distance matrix)</td><td>no</td><td>-</td></tr></tr>
<tr><td rowspan="2">(lib)routing_bd.*</td><td>pgr_bdDijkstra</td><td>yes</td><td>yes</td></tr>
<tr><td>pgr_bdAstar</td><td>yes</td><td>yes</td></tr></tr>
<tr><td>(lib)routing_ksp.*</td><td>pgr_ksp</td><td>yes(comming soon)</td><td>yes(comming soon)</td></tr>
</table>

# TODO
## For pull request
* ~~Add understandable comments.~~
* ~~Refactor code.~~
* ~~Create HTML manual.~~

## For future
* Add "Settings" Dialog which can edit following properties.
 * Search radius for picking node/edge.
 * Graphic items style(color, width .etc).
 * :
* Result table view. ("|vertex_id|edge_id|cost|", .etc)
* Time logging for comparing algorithms. (QGis >= 1.8.0)
* Add understandable comments.
* Refactor code.
* Create HTML manual.