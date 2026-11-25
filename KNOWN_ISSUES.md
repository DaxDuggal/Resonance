# Known Issues / Review Notes
Generated from a full codebase review (2026-11-05). Not yet acted on except where noted.

## Fix later — confirmed bugs (in otherwise-good files, do not delete)

- **game.tscn: block_profile nulled on real enemies.** `MeleeGroundEnemy` and `MeleeGroundEnemy2` instances both have `block_profile = null` overridden at the instance level, disabling the whole block/posture system for melee enemies in the actual level (flying enemies are unaffected). Clear the override in the Inspector (or re-sync from the base scene) so they pick up `melee_default.tres` again.
- **game.tscn: DamageArea hazard tiles on the wrong physics layer.** The `DamageArea` TileMapLayer's TileSet is tagged `physics_layer_0/collision_layer = 272` (PogoSurface + generic "Hitbox" bit) instead of the dedicated Hazard bit (128) that the fall-boundary kill-zone elsewhere in the same scene correctly uses. Hazard tiles currently share a bit with enemy attack hitboxes, so the player's down-pogo attack (which masks for that Hitbox bit) will likely register hazard tiles as poggable. Fix the TileSet's physics layer collision_layer to 128.
- **start_menu.gd regression.** The Continue-from-save logic (checking `SaveManager.has_save()`) that was implemented earlier is gone; `_on_start_pressed` always force-starts a fresh game now. Needs re-adding.
- **Layer naming is backwards in project.godot (label-only fix, zero gameplay risk).** `[layer_names]` labels layer_4 as "PlayerHitbox" (bit 8) and layer_6 as "PlayerHurtbox" (bit 32), but actual usage is the opposite: the player's own damage-receiving `Hurtbox` node uses bit 8, and the player's attack-dealing hitboxes (AttackHitbox/AttackUpHitbox/AttackDownHitbox/SpecialHitbox) use bit 32. No code or scene references these two bits by *name* (only by raw number), and the numeric values are already internally consistent (enemy hurtboxes correctly mask for bit 32 to detect player attacks). So the fix is just to swap the two label strings in `project.godot`:
  - `2d_physics/layer_4="PlayerHitbox"` → `2d_physics/layer_4="PlayerHurtbox"`
  - `2d_physics/layer_6="PlayerHurtbox"` → `2d_physics/layer_6="PlayerHitbox"`
  Nothing else (no .tscn, no .gd) needs to change.

## Deferred — keep for later, no action yet

- **Camera2D + PhantomCamera2D both live under `player` in game.tscn.** The legacy `Camera2D` (hardcoded `limit_right=2496`/`limit_bottom=656`) plus `PhantomCameraHost` is required plumbing for Phantom Camera to render, not dead weight — but the hardcoded pixel limits look like a pre-CameraBorder leftover. Check they still agree with whatever CameraBorder/limit_target setup is meant to own level bounds now.
- **flying_enemy.gd dive attack may still have the knockback bug.** The rise-then-swoop fix only corrects when the enemy is too low before diving; it doesn't correct if knockback puts it above the rise target (`velocity.y` just holds at 0 in that case). The originally reported "knocked upward, dive doesn't reach" bug may still reproduce in that direction — needs in-game testing.
- **player.gd: `jump_speed_multiplier` double duty.** Controls both the jump-squat visual speed and gravity scaling during the rise (`jump_gravity_scale = jump_speed_multiplier * jump_speed_multiplier`) — one variable, two unrelated physical effects. Confusing coupling, not urgent.
- **player.gd: `_parried_hitbox_expirations` magic-number TTL.** Uses a flat 500ms TTL to reconcile the Hurtbox/ParryHurtbox double-detection instead of deriving it from the actual hitstop delay (~83ms, `enemy_hit_hitstop_frames = 5`). Works only because 500ms vastly overestimates the real delay — fragile to future tuning changes.
- **player.gd: inline bitwise layer check.** `_on_attack_hitbox_area_entered()` does `area.collision_layer & ENEMY_ATTACK_HITBOX_LAYER` inline to gate pogo-bounce recoil. Readability smell — should be a named helper function.
- **ui/hud.tscn placeholder text.** `HealthLabel`/`MeterLabel` have hardcoded text ("HP: 3 / 3", "Special: 0 / 3") — fine for WIP, needs live binding to actual player state eventually.
- **`core systems/` folder has a literal space in its name.** Works today, but is fragile against external tooling/scripts. Consider renaming to `core_systems` — high blast radius (touches project.godot autoloads + every script that references the path), so do this deliberately, not as a quick edit.
- **platforms.tscn — unclear purpose, not yet understood.** `AnimatableBody2D` with no `AnimationPlayer` anywhere in the scene. Not confirmed as a bug; revisit once its role in a level is clear.

## BT leaf scripts — likely wholesale redo planned

All 14 BT leaf condition/action scripts in `bt/` (`bt_at_ledge`, `bt_back_away`, `bt_chase_horizontal`, `bt_forward_blocked`, `bt_halt_horizontal`, `bt_hold_horizontal`, `bt_jump`, `bt_obstacle_too_tall`, `bt_player_in_range`, `bt_player_overhead`, `bt_player_too_close`, `bt_player_too_far`, `bt_turn_around`, `bt_walk`) plus the 4 generic attack leaves (`bt_basic_attack`, `bt_basic_attack_ready`, `bt_special_attack`, `bt_special_attack_ready`) were reviewed and found clean (no bugs). Owner plans to redo the BT system anyway, so expect most of this folder to be deleted/rewritten in a future pass. NOT deleted yet — both `melee_ground_enemy.tscn` and `flying_enemy.tscn` have `BehaviorTree` sub-resources that reference these exact script paths; deleting them now would break those scenes' AI until the trees are rebuilt.

## Deleted this pass (see chat for full list)

- `ui/settings_menu.gd` (unedited duplicate of start_menu stub)
- `ui/win_screen.gd` (unedited default Godot template)
- `world/win_trigger.gd` (unedited default Godot template)
- `TODO_ORDERED.md` (stale, didn't reflect current project state)
- `higgsfield_sprite_test.py` (stray root file)
- `demo/` folder (LimboAI's bundled demo project, not game content)
