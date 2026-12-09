# Chaos soak: 2026-11-05T17:34:36Z

seed **3821031176**, 22500 s planned, ran 22528 s; 96 faults planned (12 of each); label: 6h-main-1088f01

Replay: `sudo tests/chaos/soak.sh --seed 3821031176 --duration 22500 --each 12 --warmup 300 --cooldown 300 --files 240 --big 14`

| fault | injected | skipped | new main pid after (s, max) | every unit active after (s, max) |
|---|---|---|---|---|
| kill_edge | 12 | 0 | 1.3 | 1.3 |
| kill_ganesha | 12 | 0 | 2.4 | 2.4 |
| kill_smbd | 12 | 0 | - | 0.0 |
| kill_worker | 12 | 0 | 2.2 | 2.2 |
| crash_postgres | 12 | 0 | - | 0.0 |
| fill_disk | 12 | 0 | - | 0.0 |
| drop_network | 12 | 0 | - | 0.0 |
| restart_mid_fill | 12 | 0 | - | 0.0 |

| invariant | violations |
|---|---|
| zeros | 0 |
| wrong_bytes | 0 |
| enoent | 0 |
| lost_commit | 0 |
| recall | 0 |
| recovery | 0 |

Of the lost_commit violations, 0 had the edge daemon killed or restarted within the commit quiet period after the file's close (the detector gap: `edge/crates/omnifile-edge/src/nsync.rs` reconcile_dir leaves a new regular file to the detector, whose close event dies with the process).

| load | count |
|---|---|
| archive_error | 3 |
| archived | 467 |
| catalog_sync_error | 17 |
| delete_err:NT_STATUS_CONNECTION_REFUSED | 1 |
| delete_ok:nfs-v3 | 283 |
| delete_ok:nfs-v41 | 276 |
| delete_ok:nfs-v42 | 262 |
| delete_ok:smb | 167 |
| list_err:smb | 1 |
| listings | 2638 |
| listings:nfs | 2376 |
| listings:smb | 262 |
| read_err:smb:NT_STATUS_CONNECTION_REFUSED | 44 |
| read_err:smb:NT_STATUS_IO_DEVICE_ERROR | 2 |
| read_err:v3:EIO | 7 |
| read_err:v41:EIO | 4 |
| read_err:v42:EIO | 12 |
| read_ok:smb:archived | 2003 |
| read_ok:smb:filled | 4355 |
| read_ok:smb:unfilled | 396 |
| read_ok:v3:archived | 1680 |
| read_ok:v3:filled | 3620 |
| read_ok:v3:unfilled | 653 |
| read_ok:v41:archived | 1652 |
| read_ok:v41:filled | 3574 |
| read_ok:v41:unfilled | 720 |
| read_ok:v42:archived | 1676 |
| read_ok:v42:filled | 3594 |
| read_ok:v42:unfilled | 691 |
| recalls_seen | 683 |
| write_err:nfs-v3:ENOSPC | 7 |
| write_err:nfs-v41:ENOSPC | 7 |
| write_err:nfs-v42:ENOSPC | 5 |
| write_err:smb:NT_STATUS_CONNECTION_REFUSED | 3 |
| write_err:smb:NT_STATUS_DISK_FULL | 6 |
| write_ok:nfs-v3 | 516 |
| write_ok:nfs-v41 | 540 |
| write_ok:nfs-v42 | 485 |
| write_ok:smb | 248 |

| at the end | count |
|---|---|
| committed_and_hashed | 333 |
| deleted_stays_deleted | 988 |
| excluded:failed | 10 |
| placeholder_present | 333 |
| recall:available | 683 |

settle: `{"settled_s": 10.0}`

Errors by the fault active when they happened:

- fill_disk:read_err:smb:NT_STATUS_IO_DEVICE_ERROR: 1
- fill_disk:read_err:v3:EIO: 7
- fill_disk:read_err:v41:EIO: 3
- fill_disk:read_err:v42:EIO: 12
- fill_disk:write_err:ENOSPC: 19
- fill_disk:write_err:NT_STATUS_DISK_FULL: 6
- kill_smbd:read_err:smb:NT_STATUS_CONNECTION_REFUSED: 42
- kill_smbd:write_err:NT_STATUS_CONNECTION_REFUSED: 3
- restart_mid_fill:read_err:smb:NT_STATUS_CONNECTION_REFUSED: 2
- restart_mid_fill:read_err:smb:NT_STATUS_IO_DEVICE_ERROR: 1
- restart_mid_fill:read_err:v41:EIO: 1

Faults:

- `{"n": 1, "fault": "drop_network", "at_s": 300.9, "took_s": 82.5, "recovered_s": 0.0, "hold_s": 33.9, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 2, "fault": "kill_smbd", "at_s": 475.7, "took_s": 17.5, "recovered_s": 0.0, "hold_s": 17.3, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 3, "fault": "kill_ganesha", "at_s": 660.5, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "358835", "new_pid": "363307", "restarted_s": 2.1, "kill_t": 1793878208.182}`
- `{"n": 4, "fault": "kill_smbd", "at_s": 892.1, "took_s": 12.5, "recovered_s": 0.0, "hold_s": 12.4, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 5, "fault": "crash_postgres", "at_s": 1059.0, "took_s": 23.3, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 21.1, "start_rc": 0}`
- `{"n": 6, "fault": "kill_smbd", "at_s": 1205.6, "took_s": 19.6, "recovered_s": 0.0, "hold_s": 19.5, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 7, "fault": "fill_disk", "at_s": 1504.9, "took_s": 53.5, "recovered_s": 0.0, "hold_s": 53.5, "filled_gib": 62.3, "left_mib": 1}`
- `{"n": 8, "fault": "drop_network", "at_s": 1720.8, "took_s": 75.5, "recovered_s": 0.0, "hold_s": 33.2, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 9, "fault": "crash_postgres", "at_s": 2026.7, "took_s": 16.4, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 14.2, "start_rc": 0}`
- `{"n": 10, "fault": "drop_network", "at_s": 2203.5, "took_s": 23.2, "recovered_s": 0.0, "hold_s": 23.2, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 11, "fault": "restart_mid_fill", "at_s": 2380.1, "took_s": 9.5, "recovered_s": 0.0, "file": "wait/soak/big/b005.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.7, "restart_t": 1793879929.18, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 12, "fault": "restart_mid_fill", "at_s": 2588.1, "took_s": 9.7, "recovered_s": 0.0, "file": "wait/soak/big/b007.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.9, "restart_t": 1793880137.141, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 13, "fault": "crash_postgres", "at_s": 2869.5, "took_s": 30.2, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 28.0, "start_rc": 0}`
- `{"n": 14, "fault": "kill_smbd", "at_s": 3125.2, "took_s": 13.8, "recovered_s": 0.0, "hold_s": 13.7, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 15, "fault": "restart_mid_fill", "at_s": 3421.7, "took_s": 106.5, "recovered_s": 0.0, "file": "wait/soak/big/b006.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793880970.788, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": false, "err": "EIO"}}}`
- `{"n": 16, "fault": "kill_edge", "at_s": 3622.5, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "377187", "new_pid": "378260", "restarted_s": 1.3, "kill_t": 1793881170.13}`
- `{"n": 17, "fault": "restart_mid_fill", "at_s": 3914.4, "took_s": 9.6, "recovered_s": 0.0, "file": "wait/soak/big/b004.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793881463.447, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 18, "fault": "kill_worker", "at_s": 4117.4, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "358830", "new_pid": "380863", "restarted_s": 2.1, "kill_t": 1793881665.074}`
- `{"n": 19, "fault": "kill_edge", "at_s": 4372.0, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "379794", "new_pid": "382197", "restarted_s": 1.3, "kill_t": 1793881919.664}`
- `{"n": 20, "fault": "kill_ganesha", "at_s": 4582.7, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "379847", "new_pid": "383339", "restarted_s": 2.3, "kill_t": 1793882130.322}`
- `{"n": 21, "fault": "restart_mid_fill", "at_s": 4782.4, "took_s": 9.5, "recovered_s": 0.0, "file": "wait/soak/big/b003.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793882331.454, "readers": {"v41": {"ok": true, "err": null}, "v3": {"ok": true, "err": null}}}`
- `{"n": 22, "fault": "restart_mid_fill", "at_s": 4935.2, "took_s": 9.8, "recovered_s": 0.0, "file": "wait/soak/big/b004.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.7, "restart_t": 1793882484.251, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 23, "fault": "kill_smbd", "at_s": 5232.6, "took_s": 15.6, "recovered_s": 0.0, "hold_s": 15.5, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 24, "fault": "drop_network", "at_s": 5472.8, "took_s": 25.6, "recovered_s": 0.0, "hold_s": 25.5, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 25, "fault": "restart_mid_fill", "at_s": 5617.7, "took_s": 4.3, "recovered_s": 0.0, "file": "wait/soak/big/b006.bin", "filled_before_restart_mib": 76, "restart_after_s": 0.4, "restart_t": 1793883165.305, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 26, "fault": "kill_edge", "at_s": 5763.3, "took_s": 1.2, "recovered_s": 1.3, "old_pid": "388632", "new_pid": "389453", "restarted_s": 1.2, "kill_t": 1793883310.945}`
- `{"n": 27, "fault": "kill_worker", "at_s": 5982.0, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "380863", "new_pid": "390633", "restarted_s": 2.1, "kill_t": 1793883529.653}`
- `{"n": 28, "fault": "crash_postgres", "at_s": 6182.6, "took_s": 22.3, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 20.1, "start_rc": 0}`
- `{"n": 29, "fault": "kill_edge", "at_s": 6451.7, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "389453", "new_pid": "393006", "restarted_s": 1.3, "kill_t": 1793883999.326}`
- `{"n": 30, "fault": "kill_ganesha", "at_s": 6728.7, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "388684", "new_pid": "394441", "restarted_s": 2.3, "kill_t": 1793884276.312}`
- `{"n": 31, "fault": "fill_disk", "at_s": 7015.6, "took_s": 51.9, "recovered_s": 0.0, "hold_s": 51.9, "filled_gib": 61.94, "left_mib": 1}`
- `{"n": 32, "fault": "fill_disk", "at_s": 7214.9, "took_s": 67.5, "recovered_s": 0.0, "hold_s": 67.5, "filled_gib": 61.96, "left_mib": 1}`
- `{"n": 33, "fault": "fill_disk", "at_s": 7362.7, "took_s": 38.1, "recovered_s": 0.0, "hold_s": 38.1, "filled_gib": 61.95, "left_mib": 1}`
- `{"n": 34, "fault": "crash_postgres", "at_s": 7603.2, "took_s": 20.1, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 18.0, "start_rc": 0}`
- `{"n": 35, "fault": "kill_edge", "at_s": 7888.9, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "393006", "new_pid": "400166", "restarted_s": 1.3, "kill_t": 1793885436.561}`
- `{"n": 36, "fault": "kill_worker", "at_s": 8025.6, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "390633", "new_pid": "400939", "restarted_s": 2.1, "kill_t": 1793885573.268}`
- `{"n": 37, "fault": "kill_worker", "at_s": 8222.2, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "400939", "new_pid": "401974", "restarted_s": 2.1, "kill_t": 1793885769.886}`
- `{"n": 38, "fault": "kill_worker", "at_s": 8530.0, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "401974", "new_pid": "403534", "restarted_s": 2.1, "kill_t": 1793886077.646}`
- `{"n": 39, "fault": "kill_ganesha", "at_s": 8708.6, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "394441", "new_pid": "404459", "restarted_s": 2.1, "kill_t": 1793886256.199}`
- `{"n": 40, "fault": "crash_postgres", "at_s": 8922.1, "took_s": 31.2, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 29.0, "start_rc": 0}`
- `{"n": 41, "fault": "kill_ganesha", "at_s": 9102.5, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "404459", "new_pid": "406349", "restarted_s": 2.1, "kill_t": 1793886650.181}`
- `{"n": 42, "fault": "fill_disk", "at_s": 9299.2, "took_s": 73.4, "recovered_s": 0.0, "hold_s": 73.4, "filled_gib": 61.96, "left_mib": 1}`
- `{"n": 43, "fault": "fill_disk", "at_s": 9585.3, "took_s": 40.2, "recovered_s": 0.0, "hold_s": 40.2, "filled_gib": 61.94, "left_mib": 1}`
- `{"n": 44, "fault": "kill_edge", "at_s": 9778.0, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "400166", "new_pid": "409648", "restarted_s": 1.3, "kill_t": 1793887325.691}`
- `{"n": 45, "fault": "kill_ganesha", "at_s": 10041.3, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "406349", "new_pid": "411017", "restarted_s": 2.1, "kill_t": 1793887588.899}`
- `{"n": 46, "fault": "kill_edge", "at_s": 10180.9, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "409648", "new_pid": "411732", "restarted_s": 1.3, "kill_t": 1793887728.549}`
- `{"n": 47, "fault": "kill_smbd", "at_s": 10476.3, "took_s": 24.8, "recovered_s": 0.0, "hold_s": 24.7, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 48, "fault": "drop_network", "at_s": 10739.8, "took_s": 71.4, "recovered_s": 0.0, "hold_s": 37.8, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 49, "fault": "kill_worker", "at_s": 11001.9, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "403534", "new_pid": "433935", "restarted_s": 2.1, "kill_t": 1793888549.513}`
- `{"n": 50, "fault": "kill_smbd", "at_s": 11143.6, "took_s": 15.9, "recovered_s": 0.0, "hold_s": 15.8, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 51, "fault": "kill_worker", "at_s": 11451.6, "took_s": 2.2, "recovered_s": 2.2, "old_pid": "433935", "new_pid": "436186", "restarted_s": 2.2, "kill_t": 1793888999.214}`
- `{"n": 52, "fault": "fill_disk", "at_s": 11688.7, "took_s": 57.6, "recovered_s": 0.0, "hold_s": 57.6, "filled_gib": 61.9, "left_mib": 1}`
- `{"n": 53, "fault": "restart_mid_fill", "at_s": 11943.1, "took_s": 9.6, "recovered_s": 0.0, "file": "wait/soak/big/b008.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793889492.162, "readers": {"v41": {"ok": true, "err": null}, "v3": {"ok": true, "err": null}}}`
- `{"n": 54, "fault": "restart_mid_fill", "at_s": 12220.6, "took_s": 9.5, "recovered_s": 0.0, "file": "wait/soak/big/b008.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.9, "restart_t": 1793889769.663, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 55, "fault": "kill_ganesha", "at_s": 12495.1, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "440110", "new_pid": "441510", "restarted_s": 2.3, "kill_t": 1793890042.752}`
- `{"n": 56, "fault": "kill_worker", "at_s": 12648.1, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "436186", "new_pid": "442267", "restarted_s": 2.1, "kill_t": 1793890195.697}`
- `{"n": 57, "fault": "kill_ganesha", "at_s": 12934.2, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "441510", "new_pid": "443699", "restarted_s": 2.3, "kill_t": 1793890481.825}`
- `{"n": 58, "fault": "crash_postgres", "at_s": 13137.2, "took_s": 0.0, "recovered_s": 0.0, "mode": "one backend SIGKILL (Postgres's own crash restart)", "pid": "442294"}`
- `{"n": 59, "fault": "kill_ganesha", "at_s": 13414.2, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "443699", "new_pid": "446030", "restarted_s": 2.3, "kill_t": 1793890961.852}`
- `{"n": 60, "fault": "drop_network", "at_s": 13577.9, "took_s": 49.0, "recovered_s": 0.0, "hold_s": 48.9, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 61, "fault": "kill_worker", "at_s": 13892.5, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "442267", "new_pid": "448286", "restarted_s": 2.1, "kill_t": 1793891440.121}`
- `{"n": 62, "fault": "drop_network", "at_s": 14108.2, "took_s": 23.4, "recovered_s": 0.0, "hold_s": 23.4, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 63, "fault": "kill_ganesha", "at_s": 14366.6, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "446030", "new_pid": "450619", "restarted_s": 2.1, "kill_t": 1793891914.221}`
- `{"n": 64, "fault": "crash_postgres", "at_s": 14540.4, "took_s": 29.0, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 26.8, "start_rc": 0}`
- `{"n": 65, "fault": "kill_edge", "at_s": 14768.3, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "440056", "new_pid": "452781", "restarted_s": 1.3, "kill_t": 1793892315.961}`
- `{"n": 66, "fault": "kill_smbd", "at_s": 14915.1, "took_s": 10.1, "recovered_s": 0.0, "hold_s": 10.0, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 67, "fault": "restart_mid_fill", "at_s": 15088.8, "took_s": 9.8, "recovered_s": 0.0, "file": "wait/soak/big/b002.bin", "filled_before_restart_mib": 18, "restart_after_s": 2.0, "restart_t": 1793892637.812, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 68, "fault": "kill_worker", "at_s": 15278.3, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "448286", "new_pid": "455522", "restarted_s": 2.1, "kill_t": 1793892825.932}`
- `{"n": 69, "fault": "crash_postgres", "at_s": 15588.5, "took_s": 25.6, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 23.4, "start_rc": 0}`
- `{"n": 70, "fault": "crash_postgres", "at_s": 15793.7, "took_s": 8.2, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 6.0, "start_rc": 0}`
- `{"n": 71, "fault": "drop_network", "at_s": 15953.5, "took_s": 53.3, "recovered_s": 0.0, "hold_s": 53.3, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 72, "fault": "kill_smbd", "at_s": 16146.4, "took_s": 7.4, "recovered_s": 0.0, "hold_s": 7.3, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 73, "fault": "kill_edge", "at_s": 16385.5, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "454510", "new_pid": "460991", "restarted_s": 1.3, "kill_t": 1793893933.121}`
- `{"n": 74, "fault": "crash_postgres", "at_s": 16592.2, "took_s": 0.0, "recovered_s": 0.0, "mode": "one backend SIGKILL (Postgres's own crash restart)", "pid": "458075"}`
- `{"n": 75, "fault": "restart_mid_fill", "at_s": 16875.3, "took_s": 9.7, "recovered_s": 0.0, "file": "wait/soak/big/b003.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.9, "restart_t": 1793894424.411, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 76, "fault": "crash_postgres", "at_s": 17080.9, "took_s": 0.0, "recovered_s": 0.0, "mode": "one backend SIGKILL (Postgres's own crash restart)", "pid": "462174"}`
- `{"n": 77, "fault": "drop_network", "at_s": 17285.9, "took_s": 66.4, "recovered_s": 0.0, "hold_s": 24.3, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 78, "fault": "kill_worker", "at_s": 17572.0, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "455522", "new_pid": "467081", "restarted_s": 2.1, "kill_t": 1793895119.683}`
- `{"n": 79, "fault": "kill_smbd", "at_s": 17864.2, "took_s": 6.9, "recovered_s": 0.0, "hold_s": 6.8, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 80, "fault": "restart_mid_fill", "at_s": 18163.2, "took_s": 9.5, "recovered_s": 0.0, "file": "wait/soak/big/b013.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793895712.235, "readers": {"v41": {"ok": true, "err": null}, "v3": {"ok": true, "err": null}}}`
- `{"n": 81, "fault": "fill_disk", "at_s": 18438.6, "took_s": 42.3, "recovered_s": 0.0, "hold_s": 42.3, "filled_gib": 61.76, "left_mib": 2}`
- `{"n": 82, "fault": "kill_edge", "at_s": 18732.8, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "470020", "new_pid": "472878", "restarted_s": 1.3, "kill_t": 1793896280.399}`
- `{"n": 83, "fault": "drop_network", "at_s": 18905.4, "took_s": 39.4, "recovered_s": 0.0, "hold_s": 39.4, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 84, "fault": "kill_edge", "at_s": 19145.3, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "472878", "new_pid": "474994", "restarted_s": 1.3, "kill_t": 1793896692.93}`
- `{"n": 85, "fault": "fill_disk", "at_s": 19337.3, "took_s": 57.0, "recovered_s": 0.0, "hold_s": 57.0, "filled_gib": 61.76, "left_mib": 2}`
- `{"n": 86, "fault": "fill_disk", "at_s": 19576.7, "took_s": 86.0, "recovered_s": 0.0, "hold_s": 86.0, "filled_gib": 61.74, "left_mib": 2}`
- `{"n": 87, "fault": "fill_disk", "at_s": 19726.9, "took_s": 65.4, "recovered_s": 0.0, "hold_s": 65.4, "filled_gib": 61.76, "left_mib": 2}`
- `{"n": 88, "fault": "kill_edge", "at_s": 19990.8, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "474994", "new_pid": "479280", "restarted_s": 1.2, "kill_t": 1793897538.456}`
- `{"n": 89, "fault": "kill_smbd", "at_s": 20284.7, "took_s": 16.7, "recovered_s": 0.0, "hold_s": 16.6, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 90, "fault": "drop_network", "at_s": 20579.1, "took_s": 51.8, "recovered_s": 0.0, "hold_s": 51.7, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 91, "fault": "drop_network", "at_s": 20783.4, "took_s": 78.2, "recovered_s": 0.0, "hold_s": 52.9, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 92, "fault": "kill_ganesha", "at_s": 21098.1, "took_s": 2.4, "recovered_s": 2.4, "old_pid": "470073", "new_pid": "484760", "restarted_s": 2.4, "kill_t": 1793898645.772}`
- `{"n": 93, "fault": "kill_worker", "at_s": 21384.1, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "467081", "new_pid": "486125", "restarted_s": 2.1, "kill_t": 1793898931.764}`
- `{"n": 94, "fault": "kill_smbd", "at_s": 21610.7, "took_s": 24.1, "recovered_s": 0.0, "hold_s": 24.0, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 95, "fault": "kill_ganesha", "at_s": 21796.2, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "484760", "new_pid": "488153", "restarted_s": 2.3, "kill_t": 1793899343.823}`
- `{"n": 96, "fault": "fill_disk", "at_s": 22088.1, "took_s": 56.6, "recovered_s": 0.0, "hold_s": 56.6, "filled_gib": 61.7, "left_mib": 2}`

Violations (0):


**GREEN**: 0 violations, every fault at least 12 times; load at or above its minimums (nfs.write_ok=50,nfs.reads=100,nfs.unfilled=20,nfs.archived=10,nfs.listings=10,smb.write_ok=20,smb.reads=50,smb.unfilled=10,smb.archived=10,smb.listings=5,recalls=5).
