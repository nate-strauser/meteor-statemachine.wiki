
    Fruit = new Mongo.Collection('fruit');

    Fruit.allow({
	insert(){return true},
	update(){return true},
	remove(){return true}
    });

    FruitSchema = new SimpleSchema({
	 state: { type: String }
    });

    Fruit.attachSchema(FruitSchema);


========================================


The following query in the original code offering looks for new fruits that have appeared in the DB:
  `Fruit.find({'state': 'start'}).observe({ added: fruitStateMachine });`

For testing, you can initiate your machine at the shell with `db.fruit.insert({_id:'apple', state:'start'})` for example