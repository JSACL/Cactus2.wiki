# Model
Model is a layer containing model of real objects. It includes players, grounds, houses and weapons.

## Interface
* [`ITransitory`](#ITransitory)
* [`IEntity`](#IEntity)
* [`IAnimal`](#IAnimal)
  * [`IHumanoid`](#IHumanoid)
    * [`IPlayer`](#IPlayer)
* [`IGround`](#IGround)
* [`IReferee`](#IReferee)
* [`IScene`](#IScene)

### ITransitory
時間上物体。

### IEntity
時空間上物体。

### IAnimal
動物。

### IHumanoid
足・顔を有つ動物。

### IPlayer
足・顔・目を有つ動物。

### IGround
地面。

### IReferee
審判。各権限に基づいて、命令の是非を告げます。

### IScene
世界。他のオブジェクトによって参照されないが、影響を及ぼしうるものを参照します。