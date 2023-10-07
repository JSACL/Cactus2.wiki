# Presenter
Presenter is a layer containing graphical objects. It includes UI, player presenter, witch is adaptor between player model and player view model.

**Caution**: Hereafter, "presenter" will be abbreviated as "pter".

## Interfaces
* [`IEntityPter`](#IEntityPter)
  * [`IRigidbodyPter`](#IRigidbodyPter)
* [`IHumanoidPter`](#IHumanoidPter)
  * `IHeadPter`
  * `IFootPter`
  * [`IControllerPter`](#IControllerPter)
* [`UIPter`](#IUIPter)
  * [`ICombatUIPter`](#ICombatUIPter)
  * [`IItemPter`](#IItemPter)
    * `WeaponPter`
  * `IStatusGaugePter`
* [`IGroundPter`](#IGroundPter)
* [`IScenePter`](#IScenePter)
* [`IListPter`](#IListPter)

### IEntityPter
時空間座標を顕します。
Presenter for coordinates in space and time.

### IRigidbodyPter
時空間座標・速度を顕し、座標変位を均します。
Presenter for coordinates in space and time. It smoothes the coordinates.

### IHumanoidPter
所作を顕します、`IHeadPter`・`IFootPter`を有ちます。

### IControllerPter
操作を候ちます。

### IUIPter
位置を顕します。

### ICombatUIPter
戦闘画面を顕し、`IStatusGaugePter`・`IItemListPter`を有ちます。

### IItemPter
所持品を顕します。

### IGroundPter
地面を顕します。

### IScenePter
世界を顕します。

### IListPter
リストを顕します。