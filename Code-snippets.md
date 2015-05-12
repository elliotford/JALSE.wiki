* [Creating and using a simple Entity type](#snippet-1)
* [Filtering entities by type (using inheritance)](#snippet-2)
* [Creating an EntityListener](#snippet-3)
* [Creating an AttributeListener](#snippet-4)
* [Creating and scheduling an Action](#snippet-5)
* [Adding and removing attributes](#snippet-6)


<a name="snippet-1"></a> **Creating and using a simple Entity type** 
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

<a name="snippet-2"></a> **Filtering entities by type (using inheritance)**
```java
public interface Animal extends Entity{}
public interface FlyingAnimal extends Animal{}

...

jalse.streamEntitiesOfType(Animal.class).foreach(/* Feed */);
```

<a name="snippet-3"></a> **Creating an EntityListener**
```java
jalse.addEntityListener(new EntityListener() {

  public void entityKilled(EntityEvent event) {
    if (event.getEntity().isMarkedAsType(Evil.class)) {
      /* Spawn more */
    }
  }
});
```

<a name="snippet-4"></a> **Creating an AttributeListener**
```java
entity.addAttributeListener("danger", Attributes.BOOLEAN_TYPE, new AttributeListener<Boolean>(){

  public void attributeAdded(AttributeEvent<Boolean> event) {
    if (event.getValue()) {
      /* Run like hell */
    }
  }
});
```

<a name="snippet-5"></a> **Creating and scheduling an Action**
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

<a name="snippet-6"></a> **Adding and removing attributes**
```java
entity.setAttribute("falling", Attributes.BOOLEAN_TYPE, true);

...

entity.removeAttribute("falling", Attributes.BOOLEAN_TYPE);
entity.setAttribute("death", Attributes.newTypeOf(Date.class), new Date());
```
