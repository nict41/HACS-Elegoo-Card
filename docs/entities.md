# How entities are found

Entities from this integration are per-device with `has_entity_name`, so their
entity IDs depend on the name **you** gave the printer during setup. The card
therefore never matches on a hardcoded entity ID. It scopes every lookup to the
configured device and identifies each entity by, in order of preference:

1. its registry **`unique_id`**, which the integration builds as
   `f"{machine_id}_{key}"` — rename-proof, but readable only by admin users;
2. its **`translation_key`**, set on the enum sensors;
3. its **entity ID suffix**, matched against the key and against the key's known
   display-name slug (the two often differ — key `nozzle_temp` is named
   "Nozzle Temperature", key `box_fan` is named "Enclosure Fan").

Matches are scoped by domain and resolved longest-token-first, so near-collisions
like `sensor.*_bed_temperature` vs `number.*_target_bed_temp`, and
`sensor.*_print_speed` vs `select.*_print_speed`, land on the right entity.

If you are signed in as a non-admin user, step 1 is unavailable and the card
falls back to steps 2–3. Both paths are covered by the test suite.

## Recognised keys

Built against **elegoo_printer v2.12.2**, plus the spool sensors from the fork. Not every printer exposes every key.
Any of these can be pinned under [`entities`](../README.md#overriding-individual-entities), and
any key in the **Controls** row can be listed in [`confirm_actions`](../README.md#confirmations).

| Area          | Keys                                                                                                                        |
| ------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Status        | `current_status`, `print_status`, `print_error`, `current_print_error_status_reason`                                          |
| Job           | `filename`, `percent_complete`, `current_layer`, `total_layers`, `remaining_layers`, `current_ticks`, `total_ticks`, `ticks_remaining`, `begin_time`, `end_time` |
| Temperatures  | `nozzle_temp`, `bed_temp`, `temp_of_box`, `temp_of_uvled`, `vat_temp`, `vat_temp_target`                                      |
| Fans / speed  | `model_fan_speed`, `aux_fan_speed`, `box_fan_speed`, `print_speed_pct`                                                        |
| Connectivity  | `sdcp_status`, `ams_connected`, `video_stream_connected`, `video_stream_max`                                                                                                |
| Media         | `cover_image`, `chamber_camera`                                                                                               |
| Filament      | `active_filament_color`, `active_tray_id`, `a1..a4_color`, `a1..a4_name`, `a1..a4_attributes`, `a1..a4_remaining` (fork only)  |
| Controls      | `second_light`, `print_speed`, `target_nozzle_temp`, `target_bed_temp`, `pause_print`, `resume_print`, `stop_print`, `home_all`, `home_x`, `home_y`, `home_z`, `model_fan`, `auxiliary_fan`, `box_fan` |
