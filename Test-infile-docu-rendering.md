 # Element: ArtifactPower

 Handles visibility and updating the artifact power bar.

 ### Widget

 `ArtifactPower` - A status bar to represent the artifact power bar.

 ### Options

   - `.onAlpha` - alpha value of the widget when it is mouse enabled and hovered.
   - `.offAlpha` - alpha value of the widget when it is mouse enabled and not hovered.

 ### Notes

 `OnEnter` and `OnLeave` handlers to display a tooltip will be set on the widget if it is mouse enabled.

 ### Examples

 ```lua
 -- Position and size
 local ArtifactPower = CreateFrame("StatusBar", nil, self)
 ArtifactPower:SetSize(200, 5)
 ArtifactPower:SetPoint("TOP", self, "BOTTOM")

 -- Enable the tooltip
 ArtifactPower:EnableMouse(true)

 -- Register with oUF
 self.ArtifactPower = ArtifactPower
 ```

 ### Callbacks

 #### `:PreUpdate(event)`

 Called before the element has been updated.

 **Arguments**

   1. `self`- the ArtifactPower element.
   2. `event` - the event that triggered the update.

 #### `:PostUpdate(event, show)`

 Called after the element has been updated.

 **Arguments**

   1. `self`- the ArtifactPower element.
   2. `event`- the event that triggered the update.
   3. `show`- true if the element is shown, false else.

 ### Hooks

 #### `Override(self, ...)`

 Used to completely override the internal update function. Removing the table key entry will make the element fall-back to its internal function again.

 **Arguments**

   1. `self` - the parent of the ArtifactPower widget.
   2. `...` - the event that triggered the update and the unit that the event was fired for.

 #### `OnEnter(self)`

 The OnEnter script handler when the element is mouse enabled.

 **Arguments**

   1. `self` - the ArtifactPower element.

 #### `OnLeave(self)`

 The OnLeave script handler when the element is mouse enabled.

 **Arguments**

   1. `self` - the ArtifactPower element.