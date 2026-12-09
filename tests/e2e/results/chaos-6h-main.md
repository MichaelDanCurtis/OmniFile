# Chaos soak: 2026-11-05T10:05:10Z

seed **597205368**, 22500 s planned, ran 22528 s; 96 faults planned (12 of each); label: 6h-main

Replay: `sudo tests/chaos/soak.sh --seed 597205368 --duration 22500 --each 12 --warmup 300 --cooldown 300 --files 240 --big 14`

| fault | injected | skipped | new main pid after (s, max) | every unit active after (s, max) |
|---|---|---|---|---|
| kill_edge | 12 | 0 | 1.3 | 1.3 |
| kill_ganesha | 12 | 0 | 2.3 | 2.3 |
| kill_smbd | 12 | 0 | - | 0.0 |
| kill_worker | 12 | 0 | 2.1 | 2.1 |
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
| recall | 4 |
| recovery | 0 |

Of the lost_commit violations, 0 had the edge daemon killed or restarted within the commit quiet period after the file's close (the detector gap: `edge/crates/omnifile-edge/src/nsync.rs` reconcile_dir leaves a new regular file to the detector, whose close event dies with the process).

| load | count |
|---|---|
| archive_error | 4 |
| archived | 480 |
| catalog_sync_error | 13 |
| delete_err:NT_STATUS_CONNECTION_REFUSED | 3 |
| delete_ok:nfs-v3 | 271 |
| delete_ok:nfs-v41 | 264 |
| delete_ok:nfs-v42 | 281 |
| delete_ok:smb | 163 |
| list_err:smb | 2 |
| listings | 2687 |
| listings:nfs | 2421 |
| listings:smb | 266 |
| read_err:smb:NT_STATUS_CONNECTION_REFUSED | 43 |
| read_err:smb:NT_STATUS_IO_DEVICE_ERROR | 2 |
| read_err:v3:EIO | 15 |
| read_err:v41:EIO | 8 |
| read_err:v42:EIO | 3 |
| read_ok:smb:archived | 2207 |
| read_ok:smb:filled | 4455 |
| read_ok:smb:unfilled | 332 |
| read_ok:v3:archived | 1833 |
| read_ok:v3:filled | 3599 |
| read_ok:v3:unfilled | 702 |
| read_ok:v41:archived | 1893 |
| read_ok:v41:filled | 3606 |
| read_ok:v41:unfilled | 682 |
| read_ok:v42:archived | 1843 |
| read_ok:v42:filled | 3608 |
| read_ok:v42:unfilled | 663 |
| recalls_seen | 612 |
| write_err:nfs-v41:ENOSPC | 1 |
| write_err:nfs-v42:ENOSPC | 4 |
| write_err:smb:NT_STATUS_CONNECTION_REFUSED | 2 |
| write_err:smb:NT_STATUS_DISK_FULL | 5 |
| write_ok:nfs-v3 | 501 |
| write_ok:nfs-v41 | 524 |
| write_ok:nfs-v42 | 510 |
| write_ok:smb | 246 |

| at the end | count |
|---|---|
| committed_and_hashed | 333 |
| deleted_stays_deleted | 979 |
| excluded:failed | 10 |
| placeholder_present | 333 |
| recall:available | 608 |
| recall:failed | 4 |

settle: `{"settled_s": 10.0}`

Errors by the fault active when they happened:

- fill_disk:read_err:smb:NT_STATUS_IO_DEVICE_ERROR: 2
- fill_disk:read_err:v3:EIO: 15
- fill_disk:read_err:v41:EIO: 8
- fill_disk:read_err:v42:EIO: 3
- fill_disk:write_err:ENOSPC: 5
- fill_disk:write_err:NT_STATUS_DISK_FULL: 5
- kill_smbd:read_err:smb:NT_STATUS_CONNECTION_REFUSED: 41
- kill_smbd:write_err:NT_STATUS_CONNECTION_REFUSED: 2
- restart_mid_fill:read_err:smb:NT_STATUS_CONNECTION_REFUSED: 2

Faults:

- `{"n": 1, "fault": "kill_ganesha", "at_s": 300.6, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "224498", "new_pid": "227445", "restarted_s": 2.1, "kill_t": 1793850883.203}`
- `{"n": 2, "fault": "fill_disk", "at_s": 500.4, "took_s": 48.2, "recovered_s": 0.0, "hold_s": 48.2, "filled_gib": 62.45, "left_mib": 1}`
- `{"n": 3, "fault": "crash_postgres", "at_s": 777.5, "took_s": 0.0, "recovered_s": 0.0, "mode": "one backend SIGKILL (Postgres's own crash restart)", "pid": "224536"}`
- `{"n": 4, "fault": "restart_mid_fill", "at_s": 978.3, "took_s": 9.7, "recovered_s": 0.0, "file": "wait/soak/big/b014.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.9, "restart_t": 1793851562.414, "readers": {"v41": {"ok": true, "err": null}, "v3": {"ok": true, "err": null}}}`
- `{"n": 5, "fault": "drop_network", "at_s": 1208.9, "took_s": 73.6, "recovered_s": 0.0, "hold_s": 28.1, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 6, "fault": "drop_network", "at_s": 1480.3, "took_s": 77.2, "recovered_s": 0.0, "hold_s": 21.0, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 7, "fault": "kill_edge", "at_s": 1751.3, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "230777", "new_pid": "234660", "restarted_s": 1.3, "kill_t": 1793852333.906}`
- `{"n": 8, "fault": "restart_mid_fill", "at_s": 1978.5, "took_s": 9.9, "recovered_s": 0.0, "file": "wait/soak/big/b005.bin", "filled_before_restart_mib": 18, "restart_after_s": 2.2, "restart_t": 1793852562.732, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 9, "fault": "kill_worker", "at_s": 2271.3, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "224493", "new_pid": "237306", "restarted_s": 2.1, "kill_t": 1793852853.986}`
- `{"n": 10, "fault": "kill_edge", "at_s": 2542.1, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "235870", "new_pid": "238657", "restarted_s": 1.2, "kill_t": 1793853124.723}`
- `{"n": 11, "fault": "drop_network", "at_s": 2729.9, "took_s": 54.2, "recovered_s": 0.0, "hold_s": 54.2, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 12, "fault": "kill_smbd", "at_s": 2996.5, "took_s": 24.2, "recovered_s": 0.0, "hold_s": 24.1, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 13, "fault": "kill_edge", "at_s": 3148.1, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "238657", "new_pid": "241745", "restarted_s": 1.3, "kill_t": 1793853730.769}`
- `{"n": 14, "fault": "kill_edge", "at_s": 3322.8, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "241745", "new_pid": "242669", "restarted_s": 1.3, "kill_t": 1793853905.463}`
- `{"n": 15, "fault": "fill_disk", "at_s": 3525.5, "took_s": 85.3, "recovered_s": 0.0, "hold_s": 85.3, "filled_gib": 62.13, "left_mib": 1}`
- `{"n": 16, "fault": "fill_disk", "at_s": 3835.3, "took_s": 44.8, "recovered_s": 0.0, "hold_s": 44.7, "filled_gib": 62.1, "left_mib": 1}`
- `{"n": 17, "fault": "restart_mid_fill", "at_s": 4081.6, "took_s": 9.5, "recovered_s": 0.0, "file": "wait/soak/big/b003.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.9, "restart_t": 1793854665.645, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 18, "fault": "kill_ganesha", "at_s": 4392.7, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "246551", "new_pid": "248114", "restarted_s": 2.1, "kill_t": 1793854975.356}`
- `{"n": 19, "fault": "drop_network", "at_s": 4549.2, "took_s": 54.3, "recovered_s": 0.0, "hold_s": 54.3, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 20, "fault": "restart_mid_fill", "at_s": 4743.9, "took_s": 9.5, "recovered_s": 0.0, "file": "wait/soak/big/b010.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793855327.947, "readers": {"v41": {"ok": true, "err": null}, "v3": {"ok": true, "err": null}}}`
- `{"n": 21, "fault": "kill_worker", "at_s": 5042.1, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "237306", "new_pid": "251320", "restarted_s": 2.1, "kill_t": 1793855624.744}`
- `{"n": 22, "fault": "crash_postgres", "at_s": 5189.5, "took_s": 19.0, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 16.8, "start_rc": 0}`
- `{"n": 23, "fault": "restart_mid_fill", "at_s": 5408.1, "took_s": 9.5, "recovered_s": 0.0, "file": "wait/soak/big/b009.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.9, "restart_t": 1793855992.143, "readers": {"v41": {"ok": true, "err": null}, "v3": {"ok": true, "err": null}}}`
- `{"n": 24, "fault": "restart_mid_fill", "at_s": 5614.1, "took_s": 9.6, "recovered_s": 0.0, "file": "wait/soak/big/b002.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.7, "restart_t": 1793856198.174, "readers": {"v41": {"ok": true, "err": null}, "v3": {"ok": true, "err": null}}}`
- `{"n": 25, "fault": "drop_network", "at_s": 5795.1, "took_s": 59.7, "recovered_s": 0.0, "hold_s": 23.5, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 26, "fault": "drop_network", "at_s": 6026.3, "took_s": 51.4, "recovered_s": 0.0, "hold_s": 51.4, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 27, "fault": "fill_disk", "at_s": 6333.3, "took_s": 64.3, "recovered_s": 0.0, "hold_s": 64.3, "filled_gib": 62.07, "left_mib": 1}`
- `{"n": 28, "fault": "crash_postgres", "at_s": 6469.8, "took_s": 0.0, "recovered_s": 0.0, "mode": "one backend SIGKILL (Postgres's own crash restart)", "pid": "252158"}`
- `{"n": 29, "fault": "crash_postgres", "at_s": 6690.4, "took_s": 0.0, "recovered_s": 0.0, "mode": "one backend SIGKILL (Postgres's own crash restart)", "pid": "258526"}`
- `{"n": 30, "fault": "fill_disk", "at_s": 6891.2, "took_s": 32.0, "recovered_s": 0.0, "hold_s": 32.0, "filled_gib": 62.11, "left_mib": 1}`
- `{"n": 31, "fault": "kill_ganesha", "at_s": 7197.0, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "254333", "new_pid": "262065", "restarted_s": 2.3, "kill_t": 1793857779.663}`
- `{"n": 32, "fault": "fill_disk", "at_s": 7472.9, "took_s": 52.8, "recovered_s": 0.0, "hold_s": 52.8, "filled_gib": 62.11, "left_mib": 1}`
- `{"n": 33, "fault": "kill_smbd", "at_s": 7637.0, "took_s": 6.0, "recovered_s": 0.0, "hold_s": 5.9, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 34, "fault": "kill_ganesha", "at_s": 7847.5, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "262065", "new_pid": "265271", "restarted_s": 2.3, "kill_t": 1793858430.143}`
- `{"n": 35, "fault": "kill_smbd", "at_s": 7992.1, "took_s": 13.6, "recovered_s": 0.0, "hold_s": 13.5, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 36, "fault": "kill_smbd", "at_s": 8203.2, "took_s": 20.2, "recovered_s": 0.0, "hold_s": 20.1, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 37, "fault": "drop_network", "at_s": 8379.7, "took_s": 47.0, "recovered_s": 0.0, "hold_s": 47.0, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 38, "fault": "fill_disk", "at_s": 8572.1, "took_s": 40.7, "recovered_s": 0.0, "hold_s": 40.7, "filled_gib": 62.14, "left_mib": 1}`
- `{"n": 39, "fault": "kill_ganesha", "at_s": 8794.3, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "265271", "new_pid": "269773", "restarted_s": 2.1, "kill_t": 1793859376.98}`
- `{"n": 40, "fault": "kill_worker", "at_s": 8998.9, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "251320", "new_pid": "270740", "restarted_s": 2.1, "kill_t": 1793859581.572}`
- `{"n": 41, "fault": "fill_disk", "at_s": 9285.7, "took_s": 43.9, "recovered_s": 0.0, "hold_s": 43.9, "filled_gib": 62.13, "left_mib": 1}`
- `{"n": 42, "fault": "drop_network", "at_s": 9427.9, "took_s": 60.8, "recovered_s": 0.0, "hold_s": 36.4, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 43, "fault": "kill_edge", "at_s": 9615.0, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "254278", "new_pid": "273724", "restarted_s": 1.2, "kill_t": 1793860197.689}`
- `{"n": 44, "fault": "kill_worker", "at_s": 9924.3, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "270740", "new_pid": "275323", "restarted_s": 2.1, "kill_t": 1793860506.944}`
- `{"n": 45, "fault": "crash_postgres", "at_s": 10165.1, "took_s": 21.9, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 19.8, "start_rc": 0}`
- `{"n": 46, "fault": "kill_ganesha", "at_s": 10364.5, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "269773", "new_pid": "277474", "restarted_s": 2.1, "kill_t": 1793860947.194}`
- `{"n": 47, "fault": "kill_smbd", "at_s": 10601.2, "took_s": 13.7, "recovered_s": 0.0, "hold_s": 13.6, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 48, "fault": "kill_smbd", "at_s": 10817.4, "took_s": 5.3, "recovered_s": 0.0, "hold_s": 5.2, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 49, "fault": "kill_smbd", "at_s": 11118.4, "took_s": 17.1, "recovered_s": 0.0, "hold_s": 17.0, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 50, "fault": "kill_edge", "at_s": 11281.8, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "273724", "new_pid": "281983", "restarted_s": 1.3, "kill_t": 1793861864.497}`
- `{"n": 51, "fault": "restart_mid_fill", "at_s": 11530.6, "took_s": 9.5, "recovered_s": 0.0, "file": "wait/soak/big/b010.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793862114.696, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 52, "fault": "kill_ganesha", "at_s": 11799.7, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "283329", "new_pid": "284655", "restarted_s": 2.3, "kill_t": 1793862382.365}`
- `{"n": 53, "fault": "kill_edge", "at_s": 12039.7, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "283277", "new_pid": "285826", "restarted_s": 1.3, "kill_t": 1793862622.313}`
- `{"n": 54, "fault": "fill_disk", "at_s": 12286.4, "took_s": 66.9, "recovered_s": 0.0, "hold_s": 66.9, "filled_gib": 62.07, "left_mib": 1}`
- `{"n": 55, "fault": "kill_ganesha", "at_s": 12434.6, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "284655", "new_pid": "287828", "restarted_s": 2.1, "kill_t": 1793863017.208}`
- `{"n": 56, "fault": "kill_edge", "at_s": 12590.0, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "285826", "new_pid": "288543", "restarted_s": 1.2, "kill_t": 1793863172.657}`
- `{"n": 57, "fault": "restart_mid_fill", "at_s": 12783.7, "took_s": 10.0, "recovered_s": 0.0, "file": "wait/soak/big/b002.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.9, "restart_t": 1793863367.753, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 58, "fault": "kill_ganesha", "at_s": 13043.6, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "289658", "new_pid": "290914", "restarted_s": 2.1, "kill_t": 1793863626.218}`
- `{"n": 59, "fault": "crash_postgres", "at_s": 13266.6, "took_s": 14.0, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 11.8, "start_rc": 0}`
- `{"n": 60, "fault": "kill_worker", "at_s": 13520.5, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "275323", "new_pid": "293200", "restarted_s": 2.1, "kill_t": 1793864103.184}`
- `{"n": 61, "fault": "fill_disk", "at_s": 13780.7, "took_s": 73.7, "recovered_s": 0.0, "hold_s": 73.7, "filled_gib": 61.93, "left_mib": 2}`
- `{"n": 62, "fault": "kill_worker", "at_s": 13979.9, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "293200", "new_pid": "295508", "restarted_s": 2.1, "kill_t": 1793864562.577}`
- `{"n": 63, "fault": "crash_postgres", "at_s": 14233.9, "took_s": 29.9, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 27.8, "start_rc": 0}`
- `{"n": 64, "fault": "kill_worker", "at_s": 14497.8, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "295508", "new_pid": "298044", "restarted_s": 2.1, "kill_t": 1793865080.502}`
- `{"n": 65, "fault": "kill_ganesha", "at_s": 14806.1, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "290914", "new_pid": "299558", "restarted_s": 2.1, "kill_t": 1793865388.712}`
- `{"n": 66, "fault": "crash_postgres", "at_s": 14966.8, "took_s": 28.3, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 26.1, "start_rc": 0}`
- `{"n": 67, "fault": "kill_smbd", "at_s": 15269.1, "took_s": 14.7, "recovered_s": 0.0, "hold_s": 14.6, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 68, "fault": "kill_worker", "at_s": 15502.7, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "298044", "new_pid": "302929", "restarted_s": 2.1, "kill_t": 1793866085.388}`
- `{"n": 69, "fault": "fill_disk", "at_s": 15713.7, "took_s": 46.1, "recovered_s": 0.0, "hold_s": 46.1, "filled_gib": 61.89, "left_mib": 2}`
- `{"n": 70, "fault": "crash_postgres", "at_s": 16014.8, "took_s": 18.3, "recovered_s": 0.0, "mode": "cluster SIGKILL, started again", "hold_s": 16.1, "start_rc": 0}`
- `{"n": 71, "fault": "drop_network", "at_s": 16319.2, "took_s": 67.0, "recovered_s": 0.0, "hold_s": 28.5, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 72, "fault": "kill_worker", "at_s": 16505.8, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "302929", "new_pid": "307772", "restarted_s": 2.1, "kill_t": 1793867088.423}`
- `{"n": 73, "fault": "kill_edge", "at_s": 16747.9, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "289605", "new_pid": "308999", "restarted_s": 1.3, "kill_t": 1793867330.51}`
- `{"n": 74, "fault": "fill_disk", "at_s": 16999.0, "took_s": 30.1, "recovered_s": 0.0, "hold_s": 30.1, "filled_gib": 61.89, "left_mib": 2}`
- `{"n": 75, "fault": "restart_mid_fill", "at_s": 17302.1, "took_s": 9.8, "recovered_s": 0.0, "file": "wait/soak/big/b007.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.9, "restart_t": 1793867886.219, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 76, "fault": "crash_postgres", "at_s": 17602.9, "took_s": 0.0, "recovered_s": 0.0, "mode": "one backend SIGKILL (Postgres's own crash restart)", "pid": "305462"}`
- `{"n": 77, "fault": "kill_edge", "at_s": 17828.8, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "311771", "new_pid": "314407", "restarted_s": 1.2, "kill_t": 1793868411.453}`
- `{"n": 78, "fault": "crash_postgres", "at_s": 18055.9, "took_s": 0.0, "recovered_s": 0.0, "mode": "one backend SIGKILL (Postgres's own crash restart)", "pid": "313295"}`
- `{"n": 79, "fault": "kill_worker", "at_s": 18202.5, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "307772", "new_pid": "316367", "restarted_s": 2.1, "kill_t": 1793868785.122}`
- `{"n": 80, "fault": "restart_mid_fill", "at_s": 18496.7, "took_s": 9.5, "recovered_s": 0.0, "file": "wait/soak/big/b012.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793869080.747, "readers": {"v41": {"ok": true, "err": null}, "v3": {"ok": true, "err": null}}}`
- `{"n": 81, "fault": "kill_smbd", "at_s": 18691.9, "took_s": 19.6, "recovered_s": 0.0, "hold_s": 19.5, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 82, "fault": "kill_ganesha", "at_s": 18971.5, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "317902", "new_pid": "320224", "restarted_s": 2.1, "kill_t": 1793869554.176}`
- `{"n": 83, "fault": "kill_worker", "at_s": 19285.7, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "316367", "new_pid": "321685", "restarted_s": 2.1, "kill_t": 1793869868.397}`
- `{"n": 84, "fault": "kill_smbd", "at_s": 19558.8, "took_s": 25.1, "recovered_s": 0.0, "hold_s": 25.0, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 85, "fault": "kill_ganesha", "at_s": 19702.4, "took_s": 2.3, "recovered_s": 2.3, "old_pid": "320224", "new_pid": "323719", "restarted_s": 2.3, "kill_t": 1793870285.038}`
- `{"n": 86, "fault": "kill_smbd", "at_s": 19851.3, "took_s": 7.6, "recovered_s": 0.0, "hold_s": 7.5, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 87, "fault": "kill_edge", "at_s": 20164.2, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "317846", "new_pid": "325947", "restarted_s": 1.2, "kill_t": 1793870746.856}`
- `{"n": 88, "fault": "kill_edge", "at_s": 20340.3, "took_s": 1.3, "recovered_s": 1.3, "old_pid": "325947", "new_pid": "326866", "restarted_s": 1.3, "kill_t": 1793870922.922}`
- `{"n": 89, "fault": "drop_network", "at_s": 20552.5, "took_s": 96.4, "recovered_s": 0.0, "hold_s": 48.7, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 90, "fault": "crash_postgres", "at_s": 20770.5, "took_s": 0.0, "recovered_s": 0.0, "mode": "one backend SIGKILL (Postgres's own crash restart)", "pid": "321713"}`
- `{"n": 91, "fault": "kill_worker", "at_s": 20935.2, "took_s": 2.1, "recovered_s": 2.1, "old_pid": "321685", "new_pid": "329850", "restarted_s": 2.1, "kill_t": 1793871517.824}`
- `{"n": 92, "fault": "restart_mid_fill", "at_s": 21116.0, "took_s": 9.6, "recovered_s": 0.0, "file": "wait/soak/big/b014.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793871700.032, "readers": {"v3": {"ok": true, "err": null}, "v41": {"ok": true, "err": null}}}`
- `{"n": 93, "fault": "drop_network", "at_s": 21365.4, "took_s": 80.7, "recovered_s": 0.0, "hold_s": 56.0, "forgotten_flows": true, "cgroup": "system.slice/omnifile-edge.service"}`
- `{"n": 94, "fault": "kill_smbd", "at_s": 21505.4, "took_s": 12.3, "recovered_s": 0.0, "hold_s": 12.2, "restarted_by": "the soak (smbd.service has no Restart=)", "start_rc": 0}`
- `{"n": 95, "fault": "restart_mid_fill", "at_s": 21801.8, "took_s": 9.6, "recovered_s": 0.0, "file": "wait/soak/big/b012.bin", "filled_before_restart_mib": 18, "restart_after_s": 1.8, "restart_t": 1793872385.843, "readers": {"v41": {"ok": true, "err": null}, "v3": {"ok": true, "err": null}}}`
- `{"n": 96, "fault": "drop_network", "at_s": 22088.5, "took_s": 23.9, "recovered_s": 0.0, "hold_s": 23.9, "forgotten_flows": false, "cgroup": "system.slice/omnifile-edge.service"}`

Violations (4):

- `{"kind": "recall", "dt": 22527.7, "fault": "none", "recall_id": 21, "why": "failed", "failure": "edge fill failed: io: No space left on device (os error 28)"}`
- `{"kind": "recall", "dt": 22527.7, "fault": "none", "recall_id": 271, "why": "failed", "failure": "edge fill failed: io: No space left on device (os error 28)"}`
- `{"kind": "recall", "dt": 22527.7, "fault": "none", "recall_id": 437, "why": "failed", "failure": "edge fill failed: io: No space left on device (os error 28)"}`
- `{"kind": "recall", "dt": 22527.7, "fault": "none", "recall_id": 702, "why": "failed", "failure": "edge fill failed: io: No space left on device (os error 28)"}`

**RED**: 4 violations, every fault at least 12 times; load at or above its minimums (nfs.write_ok=50,nfs.reads=100,nfs.unfilled=20,nfs.archived=10,nfs.listings=10,smb.write_ok=20,smb.reads=50,smb.unfilled=10,smb.archived=10,smb.listings=5,recalls=5).
