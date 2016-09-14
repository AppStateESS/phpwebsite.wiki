<pre>
$db = \phpws2\Database::getDB();
$tbl = $db->addTable('table_name');
$column = $tbl->getDataType('column_name');
$unique = new \phpws2\Database\Unique($column);
$unique->add();
</pre>