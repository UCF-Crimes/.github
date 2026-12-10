# UCF Crimes

UCF Crimes is an independent project that makes campus incident reports easier to follow. We share updates from the University of Central Florida Police Department’s public crime log. On Discord, you can look up reports by date, location, incident type, or status. [UCF Police Daily Crime Log](https://police.ucf.edu/clery-act/daily-crime-log/)

## Repositories

How the parts fit together is in [architecture](https://github.com/UCF-Crimes/architecture).

- [ucfcrimes_db](https://github.com/UCF-Crimes/ucfcrimes_db): downloads and parses the daily crime log into PostgreSQL.
- [regional-importer](https://github.com/UCF-Crimes/regional-importer): imports Orlando PD and Orange County Sheriff's Office active calls.
- [central-florida-geocoder](https://github.com/UCF-Crimes/central-florida-geocoder): places every published location on the map from downloaded map data.
- [ucfcrimes_social](https://github.com/UCF-Crimes/ucfcrimes_social): posts each day's cases to Instagram, Facebook, Telegram and X.
- [ucfcrimes_discord](https://github.com/UCF-Crimes/ucfcrimes_discord): the Discord bot.
- [UCF-Crimes](https://github.com/UCF-Crimes/UCF-Crimes): the original all-in-one code, now archived.

## Follow UCF Crimes

[Discord](https://discord.gg/NEEbsbu8Np) · [Instagram](https://www.instagram.com/ucfcrimes) · [Facebook](https://www.facebook.com/ucfcrimes) · [X](https://x.com/UCFCrimes)

## Credits

Created by Ethan Frakes, Jack Sweeney, and Maverick Reynolds.
