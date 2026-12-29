# tees-valley-domestic-abuse

Open data for RCVDA's **Cleveland Domestic Abuse** evidence dashboard — read live over the jsDelivr CDN by the [`rcvda-domestic-abuse`](https://github.com/rcvda/rcvda-domestic-abuse) WordPress plugin, which bundles a fallback copy.

`data/tees-valley-domestic-abuse.json` carries, for **Cleveland** (police force area), the **North East** (region) and **England & Wales**:

- **MARAC** (ONS, from SafeLives MARAC data, to 2024-25; SafeLives direct for 2025-26): cases discussed, the recommended level, cases per 10,000 women, repeat-case share and children in households — 2017-18 to 2025-26.
- **Police-recorded crime** (ONS / Home Office): DA-related crimes and incidents by force area — years ending March 2016 to 2026.
- **Criminal justice** (ONS): CPS prosecutions and conviction rate by force area, and arrests for the latest year.
- **Victim services** (ONS / Women's Aid Routes to Support): North East refuge bed spaces and the shortfall against the Council of Europe benchmark — 2010 to 2025.

Rates are carried with the counts behind them. The exception is the MARAC rate per 10,000 women: the sources publish the case count and the rate but not the population figure behind it, so no denominator is given. There are **no release tags** — the plugin reads the file live off `main`; a plain `git push origin main` is the whole deploy (jsDelivr caches `@main` for up to ~12 hours; purge to force an out-of-cycle update).

Recorded-crime and MARAC-referral figures measure cases reaching and recorded by the system; they are not a measure of prevalence. ONS data under the Open Government Licence v3.0; MARAC figures are ONS (OGL v3.0, from SafeLives MARAC data) for 2017-18 to 2024-25 and SafeLives for 2025-26; the MIT licence does not cover third-party source figures.
