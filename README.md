# tees-valley-domestic-abuse

Open data for RCVDA's **Cleveland Domestic Abuse** evidence dashboard — read live over the jsDelivr CDN by the [`rcvda-domestic-abuse`](https://github.com/rcvda/rcvda-domestic-abuse) WordPress plugin, which bundles a fallback copy.

`data/tees-valley-domestic-abuse.json` carries, for **Cleveland** (police force area), the **North East** (region) and **England & Wales**:

- **MARAC** (ONS, from SafeLives MARAC data, to 2024-25; SafeLives direct for 2025-26): cases discussed, the recommended level, cases per 10,000 women, repeat-case share and children in households — 2017-18 to 2025-26.
- **Police-recorded crime** (ONS / Home Office): DA-related crimes and incidents by force area — years ending March 2016 to 2026.
- **Criminal justice** (ONS): CPS prosecutions and conviction rate by force area, and arrests for the latest year.
- **Victim services** (ONS / Women's Aid Routes to Support to 2025; Women's Aid direct for 2026): North East and England refuge bed spaces and the shortfall against the Council of Europe benchmark — 2010 to 2026.
- **Refuges by council commissioning** (Women's Aid Annual Audits): statutory, part-statutory and non-statutory — North East refuge services, 2023-24 and 2024-25; England refuge bed spaces, 2020-21 to 2024-25.
- **Safe accommodation by borough** (MHCLG): refuge and dispersed bedspaces commissioned by each of the four Cleveland councils, with Cleveland, North East and England totals and populations — 2022-23 to 2025-26.
- **VCFSE provision** (Women's Aid Annual Audit 2026; council spending data; MHCLG): England refuge bed spaces against the benchmark by commissioning, how far council funding covers refuge costs, who runs services, payments by the four councils to providers in 2025-26, and the times a household could not be supported because of capacity, by borough — 2022-23 to 2025-26. Not every provider is listed.
- **Financial gap** (RCVDA estimate): the yearly cost, in 2025-26 prices, of the refuge places between what councils commission and the benchmark, for England and the four Cleveland boroughs. Women's Aid's 2019 unit cost, uprated with HM Treasury's GDP deflators (October 2026).

Rates are carried with the counts behind them. The exceptions are the shares of services by type of provider, where Women's Aid gives a count for councils only, and the MARAC rate per 10,000 women: the sources publish the case count and the rate but not the population figure behind it, so no denominator is given. There are **no release tags** — the plugin reads the file live off `main`; a plain `git push origin main` is the whole deploy (jsDelivr caches `@main` for up to ~12 hours; purge to force an out-of-cycle update).

Recorded-crime and MARAC-referral figures measure cases reaching and recorded by the system; they are not a measure of prevalence. ONS data under the Open Government Licence v3.0; MARAC figures are ONS (OGL v3.0, from SafeLives MARAC data) for 2017-18 to 2024-25 and SafeLives for 2025-26; refuge figures are ONS (OGL v3.0) to 2025 and Women's Aid for 2026 and for the Annual Audit figures; MHCLG data under OGL v3.0; council payments are from the spending data each council publishes; the MIT licence does not cover third-party source figures.
