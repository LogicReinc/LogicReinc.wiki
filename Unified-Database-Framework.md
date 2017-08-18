The unified framework is a database framework used to communicate with different database types with the same semantics. To do this it will keep your objects in memory and works on a write-only basis. Meaning that it will read your database only once on initialisation, and after that it will only write updates to your database. Due to this it is unsuited for sharded servers that access the same database. The advantage this offers is that there is no connection required for reading, speeding up database access. The unified framework also contains its own reference/relation system for additional speed.

## Initialisation
To use the unified framework you first create a class that will represent the database collection. 

        [UnifiedCollection("TestDatabaseObjects")]
        public class TestDatabaseObject: UnifiedIMObject<TestDatabaseObject>
        {
            public int IntegerProperty { get; set; }

            public string StringProperty { get; set; }
            public double DoubleProperty { get; set; }

            public List<int> PrimitiveList { get; set; } = new List<int>();
            public List<string> StringList { get; set; } = new List<string>();
            public List<SubTestObject> ObjList { get; set; } = new List<SubTestObject>();

            public class SubTestObject
            {
                public int IntegerProperty { get; set; }
                public string StringProperty { get; set; }
            }
        }

>Note that every object automatically gets an ID which is stored in the string ObjectID which is inherited.

As seen above, to implement a unified database object you inherit from UnifiedIMObject<T>, where T is the implementation class. You also need to add the [UnifiedCollection(collectionName)] attribute. Now that we created out template for the database, we will need to tell it to which database to connect. Normally you do this on application startup.

     
            MongoProvider provider = new MongoProvider(new MongoSettings("127.0.0.1", "SomeDatabaseName"));
            TestDatabaseObject.SetProvider(provider);
            TestDatabaseObject2.SetProvider(provider);

In this example I used a MongoProvider, this is a class that implements UnifiedDatabaseProvider interface. The framework already has providers for some databases like MongoDB. After you initiate a provider you can set it to classes that inherit UnifiedIMObject with a static called SetProvider. Now you can freely interact with the database objects.

## Usage

### Querying
To query the collection of a database type you simply use the static Database property on the given type. The methods to query the variable are similar to Linq methods. If you want to get an object by its ID we recommend using GetObject instead because it uses indexing. Here are a few samples:

**By ID**
    
    TestDatabaseObject obj = TestDatabaseObject.GetObject("yourId");

**Simple Where**

    List<TestDatabaseObject> objs = TestDatabaseObject.Database
                                            .Where(x=>x.StringProperty == "Something" && x.IntProperty > 5);
**Simple First**

    TestDatabaseObject obj = TestDatabaseObject.Database
                                            .FirstOrDefault(x=>x.StringProperty == "Somethin");

> _Note that querying through the database without indexes will be a standard search, this is still relatively fast but it won't beat your average Sql if datasets are larger (100k+). If your datasets are this large we recommend looking at References/Indexes._

### Creating
Creation of new objects for your database is easy. Simply create an instance of your class and call Insert on it:

     TestDatabaseObject obj = new TestDatabaseObject()
     {
          StringProperty = "Test",
          IntProperty = 123,
          StringList = new List<string>(){ "asd" }
     };
     obj.Insert();

### Deleting
To delete an object you get the object instance and call Delete on it:

    TestDatabaseObject obj = TestDatabaseObject.GetObject("yourId");
    obj.Delete();

> _Note that your object wont be disposed, and can stay referenced in your code, however you will no longer be in your database including future queries._

### Updating
There are two ways to update your object but both come down to the same thing. You can update the entire object or just specific properties. Generally its easiest to just update the entire object.

    TestDatabaseObject obj = TestDatabaseObject.GetObject("yourId");
    obj.StringProperty = "Asd";
    obj.IntProperty = 5;
    //To update specific properties
    obj.UpdateProperties("StringProperty", "IntProperty");
    //To update the entire object
    obj.Update();

> _Note that changes you make to the object are IMMEDIATELY visible when you change them since the database system doesn't duplicate instances. Meaning that if you query the same object in 2 places you have the same instance. Update will only write your object to the database and update indexes/references._

## Indexes
If you need to optimize your database due to size and have properties that can easily provide you with a good subset, you can use indexes. The easiest way to index a property is to simply add the [UnifiedIMIndex] attribute on the property you want to index.

     public class TestDatabaseObject : UnifiedIMObject<TestDatabaseObject>
     {
          ...
          [UnifiedIMIndex]
          public string StringProperty { get; set; }
          ...
     }

To access an index you can created you can use the following:

     List<TestDatabaseObject> subSet = TestDatabaseObject.WhereIndexed("StringProperty", "MySubsetValue");

Using this method will not query the database but instead returns a copy of an indexed list. Currently you can only use single indexes to create a subset. In the future I plan on adding multi-index search.

## References and Relations
References are slightly unique to this framework. Due to it completely working in memory we can maximize the use of references. Often you may want to connect 2 different objects to each other. SQL does this by joins, NoSQL often doesn't do it at all (properly).

With a referenced property you can create list or object properties on a database class which refer to a subset of another database class. This list is enforced by the framework and will stay up to date whenever you change the target objects or the host objects. Here is an example:

        public class TestDatabaseObject: UnifiedIMObject<TestDatabaseObject>
        {
            public int IntegerProperty { get; set; }

            ...
            [BsonIgnore]
            [UnifiedIMReference("IntegerProperty", typeof(TestDatabaseObject2 ), "SomeIntProperty")]
            public TSList<TestDatabaseObject2 > Referenced { get; set; } = new TSList<TestDatabaseObject2 >();
       }

       public class TestDatabaseObject2 : UnifiedIMObject<TestDatabaseObject2>
       {
            ...
            public int SomeIntProperty { get; set; }
            ...
       }
Now each instance of a TestDatabaseObject will have its Referenced list filled with instances of TestDatabaseObject2 where the IntProperty equals SomeIntProperty on TestDatabaseObject2. Its recommended to use TSList but List is allowed as well.


> _Note that at the moment we need to make sure the property is not commited to the actual database. Currently UnifiedFramework has no shared-ignore attribute. This will be added in the future._

## Performance
The unified framework is extremely fast for smaller collections or when you need a high performance system when it comes to database changes due to the non-existent update time. Querying can be slower if datasets get larger (>100k objects per collection) and in those cases you should rethink how you're using the framework. By clever use of References you can reduce querying time by a lot. A possible scenario could be:
> Each user of your site has a dashboard with messages on them. Due to the large amount of users this is a huge collection.

By adding a reference between the user object and the message object you can have the messages directly available by reference without any querying required. The data is just there.
