    $db = \Database::getDB();
    $foo = $db->getTable('foo');
    $foo->drop($if_exists);