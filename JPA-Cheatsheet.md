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
    float trunkVolume;
}

@Entity
class Truck extends Vehicle
{
    float bedLength;
}
```

You want to build a generic query for `Vehicle`, but include some specific criteria for `Car` and `Truck`.  Using `Vehicle` as the root of the query, you can down cast to `Car` or `Truck` when necessary using Query Casting.

```java
public <T extends Vehicle> List<T> listCapableVehicles(Class<T> vehicleClass, float maxWeight, float haulSize)
{
    ...
    CriteriaQuery<T> cq = cb.createQuery(vehicleClass);
    Root<T> vehicle_ = cq.from(vehicleClass);

    Path<Float> maxWeight_ = part_.get(TrackablePart_.deleted);
}
```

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
