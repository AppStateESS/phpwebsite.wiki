To create a conditional using the Global Database class:

<pre>
$db = \Database::newDB();
$tbl = $db->addTable('foo');
$db->setConditional(new \Database\Conditional($tbl->getField('id'), 1, '='));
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

Here is the setConditional code broken out:

I am grabbing a field from the table. This makes sure that the LEFT side of my conditional is a table column name.
<pre>
$id_field = $tbl->getField('id');
</pre>
I am using getField here instead of addField, which adds the field to the requested result. If I wanted just the tables id column result, I could use addField, but I don't, and the default for tables is that if no addFields are called, use splat (*).

Next we create our Conditional:
<pre>
$conditional = new \Database\Conditional($id_field, 1, '=');
</pre>
Here I am setting the id field to equal 1. I don't have to stop here. I could start nesting conditionals:
<pre>
// example nesting
$conditional2 = new \Database\Conditional($tbl->getField('bar'), 'alpha', '=');
$nested_conditional = new \Database\Conditional($conditional, $conditional2, 'and');
</pre>

You can pair conditionals up as much as you like. In the end, you will just have one conditional that you set in the DB object.
<pre>
$db->setConditional($conditional);
$result = $db->select();
</pre>