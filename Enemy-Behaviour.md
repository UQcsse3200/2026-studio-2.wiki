## Introduction:
The Enemy Behaviour determines how an enemy responds and interacts with the player and its environment. The existing framework includes features such as wandering and chasing, which are implemented for enemies in EnemyFactory.java. To support multiple types, behaviour values are stored in the config files, allowing behaviours such as detection range, wander range, or chase distance to be altered for each distinct enemy type.

## Implementation:
To alter an enemy's behaviour, its values could be reconfigured in Enemies.json. This allows enemy types to have their own behaviour within the game without hardcoding the behaviour and making it universal for all enemy types:

<img width="260" height="332" alt="image" src="https://github.com/user-attachments/assets/67d2c5e5-9d8c-4532-a1b1-864825e1b252" />

These config values are called in `CreateEnemy(Entity, EnemyConfig)`

<img width="767" height="231" alt="image" src="https://github.com/user-attachments/assets/430e95cd-f8cd-4c7d-b1e0-d8d921f80742" />

Enemy behaviour will also change based on its attack style (chase/range), and its task will be determined based on its categorisation

<img width="759" height="118" alt="image" src="https://github.com/user-attachments/assets/9760d3d2-8d14-40fc-a0a3-e6faa3b8e012" />

## Flow Diagram

<img width="798" height="291" alt="image" src="https://github.com/user-attachments/assets/c6331c1b-c018-421d-b500-9c2abdab81df" />

## Testing:
Enemy behaviour is tested inside the game environment through observation. Various config values were used to test the enemy's detection range, chase distance and its attacking behaviour (stationary/continuous chase).




