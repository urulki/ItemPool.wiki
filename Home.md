# Explanation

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
- The ReturnToPool disable the specified GameObject. (We say that it is in the pool)

Next Step the Entity script.

![](https://image.noelshack.com/fichiers/2019/46/2/1573571115-entity.png)

-The RequireComponent is used to force the presence of a required component (a rigidbody in our case) on the object where we put the script on.
- We obviously need a reference to it's own rigidbody.
- And we add an ID in case we need it.

The OnEnable method : 

- We Add an impulse to make the GameObject move when out of pool. (this is an exemple of what we can do with pooled objects)

The OnTriggerEnter method : 

- if two entities collides those entities return to the pool

Now we'll explore the GameManager

![](https://image.noelshack.com/fichiers/2019/46/3/1573634751-gamemanager-part-1.png)

The variables : 

- Pref -> the reference of the S.O containing all the presets.
- SpawnInterval -> the float driving the spawn timer.
- _timer -> the float incremented which will be used for timer's check.
- Spawners -> the list of spawners where we'll make the pooled objects out when unpool.
- _instance1 and instance2 -> the GameObjects where we'll store the unpooled object in The Spawner method.
- Finished -> the boolean driving the access to the Spawner method's content.

In the Start method : 

- Set the default value of finished to false. (you can do it directly in the variable declaration)
- Calling The GetPool method with the ObjectPool singleton to create a pool to make it parent of all the pool's objects.

The FixedUpdate method : 

We uuse a FixedUpdate to use the update driven by Time.deltaTime instead of CPU speed.

- We increment _timer with Time.deltaTime
- if the _timer variable get up to the chosen SpawnInterval set Finished to false and call the Spawner method

![](https://image.noelshack.com/fichiers/2019/46/3/1573634751-gamemanager-part-2.png)

The Spawner method : 

- Firstly we reset the _timer variable.
- We unpool two GameObject and assign them to _instance1 and _instance2.
- We call the SetupInstance method for each GameObjects.
- When the treatment is done we set Finished to true.

The SetupInstance method : 

- We put the given GameObject at the position of a random spawner.
- We enable the given GameObject.

The last thing to see is the SpawnPref : 

![](https://image.noelshack.com/fichiers/2019/46/3/1573637211-spawnpref.png)

The SpawnPref is a ScriptableObject, a Data file stored in project window, its variables values are keep everytime even if we modify them in play mode.

- We use CreateAssetMenu so we can create it as we create a material or any other Projects assets.
- It take a list of entities which are those we want to pool.
_ Finally it also take the number of instance we want.