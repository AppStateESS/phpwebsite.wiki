    $if_exists = true;
    $db = \Database::getDB();
    $foo = $db->getTable('foo');
    $foo->drop($if_exists);