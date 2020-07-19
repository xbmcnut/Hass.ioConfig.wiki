`{{states.lock.frontdoor_deadbolt.attributes["lock_status"] == 'Auto re-lock'}}` returns **True** if lock is in fact in that state.

`{{states.lock.frontdoor_deadbolt.attributes["lock_status"] != 'Auto re-lock'}}` returns **False** if lock is in state 'Auto re-lock’

**Another way**:

`{{ (state_attr('lock.frontdoor_deadbolt', 'lock_status')) == 'Unlocked with Keypad by user 1' }}` returns **True** if the last state was 'Unlocked with Keypad by user 1'.
