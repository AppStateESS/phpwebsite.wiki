    $if_exists = true;
    $db = \Database::getDB();
    $foo = $db->addTable('foo');
    $foo->drop($if_exists);