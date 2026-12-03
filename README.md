# es_jobs: the job pack for WHIP

> **Community resource.** es_jobs is made by the community for [WHIP](https://whipfx.net) servers. It is **not an official WHIPFX resource** and is not made, endorsed or supported by the WHIPFX team. Questions and bugs go to this repository's issues, not to WHIPFX.

> **Renamed in 0.8.0:** this pack was named **whip_jobs** from 0.5.0 to 0.7.2 (and **es_jobs** up to 0.4.0). The resource folder and name are **es_jobs** again. The GitHub repository is still [Dagermor/whip_jobs](https://github.com/Dagermor/whip_jobs) until that repo is renamed; see [Upgrading from whip_jobs](#upgrading-from-whip_jobs).

es_jobs is the job pack for a WHIP server: stations with peds (duty, armory, fleet garage, lockers), pay by rank, uniforms, police tools, EMS, courthouse desks, and player-owned businesses.

It works with **[es_mdt](https://github.com/Dagermor/es_mdt)** (departments, ranks, dispatch, tickets, impound, the DOJ) and **es_jail** (cuffs). es_mdt keeps the paperwork and computer side; es_jobs does what happens in the world.

## Requirements

| Resource | Required | What it is for |
|---|---|---|
| [whip_core](https://whipfx.net) 1.0+ | yes | framework |
| [oxmysql](https://github.com/overextended/oxmysql) | yes | database |
| [es_bridge](https://github.com/Dagermor) | yes | named wrappers other scripts use to talk to this pack (`ES.JobsPack`) |
| [es_mdt](https://github.com/Dagermor/es_mdt) 2.4.2+ | recommended | departments and ranks, dispatch, impound and the court. Without it only businesses exist |
| es_jail | optional | cuffs when seating someone in a car |
| es_fleet | optional | department fleet defaults and liveries |
| whip_phone | optional | |

## Install

1. Put the `es_jobs` folder in your resources (for example `resources/[es]/es_jobs`).
2. Put the thin `whip_jobs` shim next to it (`resources/[es]/whip_jobs`) so leftover `exports.whip_jobs` and `GetResourceState('whip_jobs')` callers keep working during the switch.
3. In `server.cfg`, after whip_core, oxmysql and es_bridge:

   ```
   ensure es_jobs
   ensure whip_jobs
   ```

   The second line is the **shim only**. Do not leave a full 0.7.x whip_jobs pack in that folder, and do not ensure the old pack and es_jobs together.
4. Optional: `add_ace group.admin es_jobs.admin allow` (WHIP admins always have it). `whip_jobs.admin` still works.
5. Restart the server when it is empty.

Every es_jobs screen works with a controller: the D-pad or left stick moves a focus ring, **A** selects, **B** goes back, bumpers switch tabs, and text fields open WHIP's on-screen keyboard. The ghost placer, the locker preview, the wounded Call EMS button (G or D-pad left) and the prompts work the same way.

## Upgrading from whip_jobs (0.5.0–0.7.2)

Your stations, uniforms, pay, businesses, medical records and lockers stay: the database tables already use `es_jobs_*` names. Item IDs stay `whip_jobs_breathalyzer`, `whip_jobs_drug_test`, `whip_jobs_spike_strip`, `whip_jobs_first_aid` and `whip_jobs_medbag` so existing inventories are not broken.

1. Stop the server. Back up the database and the old `whip_jobs` folder.
2. Settings saved in `/whip` → Settings → Jobs are stored under the resource name. Move them over once (whip_core's own table; nothing else changes):

   ```sql
   UPDATE whip_settings SET owner = 'es_jobs' WHERE owner = 'whip_jobs';
   UPDATE whip_settings_log SET owner = 'es_jobs' WHERE owner = 'whip_jobs';
   ```

3. Remove the full `whip_jobs` pack folder. Put `es_jobs` in `resources/[es]/es_jobs`, and put the 0.8.0 shim in `resources/[es]/whip_jobs`.
4. In `server.cfg`, change `ensure whip_jobs` to:

   ```
   ensure es_jobs
   ensure whip_jobs
   ```

   (shim second). es_jobs refuses to start while a full (non-shim) whip_jobs pack is still running.
5. `es_jobs.admin` is the ace; `whip_jobs.admin` still works.
6. Other scripts should call `ES.JobsPack.GetBusinesses` / `ES.JobsPack.RecordIncome` (es_bridge). `exports.es_jobs:...` is the pack itself. The shim keeps `exports.whip_jobs:...` working until those callers are updated. Callbacks and events are `es_jobs:*`.
7. Remove the shim only after every `ensure` line and every caller uses `es_jobs` or `ES.JobsPack`, and one clean restart has run the new code. es_jobs `provide 'whip_jobs'` still satisfies a leftover `dependency 'whip_jobs'` after the shim is gone, but `GetResourceState('whip_jobs')` and `exports.whip_jobs` will not work without the shim.

## Exports

Prefer **es_bridge** `ES.JobsPack` for GetBusinesses and RecordIncome. Direct exports, when you need them:

- Client: `OpenStations({ jobId, stationId, new, starter })`, `OpenBusiness()`, `GetStarter(type)`, `IsOpen()`.
- Server: `GetStations(jobId)`, `GetSpots(type)`, `HasSpotType(type)`, `GetBusinesses()`, `GetFleetVehicle(...)`, `RecordIncome(...)`, `GetHurtState(...)`, `HandlesDowns()`.
- Server, for es_mdt's EMS side (0.6.0): `GetMedical(charId, limit)`, `LastTreatment(charId, days)`, `GetMedicalBills(opts)`, `WaiveMedicalBill(billId, by, note)`, `GetMedicalStats(days, jobIds)`. es_mdt 2.5.0 shows treatments, bills and EMS stats with them.

## Tests

`tests/` has Lua sims that load the real server and client files against an in-memory whip_core, es_mdt and MySQL:

```
lua5.4 tests/server_test.lua .
lua5.4 tests/client_test.lua .
lua5.4 tests/ems_test.lua .
lua5.4 tests/doj_test.lua .
```

## License

MIT, see [LICENSE](LICENSE).
