<pre>
$db = \Database::newDB();
$t = $db->addTable();
$dt = new \Database\Datatype\Smallint($t, 'foo');
$dt->add();
</pre>