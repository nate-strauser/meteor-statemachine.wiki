
    Fruit = new Mongo.Collection('fruit');

    Fruit.allow({
	insert(){return true},
	update(){return true},
	remove(){return true}
    });

    FruitSchema = new SimpleSchema({

	 state: {
		type: String,
		label: "Value",
		max: 32
	 },
    });

    Fruit.attachSchema(FruitSchema);


========================================


The following query in the code offering looks for new fruits that have appeared in the DB:
  `Fruit.find({'state': 'start'}).observe({ added: fruitStateMachine });`

Initiate your machine with `db.fruit.insert({_id:'apple', state:'start'})` for example