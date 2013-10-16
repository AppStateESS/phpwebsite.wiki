To create a conditional using the Global Database class:

<pre>
$db = \Database::newDB();
$tbl = $db->addTable('foo');
$id_field = $tbl->getField('id');
$conditional = $db->createConditional($id_field, 1, '=');
$db->setConditional($conditonal);
$result = $db->select();
</pre>

Lets break this down.

First create the DB object
<pre>
$db = \Database::newDB();
</pre>

Next we add a table to the query and grab the result.
<pre>
$tbl = $db->addTable('foo');
</pre>

I am grabbing a field from the table. This makes sure that the LEFT side of my conditional is a table column name.
<pre>
$id_field = $tbl->getField('id');
</pre>
I am using getField here instead of addField. addField adds the column as a requested query result. If addField is not called, then SELECT * is used by default.

Next we create our Conditional:
<pre>
$conditional = $db->createConditional($id_field, 1, '=');
</pre>
Here I am setting the id field to equal 1. I don't have to stop here. I could start nesting conditionals:
<pre>
// example nesting
$conditional2 = $db->createConditional($tbl->getField('bar'), 'alpha', '=');
$nested_conditional = $db->createConditional($conditional, $conditional2, 'and');
</pre>

You can pair conditionals up as much as you like. In the end, you will just have one conditional that you set in the DB object.
<pre>
$db->setConditional($conditional);
$result = $db->select();
</pre>

If you want to use a subselect:
<pre>
$db = Database::newDB();
$alpha = $db->addTable('alpha');
$alpha->addField('id');
$ss = new \Database\SubSelect($db, 't1');

$db2 = Database::newDB();
$beta = $db2->addTable('beta');

$c1 = $beta->getFieldConditional('alpha_id', $ss, 'in');
$db2->setConditional($c1);

echo $db2->selectQuery();
</pre>

The result:
<pre>
SELECT `beta`.* 
FROM   `beta` 
WHERE (`beta`.`alpha_id` 
      IN (SELECT `alpha`.`id` FROM `alpha`))
</pre>