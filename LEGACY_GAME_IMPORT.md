# Legacy game preservation

The original project archive is retained at `legacy/NEXORA-master-original.zip`.

The original Capacitor web build is copied without modification to `www/game/index.html` and opened from the dashboard as a separate module.

Preservation rules:
1. Keep `kf_save_v2` unchanged.
2. Keep `nexora_campaign_completed_v1` unchanged.
3. Never auto-import `RECOVERY/NEXORA_Level24_Recovery_Candidate.json`; it is a historical candidate, not proof of the newest save.
4. Do not clear localStorage during dashboard initialization.
5. Keep the God Mode app ID `com.nexora.godmode` separate from the legacy migration ID.
6. Test game loading and save continuity on-device before changing game internals.

The original game has not been rewritten. Its source archive is included for reference.
