# Element: oUF_ArtifactPower
Displays the artifact power for the player's equipped artifact weapon as a status bar.

## Widget

`ArtifactPower` - a status bar to represent the artifact power bar (StatusBar)

## Options

- `.onAlpha` - alpha value of the widget when it is mouse enabled and hovered. Defaults to 1 (number)[0-1]
- `.offAlpha` - alpha value of the widget when it is mouse enabled and not hovered. Defaults to 1 (number)[0-1]
- `.tooltipAnchor` - anchor point for the tooltip. Defaults to 'ANCHOR_BOTTOMRIGHT' (string)

## Attributes

The element adds the following keys to the ArtifactPower widget table, which can be used for a custom tooltip or bar text.
 
- `.name` - the name of the equipped artifact weapon (string)
- `.power` - the current value of the status bar (number)
- `.powerForNextTrait` - the max value of the status bar. Use `powerForNextTrait - power` to calculate the power needed to learn the next trait (number)
- `.totalPower` - the amount of unspent artifact power (number)
- `.numTraitsLearnable` - the number of artifact traits that could be purchased with the amount of unspent power (number)
- `.traitsLearned` - the number of traits the player has already purchased (number)

## Notes

`OnEnter` and `OnLeave` script handlers to display a tooltip will be set on the widget if it is mouse enabled.

## Callbacks/Hooks

**`:PreUpdate(event)`** - Called before the element has been updated.

_Arguments_
1. `self` - the ArtifactPower widget
2. `event` - the event that triggered the update (string)

**`:PostUpdate(event, show)`** - Called after the element has been updated.

_Arguments:_
1. `self` - the ArtifactPower widget.  `
2. `event` - the event that triggered the update (string)
3. `show` - true if the element is shown, false else (boolean

**`Override(self, ...)`** - Used to completely override the internal update function.

_Arguments:_
1. `self` - the parent of the ArtifactPower widget.
2. `...` - the event that triggered the update and the arguments accompanying it

**`OnEnter(self)`** - The `OnEnter` script handler when the element is mouse enabled.

_Arguments:_
1. `self` - the ArtifactPower widget

**`OnLeave(self)`** - The `OnLeave` script handler when the element is mouse enabled.

_Arguments:_
1. `self` - the ArtifactPower widget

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

    -- unspent power / missing power for next trait
    self.text:SetFormattedText("%d / %d", self.totalPower, self.powerForNextTrait - self.power)
end

-- Register with oUF
self.ArtifactPower = ArtifactPower
```