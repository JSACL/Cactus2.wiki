# View-Model
View-Model is a layer containing view-bound object.

The feature is that this have two directional references: references of view and presenter.
It is loosely coupled with the presenter and declaratively bound with the view.

All View-Model is to do is convert values and connect each other. Do not process values anymore.
It is only responsible for the mediation between presenter and view.

## Class for Unity
* [`EntityVM`](#EntityVM)
  * [`RigidbodyVM`](#RigidbodyVM)
    * [`HumanoidVM`](#HumanoidVM)
      * [`ControllerVM`](#ControllerVM)
* `UIVM`
  * [`CombatUIVM`](#CombatUIVM)
  * [`ItemListVM`](#ItemListVM)
  * [`ItemVM`](#ItemVM)


### EntityVM