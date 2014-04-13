### Shared ID

For multiple entity tables that should share primary key IDs.

In the example below `entity_id` and `otherentity_id` will match.

The following configuration:
```java
@Entity
public class MainEntity
{
    @Id
    @GeneratedValue(strategy=GenerationType.IDENTITY)
    private long id;

    @OneToOne(cascade = CascadeType.ALL)
    @PrimaryKeyJoinColumn
    private OtherEntity otherEntity;
    
    private String someField;
}

@Entity
public class OtherEntity 
{
    @Id
    @Column(name="entity_id")
    private long id;

    @MapsId 
    @OneToOne(mappedBy = "otherEntity")
    @JoinColumn(name = "entity_id")    
    private MainEntity mainEntity;

    private String someOtherField;
}
```

Will produce:
```sql
CREATE TABLE main_entity
(
  id          bigint(20) NOT NULL auto_increment,
  some_field  varchar(255) default NULL,
  PRIMARY KEY (`id`)
)

CREATE TABLE  other_entity 
(
  entity_id         bigint(20) NOT NULL,
  some_other_field  varchar(255) default NULL,
  PRIMARY KEY       (`entity_id`)
)
```

### Query Casting

Query Casting allows you to down cast a superclass to a subclass when building type-safe queries.  For example, say you have the following entities:

```java
@MappedSuperclass
class abstract Vehicle
{
    String vin;
    float weight;
}

@Entity
class Car extends Vehicle
{
    float trunkSize;
}

@Entity
class Truck extends Vehicle
{
    float bedSize;
}
```

You want to build a generic query for `Vehicle`, but need to include some specific criteria for `Car` and `Truck`.  Using `Vehicle` as the root of the query, you can down cast to `Car` or `Truck` when necessary using [Query Casting](https://wiki.eclipse.org/EclipseLink/UserGuide/JPA/Basic_JPA_Development/Querying/Query_Casting).

```java
public <T extends Vehicle> List<T> listCapableVehicles(Class<T> vehicleClass, float maxWeight, float haulSize)
{
    ...
    CriteriaQuery<T> cq = cb.createQuery(vehicleClass);
    Root<T> vehicle_ = cq.from(vehicleClass);

    ParameterExpression<Float> maxWeight_param = cb.parameter(Float.class);
    ParameterExpression<Float> haulSize_param = cb.parameter(Float.class);

    List<Predicate> predicates = new ArrayList<Predicate>();

    // superclass criteria
    predicates.add(cb.gt(maxWeight_param, vehicle_.get(Vehicle_.weight)));

    // subclass criteria, determine which subclass vehicleClass is
    if(vehicle_.isAssignableFrom(Car.class))
        // need to cast to Car class
        predicates.add(cb.lt(haulSize_param, ((Path<Car>)vehicle_.as(Car.class)).get(Car_.trunkSize)));
    else if(vehicle_.isAssignableFrom(Truck.class))
        // need to cast to Truck class
        predicates.add(cb.lt(haulSize_param, ((Path<Truck>)vehicle_.as(Truck.class)).get(Truck_.bedSize)));

    ....
}
```

The criteria above use the `Expression.as(Class<X> type)` method to down cast the query into the appropriate subclass.

### ID Generation Tables

Entities with generated IDs will use the common sequence (`SEQ_GEN`), unless specified otherwise.  Use the following method to enable an entity class to use its own sequence.

```java
@Entity
@TableGenerator(name="SOMEENTITY_SEQ") // creates a new sequence generator row in the 'sequence' table (name must be unique across persistence unit)
public class SomeEntity
{
    @Id
    @GeneratedValue(strategy=GenerationType.TABLE, generator="SOMEENTITY_SEQ") // specifies which sequence to use)
    protected long id;
    ....
}
```

The above code will have make the 'sequence' table look like this: 

```
+----------------+-----------+
| SEQ_NAME       | SEQ_COUNT |
+----------------+-----------+
| SOMEENTITY_SEQ |        50 |
| SEQ_GEN        |        50 |
+----------------+-----------+
```
