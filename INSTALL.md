# es_jobs 0.8.0 — install (S24: whip_jobs → es_jobs)

For Fivem Server. Install when the server is empty, after a backup. Do not ensure a full 0.7.x whip_jobs pack next to es_jobs.

## Packages

- `es_jobs-0.8.0.zip` — the job pack. Folder name **es_jobs**.
- `whip_jobs-0.8.0-shim.zip` — thin compat resource. Folder name **whip_jobs**.
- Also in this ship, if not already live: es_bridge 1.0.2, es_business 1.1.1, es_market 1.0.2, es_crafting 1.0.5, es_fleet 1.1.2.

## Steps

1. Confirm `players.json` is `[]`. Back up to `~/prodigy-backups`.
2. Settings saved under `/whip` → Settings → Jobs use the resource name as `owner`. Run once:

   ```sql
   UPDATE whip_settings SET owner = 'es_jobs' WHERE owner = 'whip_jobs';
   UPDATE whip_settings_log SET owner = 'es_jobs' WHERE owner = 'whip_jobs';
   ```

3. Remove the full `resources/[es]/whip_jobs` pack (the 0.7.x tree). Keep a copy in the backup.
4. Install `es_jobs` to `resources/[es]/es_jobs`.
5. Install the shim to `resources/[es]/whip_jobs`.
6. In `server.cfg`, after `whip_core`, `oxmysql` and `es_bridge`, replace `ensure whip_jobs` with:

   ```
   ensure es_jobs
   ensure whip_jobs
   ```

   The second line is the shim only. Start es_jobs before the shim. Do not ensure both a full pack and es_jobs.
7. Optional: `add_ace group.admin es_jobs.admin allow`. `whip_jobs.admin` still works.
8. Install the companion zips (es_bridge 1.0.2 and the bumped callers) in the same window so new code uses `ES.JobsPack`.
9. Restart. Confirm the console shows es_jobs 0.8.0 started, then the whip_jobs shim, and no start-problem about a leftover full pack.

## Database and items

- Do **not** rename tables. They are already `es_jobs_businesses`, `es_jobs_stations`, `es_jobs_station_history`, `es_jobs_pay`, `es_jobs_ledger`, `es_jobs_lockers`, `es_jobs_uniforms`, `es_jobs_wardrobe`, `es_jobs_medical`, `es_jobs_med_bills`.
- Do **not** rename items. IDs stay `whip_jobs_breathalyzer`, `whip_jobs_drug_test`, `whip_jobs_spike_strip`, `whip_jobs_first_aid`, `whip_jobs_medbag`.

## GitHub

The pack source is pushed to the existing repo [Dagermor/whip_jobs](https://github.com/Dagermor/whip_jobs). `Dagermor/es_jobs` already redirects to that repo (it was renamed to whip_jobs in 0.5.0), so a second repo cannot be created under the old name. To rename the GitHub repo back to `es_jobs` later:

```
gh repo rename es_jobs --repo Dagermor/whip_jobs
```

Existing `Dagermor/whip_jobs` clone URLs should redirect. Do not force-push. The shim is not a second GitHub repo; it lives in the release zips.

## When the shim can be removed

After every `ensure` line and every caller uses `es_jobs` or `ES.JobsPack`, and one clean restart has run that code. Then delete `resources/[es]/whip_jobs` and the `ensure whip_jobs` line. es_jobs `provide 'whip_jobs'` still satisfies a leftover `dependency 'whip_jobs'`. `GetResourceState('whip_jobs')` and `exports.whip_jobs` will not work without the shim.

## Do not

- Edit official WHIP or Prodigy code beyond configs.
- Leave `Config.Test.enabled = true` in a live zip (it is false in this pack).
- Run the old pack and es_jobs at the same time.
