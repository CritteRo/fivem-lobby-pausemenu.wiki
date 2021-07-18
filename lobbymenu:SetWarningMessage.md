# `lobbymenu:SetWarningMessage`

## Type: Event Trigger

## Usage: `TriggerEvent('lobbymenu:SetWarningMessage', _id, _showWarning, _warningTitle, _warningText, _warningRightText)`

## Params:
* `_id` :: Existing menu ID where you want your warning to show.
* `_showWarning` :: Toggle wether or non the warning should show. Bool.
* `_warningTitle` :: Warning title. String.
* `_warningText` :: Warning left text. String.
* `_warningRightText` :: Warning right text. String.

## Notes:
* Trigger this event again, with _showWarning as 'false' if you want to remove it from the menu.
* Menu text should be kept short.