    $db = \Database::newDB();
    $t = $db->addTable('foo');
    $dt = new \Database\Datatype\Smallint($t, 'bar');
    $dt->setDefault(0);
    $dt->add();
