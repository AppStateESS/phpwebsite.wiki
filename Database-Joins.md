Adding a simple two table field join is simple.

<pre>
$db = Database::newDB();

// These are the fields we want from each table - name, address, and phone
$alpha = $db->addTable('alpha');
$alpha->addField('name');

$beta = $db->addTable('beta');
$beta->addField('address');

$delta = $db->addTable('delta');
$delta->addField('phone');

// The field object is needed here because it is used twice in the join
$user_id = $beta->getField('user_id');

// Joining alpha's id against the user_id field I grabbed above.
$db->join($alpha->getField('id'), $user_id);
// Again, using the user_id field against delta's user-id field.
$db->join($user_id, $delta->getField('user_id'));

echo $db->selectQuery();
</pre>
The result (in MySQL for this example):
<pre>
SELECT     `alpha`.`name`, `beta`.`address`, `delta`.`phone` 
FROM       `alpha` 
INNER JOIN `beta` ON `alpha`.`id` = `beta`.`user_id` 
INNER JOIN `delta` ON `beta`.`user_id` = `delta`.`user_id`
</pre>

For more advanced joins, you will need to use the joinResources method instead.

Here is a multiple conditional set up:
<pre>
$db = Database::newDB();

$alpha = $db->addTable('alpha');
$alpha->addField('name');

$beta = $db->addTable('beta');
$beta->addField('address');

$c1 = $alpha->getFieldConditional('id', $beta->getField('alpha_id'));
$c2 = $alpha->getFieldConditional('revision', $beta->getField('revision'), '>');

$db->joinResources($alpha, $beta, 'inner', new \Database\Conditional($c1, $c2, 'and'));

echo $db->selectQuery();
</pre>
The result:
<pre>
SELECT `alpha`.`name`, `beta`.`address` 
FROM   `alpha` INNER JOIN `beta` 
           ON ((`alpha`.`id` = `beta`.`alpha_id`) 
              AND (`alpha`.`revision` > `beta`.`revision`))
</pre>