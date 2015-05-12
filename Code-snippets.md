* [Creating and using a simple entity type](#snippet-1)
* [Feeding all animals (not just the birds)](#snippet-2)
* [Replacing fallen enemies](#snippet-3)
* [Adrenaline when life is at risk](#snippet-4)
* [Managing a crash landing](#snippet-5)
* [On the fly values](#snippet-6)


<a name="snippet-1"></a> **Creating and using a simple entity type** 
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

<a name="snippet-2"></a> **Feeding all animals (not just the birds)**
```java
public interface Animal extends Entity{}
public interface FlyingAnimal extends Animal{}

...

jalse.streamEntitiesOfType(Animal.class).foreach(/* Feed */);
```

<a name="snippet-3"></a> **Replacing fallen enemies**
```java
jalse.addEntityListener(new EntityListener() {

  public void entityKilled(EntityEvent event) {
    if (event.getEntity().isMarkedAsType(Evil.class)) {
      /* Spawn more */
    }
  }
});
```

<a name="snippet-4"></a> **Adrenaline when life is at risk**
```java
entity.addAttributeListener("danger", Attributes.BOOLEAN_TYPE, new AttributeListener<Boolean>(){

  public void attributeAdded(AttributeEvent<Boolean> event) {
    if (event.getValue()) {
      /* Run like hell */
    }
  }
});
```

<a name="snippet-5"></a> **Managing a crash landing**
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

<a name="snippet-6"></a> **On the fly values**
```java
entity.setAttribute("falling", Attributes.BOOLEAN_TYPE, true);

...

entity.removeAttribute("falling", Attributes.BOOLEAN_TYPE);
entity.setAttribute("death", Attributes.newTypeOf(Date.class), new Date());
```
