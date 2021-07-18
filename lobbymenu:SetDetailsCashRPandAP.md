# `lobbymenu:SetDetailsCashRPandAP`

## Type: Event Trigger

## Usage: `TriggerEvent('lobbymenu:SetDetailsCashRPandAP', _id, _cashValue, _rpValue, _apValue)`

## Params:
* `_id` :: Existing menu ID that you want to modify
* `_cashValue` :: Value that you want to show next to the $ icon. Number or String.
* `_rpValue` :: Value that you want to show next to the RP icon. Number or String.
* `_apValue` :: Value that you want to show next to the AP icon. Number or String.

## Notes:
* Setting any value to 0 will disable it.
* You cannot change the order of the icons.