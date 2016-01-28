    $db = \Database::getDB();
    $tbl = $db->addTable();
    $tbl->renameField($tbl->getField('foo'), 'bar');