oUF_ArtifactPower displays the artifact power for the player's equipped artifact weapon as a status bar.

## Widget

`ArtifactPower` - A status bar to represent the artifact power bar.

## Options

- `.onAlpha` - Alpha value of the widget when it is mouse enabled and hovered. Defaults to 1.  
- `.offAlpha` - Alpha value of the widget when it is mouse enabled and not hovered. Defaults to 1.

## Notes

`OnEnter` and `OnLeave` script handlers to display a tooltip will be set on the widget if it is mouse enabled.

## Callbacks/Hooks

- `:PreUpdate(event)` - called before the element has been updated.  
  _Arguments:_  
  1. `self` - the ArtifactPower widget.  
  2. `event` - the event that triggered the update.  
- `:PostUpdate(event, show)` - called after the element has been updated.  
  _Arguments:_  
  1. `self` - the ArtifactPower widget.  `
  2. `event` - the event that triggered the update.  
  3. `show` - true if the element is shown, false else.  
- `Override(self, ...)` - used to completely override the internal update function. If not provided, the internal update function will update the widget.  
  _Arguments:_  
  1. `self` - the parent of the ArtifactPower widget.
  2. `...` - the event that triggered the update, the unit that the event was fired for and any further arguments returned by the event.  
- `OnEnter(self)` - the `OnEnter` script handler when the element is mouse enabled. Defaults to the internal function `ShowTooltip` if not provided.  
  _Arguments:_  
  1. `self` - the ArtifactPower widget.  
- `OnLeave(self)` - the `OnLeave` script handler when the element is mouse enabled. Defaults to the internal function `HideTooltip` if not provided.  
  _Arguments:_  
  1. `self` - the ArtifactPower widget.  

## Table-key entries

The element adds the following keys to the ArtifactPower widget table, which can be used for a custom tooltip or bar text.
 
- `.name` - the name of the equipped artifact weapon.  
- `.power` - the current value of the status bar.  
- `.powerForNextTrait` - the max value of the status bar. Use `powerForNextTrait - power` to calculate the power needed to learn the next trait.  
- `.totalPower` - the amount of unspent artifact power.  
- `.numTraitsLearnable` - the amount of artifact traits learnable with the amount of unspent power.  
- `.traitsLearned` - the number of traits the player has already purchased.  

## Example

```lua
-- Position and size
local ArtifactPower = CreateFrame("StatusBar", nil, self)
ArtifactPower:SetSize(200, 5)
ArtifactPower:SetPoint("TOP", self, "BOTTOM")

-- Enable the tooltip
ArtifactPower:EnableMouse(true)

-- Enable fading
ArtifactPower.offAlpha = 0

-- Add status bar text
local text = ArtifactPower:CreateFontString(nil, "OVERLAY")
text:SetPoint("CENTER")
text:SetFontObject(GameFontHighlight)
ArtifactPower.text = text

-- Update the status bar text
ArtifactPower.PostUpdate = function(self, event, isShown)
    if (not isShown) then return end

    self.text:SetFormattedText("%d / %d", self.totalPower, self.powerForNextTrait - self.power)
end

-- Register with oUF
self.ArtifactPower = ArtifactPower

```