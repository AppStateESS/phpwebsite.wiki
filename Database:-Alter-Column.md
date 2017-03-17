<pre>
$db = \phpws2\Database::getDB();
$tbl = $db->addTable('foo');
$newdt = new \phpws2\Database\Datatype\Varchar($tbl, 'no_matter', 5);
$tbl->alter($tbl->getDataType('bar'), $newdt);
</pre>

Changes foo.bar column into a varchar. Although Datatypes are constructed with titles, it isn't used for alter functions. Use the rename method instead.