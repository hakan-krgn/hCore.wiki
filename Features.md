# How To Use

## Command System

With this feature you don't need plugin.yml commands anymore.

Just use it like 

```java 
HCore.registerCommands(new ExampleCommandClass("examplecommand", "example", "ex")); // registered ExampleCommandClass as "examplecommand" with aliases "example" and "ex" all three usages will trigger the ExampleCommandClass without any problem.
```
## Database System

It's a bit complicated but easy to use database management system.

Let's go through example (For mongoDB)

```java 
public class ExampleMongoProvider implements DatabaseProvider<Example> {

    private final MongoClient client;
    private final String databaseName;
    private MongoCollection<BsonDocument> collection;

    public ExampleMongoProvider(String ip, int port, String username, String password, String databaseName) {
        MongoClientURI clientURI = !username.equals("") ? new MongoClientURI("mongodb://" + ip + ":" + port + "@" + username + ":" + password) : new MongoClientURI("mongodb://" + ip + ":" + port);
        this.client = new MongoClient(clientURI);
        this.databaseName = databaseName;
    }

    @Override
    public void create() {
        MongoDatabase mongoDatabase = this.client.getDatabase(this.databaseName);
        if (!mongoDatabase.listCollectionNames().into(new ArrayList<>()).contains("example"))
            mongoDatabase.createCollection("example");
        this.collection = mongoDatabase.getCollection("example", BsonDocument.class);
    }

    @Nonnull
    @Override
    public List<Example> getValues() {
        List<Example> examples = new ArrayList<>();
        this.collection.find().into(new ArrayList<>())
                .forEach(document -> examples.add(new example(document)));
        return Examples;
    }

    @Nonnull
    @Override
    public Example getValue(@Nonnull String key, @Nonnull Object value) {
        String valueString = value.toString();
        BsonDocument document = this.collection.find(new BsonDocument(key, new BsonString(valueString))).first();
        if (document == null)
            throw new IllegalArgumentException("no example with key " + key + " and value " + valueString + " found.");
        return new Example(document);
    }

    @Override
    public void insert(@Nonnull Example example) {
        this.collection.insertOne(Example.toBsonDocument());
    }

    @Override
    public void update(@Nonnull Example example) {
        this.collection.updateOne(this.toSelectDocument(example), new BsonDocument("$set", example.toBsonDocument()));
    }

    @Override
    public void delete(@Nonnull Example example) {
        this.collection.deleteOne(this.toSelectDocument(example));
    }

    @Override
    public void insert(@Nonnull Collection<Example> examples) {
        if (examples.size() == 0)
            return;

        List<WriteModel<BsonDocument>> writes = new ArrayList<>();
        examples.forEach(example -> writes.add(new InsertOneModel<>(example.toBsonDocument())));
        this.collection.bulkWrite(writes);
    }

    @Override
    public void update(@Nonnull Collection<Example> examples) {
        if (examples.size() == 0)
            return;

        List<WriteModel<BsonDocument>> writes = new ArrayList<>();
        examples.forEach(example -> writes.add(new UpdateOneModel<>(this.toSelectDocument(examples), new BsonDocument("$set", example.toBsonDocument()))));
        this.collection.bulkWrite(writes);
    }

    @Override
    public void delete(@Nonnull Collection<Example> examples) {
        if (examples.size() == 0)
            return;

        List<WriteModel<BsonDocument>> writes = new ArrayList<>();
        examples.forEach(example -> writes.add(new DeleteOneModel<>(this.toSelectDocument(example))));
        this.collection.bulkWrite(writes);
    }


    /*
    CONVERTERS
     */
    private BsonDocument toSelectDocument(Example example) {
        return new BsonDocument(ExampleMongoField.UID.getPath(), ExampleMongoField.UID.getValue(example));
    }
}
```

And that's all, your database management class is ready !




## Hologram System

With this system you can create and manage client-side holograms easily.

Let's create an hologram with hCore

```java 
HHologram myHologram = HCore.createHologram("MyHologram", player.getLocation());
```

and then let's add some lines to it

```java 
myHologram.addLine("Hi ! That's the first line").addLine("And that's the second line");
```

our hologram is ready but there's a problem... Nobody can see it. Let's make the player able to see it.

```java 
myHologram.addPlayer(player);
```

At the final point our code should look like ;

```java
HHologram myHologram = HCore.createHologram("MyHologram", player.getLocation()); // created a HHologram object with text "MyHologram" at player's location
myHologram.addLine("Hi ! That's the first line").addLine("And that's the second line"); // added two lines to hologram
myHologram.addPlayer(player); // allowed player to see the hologram
```

## Message System

With this system you can send diffrent types of messages to players. 

Let's start with boss bars

```java
HBossBar myBossBar = HCore.createBossBar("Title", HBarColor.WHITE, HBarStyle.SOLID); // created bossbar as white
myBossBar.setColor(HBarColor.RED); // changed it's color to red 
myBossBar.addPlayer(player); // allowed player to see the bossbar
```

and then here's how to use titles.

```java
HTitle myTitle = new HTitle("Title", "Subtitle", 5, 3, 2); // created a title with title "Title" and subtitle "Subtitle" which appears in 3 ticks, disappears in 2 ticks so totally exists for 5 ticks
HCore.sendTitle(player, myTitle); // sent title to player
```

finally, action bars

```java
HCore.sendActionBar(player, "Welcome, " + player.getDisplayName()); // sent a simple actionbar to player with string "Welcome, playerName"
```


