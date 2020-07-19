Returns **True** if lock is in fact in that state.

`{{states.lock.frontdoor_deadbolt.attributes["lock_status"] == 'Auto re-lock'}}` 

Returns **False** if lock is in state 'Auto re-lock’

`{{states.lock.frontdoor_deadbolt.attributes["lock_status"] != 'Auto re-lock'}}` 

**Another way**:

Returns **True** if the last state was 'Unlocked with Keypad by user 1'.

`{{ (state_attr('lock.frontdoor_deadbolt', 'lock_status')) == 'Unlocked with Keypad by user 1' }}` 