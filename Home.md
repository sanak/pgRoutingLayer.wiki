PgRouting Layer is a plugin for QGIS that serves as a GUI for [pgRouting](http://www.pgrouting.org/) - a popular routing solution for PostGIS databases.

Currently, it supports pgRouting 1.x non wrapper functions only.

# Supported functions
<table>
<tr><th>module</th><th>function</th><th>runnable</th><th>exportable</th>
<tr><td rowspan="3">(lib)routing.*</td><td>shortest_path</td><td>yes</td><td>yes</td></tr>
<tr><td>shortest_path_astar</td><td>yes</td><td>yes</td></tr>
<tr><td>shortest_path_shooting_star</td><td>yes(<a href="https://github.com/sanak/pgrouting4w/commit/19c4244951e90cead1509b00c73ecba33b2c14f8">core fix</a> is necessary)</td><td>yes</td></tr>
<tr><td rowspan="2">(lib)routing_dd.*</td><td>driving_distance</td><td>yes</td><td>no</td></tr>
<tr><td>alphashape</td><td>yes</td><td>no</td></tr>
<tr><td>(lib)routing_tsp.*</td><td>tsp</td><td>yes</td><td>no</td></tr>
<tr><td rowspan="2">(lib)routing_trsp.*</td><td>turn_restricted_shortest_path(vertex)</td><td>yes</td><td>yes</td></tr>
<tr><td>turn_restricted_shortest_path(edge)</td><td>incomplete</td><td>yes</td>
</table>

# TODO
## For pull request
* Add understandable comments.
* Refactor code.
* Create HTML manual.

## For future
* Add "Settings" Dialog which can edit following properties.
 * Search radius for picking node/edge.
 * Graphic items style(color, width .etc).
 * :
* Result table view. ("|vertex_id|edge_id|cost|", .etc)
* Time logging for comparing algorithms. (QGis >= 1.8.0)