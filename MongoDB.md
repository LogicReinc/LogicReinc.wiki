If you're working with Mongo you do not want to bother writing manual queries. Mongo lends itself perfectly for object mapping to database. For this you can use the MongoDB framework.

# Initialising
To start working with the MongoDB framework you create a class and inherit from MongoObject<T> where T is your implementation class:

        [MongoCollection("TestObjects")]
        public class TestObject : MongoObject<TestObject>
        {
            public int IntegerProperty { get; set; }
            public string StringProperty { get; set; }
            public double DoubleProperty { get; set; }

            public List<int> PrimitiveList { get; set; } = new List<int>();
            public List<string> StringList { get; set; } = new List<string>();
            public List<SubTestObject> ObjList { get; set; } = new List<SubTestObject>();

            public class SubTestObject
            {
                 public string StringProperty { get; set; }
                 public int IntProperty { get; set; }
            }
        }

> _Note that every object automatically gets an ID which is stored in the string ObjectID which is inherited._

As you can see I used the attribute MongoCollection to specify the collection it should be saved in. Before you start using this object you will need to provide a MongoClient which is used to connect to your database.
You can either set the static property Client or Settings:

     TestObject.Settings = new MongoSettings("localhost", "MyDatabase");

After this you can use your class for querying and modifications.

# Usage
This framework is modelled so that it feels natural to object oriented programming. So getting objects is done through statics on the class and modification is done through instanced methods. 

## Querying
To get objects from your database you mainly use the GetObjects method. It has one overload without parameters which gets you all objects and one with a lambda expression parameter. To get a single object by ID you use GetObject

    //All objects
    List<TestObject> allObjs = TestObject.GetObjects();
    //Some objects
    List<TestObject> objs = TestObject.GetObjects(x=>x.IntegerProperty > 5 && x.StringProperty == "Example");
    //One object
    TestObject obj = TestObject.GetObject("id");


## Creating
Creating is done by simply calling Insert on an object instance.

    TestObject obj = new TestObject(){
        StringProperty = "Abc",
        IntProperty = 5
    };
    obj.Insert();

## Deleting
Deleting is done by simply calling Delete on an object instance.

    TestObject obj = TestObject.GetObject("id");
    obj.Delete();

## Updating
Updating is done by simply calling Update on an object instance.

    TestObject obj = TestObject.GetObject("id");
    obj.StringProperty = "cba";
    obj.IntProperty = 5;
    obj.Update();








