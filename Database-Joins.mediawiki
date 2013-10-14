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

Here is a multiple conditional set up on the same table to get a max versioned row:
<pre>
$db = Database::newDB();

$alpha1 = $db->addTable('alpha', 't1');
$alpha2 = $db->buildTable('alpha', 't2');

$c1 = $alpha1->getFieldConditional('id', $alpha2->getField('id'));
$c2 = $alpha1->getFieldConditional('revision', $alpha2->getField('revision'), '<');

$db->joinResources($alpha1, $alpha2, 'inner', new \Database\Conditional($c1, $c2, 'and'));

echo $db->selectQuery();
</pre>
The result:
<pre>
SELECT t1.* 
FROM   `alpha` AS t1 
           INNER JOIN `alpha` AS t2 
               ON ((`t1`.`id` = `t2`.`id`) 
                   AND (`t1`.`revision` < `t2`.`revision`))
</pre>