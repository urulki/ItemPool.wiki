# WIP

Welcome to the ItemPool wiki!

We'll See how an ItemPool is working.

An ItemPool is an alternative for the Instantiate and Destroy methods, because the destroy method add garbage in the garbage collector and may provide lags by enable and disable object instead of destroying them.

Let's Start !

We start by explore the ObjectPool script.

![](https://image.noelshack.com/fichiers/2019/46/2/1573571115-objectpool-part-1.png)

To make this scripts we need some variables :

- SharedInstance : is a singleton of ObjectPool script to access it from anywhere we need.
- PooledObjects : is a list of Entity (See Below) where we'll store the object in the pool.
- ObjectsToPool : is the list where we'll put the prefabs of the Entities we want to instantiate.
- AmountOfInstance : is an int who tell the number of instance needed in the pool.

The Start method : 
- We instantiate random entities from the ObjectsToPool the number of time given by AmountOfInstance.

![](https://image.noelshack.com/fichiers/2019/46/2/1573571115-objectpool-part-2.png)

The GetPool method : 

- We declare 2 temporary variables : 1 GameObject and 1 ObjectPool.
- We check if we are in the Editor
- Then we check if an Object named Pool exist : 
     1. If it exists we check if this object have the script ObjectPool on it if it haven't it add it.
     2. If it doesn't exist we create it and put the ObjectPool Script on it.

![](https://image.noelshack.com/fichiers/2019/46/2/1573571136-objectpool-part-3.png)

- The SetNewPool method take the info needed for the pool setup in the Spawnpref. (see below)
- The ReturnToPool unactive the specified GameObject. (We say that it is in the pool)

Next Step the Entity script.

![](https://image.noelshack.com/fichiers/2019/46/2/1573571115-entity.png)

-The RequireComponent is used to force the presence of a required component (a rigidbody in our case) on the object where we put the script on.
- We obviously need a reference to it's own rigidbody.
- And we add an ID in case we need it.