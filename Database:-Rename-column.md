    $db = \Database::getDB();
    $tbl = $db->getTable();
    $tbl->renameField($tbl->getField('foo'), 'bar');