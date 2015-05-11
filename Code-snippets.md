* [Creating and using a simple entity type](#snippet-1)
* [Feeding all animals (not just the birds)](#snippet-2)


**Creating and using a simple entity type** <a id="snippet-1"></a>
```java
public interface Friend extends Entity {

  @GetAttribute("name")
  String getName();
  
  @SetAttribute("name")
  void setName(String name);
}

Friend f = jalse.newEntity(Friend.class);
f.setName("Ellzord");

System.out.println(f.getName());
```

**Feeding all animals (not just the birds)** <a id="snippet-2"></a>
```java
public interface Animal extends Entity{}
public interface FlyingAnimal extends Animal{}

...

jalse.streamEntitiesOfType(Animal.class).foreach(/* Feed */);
```

Replacing fallen enemies:
```java
jalse.addEntityListener(new EntityListener() {

  public void entityKilled(EntityEvent event) {
    if (event.getEntity().isMarkedAsType(Evil.class)) {
      /* Spawn more */
    }
  }
});
```

Adrenaline when life is at risk:
```java
entity.addAttributeListener("danger", Attributes.BOOLEAN_TYPE, new AttributeListener<Boolean>(){

  public void attributeAdded(AttributeEvent<Boolean> event) {
    if (event.getValue()) {
      /* Run like hell */
    }
  }
});
```

Managing a crash landing:
```java
StrandedSurvivors living = jalse.newEntity(StrandedSurvivors.class);
for (int i = 0; i < 10; i++) {
  living.newSurvivor();
}

living.scheduleForActor(new Action<StrandedSurvivors>() {

  public void perform(ActionContext<StrandedSurvivors> context) {
    context.getActor().streamSurvivors().foreach(Survivor::lookForFood);
  }
}, 0, 1, TimeUnit.SECONDS);
```

On the fly values:
```java
entity.setAttribute("falling", Attributes.BOOLEAN_TYPE, true);

...

entity.removeAttribute("falling", Attribute.BOOLEAN_TYPE);
entity.setAttribute("death", Attributes.newTypeOf(Date.class), new Date());
```
