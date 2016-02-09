<pre>
$db = \Database::getDB();
$tbl = $db->addTable('foo');
$newdt = new \Database\Datatype\Varchar($tbl, 'no_matter', 5);
$tbl->alter($tbl->getDataType('bar'), $newdt);
</pre>

Changes foo.bar column into a varchar. Although Datatypes are constructed with titles, it isn't used for alter functions. Use the rename method instead.