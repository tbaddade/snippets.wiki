

```php
<?php

$query = '
SELECT DISTINCT
        pathid AS id,
        tree_level,
        tree_id_string,
        tree_title_string,
        tree_sort
FROM
        (
                SELECT
                        pathid,
                        @tree_level := IF(@last_tree_id = t.id, @tree_level+1, 1) AS tree_level,
                        @last_tree_id := t.id AS id,
                        @tree_sort := IF(@tree_level > 1, CONCAT(@tree_sort, ".", LPAD(pathid, 4, 0)), LPAD(pathid, 4, 0)) AS tree_sort,
                        CONCAT(REPEAT("-", @tree_level-1), t.pathid) AS tree_id_string,
                        CONCAT(REPEAT("-", @tree_level-1), rex_file_category.name) AS tree_title_string
                FROM
                        (
                                SELECT
                                        @rownum := @rownum+1 AS rownum,
                                        IF(@lastid <> mylist.id, @id := mylist.id, @id) AS pathid,
                                        @lastid := mylist.id AS id,
                                        @id := (SELECT re_id FROM rex_file_category  WHERE id = @id) AS re_id
                                FROM
                                        (SELECT @id := 0, @lastid := 0, @rownum := 0) AS vars,
                                        (SELECT id FROM rex_file_category) AS myloop,
                                        (SELECT id FROM rex_file_category) AS mylist
                        ) AS t
                        INNER JOIN rex_file_category
                                ON t.pathid = rex_file_category.id,
                        (SELECT @last_tree_id := 0, @tree_level := 0, @tree_sort := 0) AS tree_vars

                ORDER BY
                        id,
                        rownum DESC
        ) AS t1
ORDER BY
        tree_sort
';


echo '<pre>';
$s = rex_sql::factory();
$s->debugsql = true;
$results = $s->getArray($query);
print_r($results);
echo '</pre>';

?>
```