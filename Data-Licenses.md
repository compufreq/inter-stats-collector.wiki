# Data Licenses & Attribution

This tool downloads data from official public sources. All downloaded data remains the intellectual property of the respective source and is subject to its license terms. **You are responsible for complying with these terms when using the data.**

## License Summary

| Source | License | Commercial Use | Attribution |
|--------|---------|---------------|-------------|
| **Eurostat** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Allowed | Required |
| **UK ONS** | [OGL v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) | Allowed | Required |
| **Swiss FSO** | [opendata.swiss Terms](https://opendata.swiss/en/terms-of-use) | Varies by dataset | Required |
| **UNHCR** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Allowed | Required |
| **HDX** | Varies (CC BY-IGO, CC BY, CC0, etc.) | Usually allowed | Usually required |
| **Netherlands** | [CC0 / CC BY](https://data.overheid.nl/en) | Allowed | Required (CC BY) or none (CC0) |
| **Germany** | [DL-DE-BY-2.0](https://www.govdata.de/dl-de/by-2-0) / CC BY 4.0 | Allowed | Required |

## Eurostat

- **License**: Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Legal basis**: Commission Decision 2011/833/EU
- **Attribution**: Acknowledge Eurostat as the source
- **Note**: Some datasets originate from third parties and may restrict commercial reuse
- [Copyright notice](https://ec.europa.eu/eurostat/help/copyright-notice)

## UK ONS

- **License**: Open Government Licence v3.0 (OGL v3.0)
- **Attribution**: *"Source: Office for National Statistics licensed under the Open Government Licence v3.0"*
- **Adapted data**: *"Adapted from data from the Office for National Statistics licensed under the Open Government Licence v3.0"*
- Compatible with CC BY 4.0
- [Terms and conditions](https://www.ons.gov.uk/help/termsandconditions)

## Swiss FSO

- **License**: opendata.swiss Terms of Use
- **Commercial use**: Varies per dataset — some allow free commercial reuse, others require prior authorisation and may involve a fee
- **Attribution**: Always required — provide source, title, and link
- **Important**: Each dataset is marked with a terms-of-use category. Check the `_info.json` file's `license_url` field.
- [BFS Terms of Use](https://www.bfs.admin.ch/bfs/en/home/fso/swiss-federal-statistical-office/terms-of-use.html)

## UNHCR

- **License**: Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Attribution**: *"UNHCR Refugee Population Statistics Database"*
- **Disclaimer**: UNHCR disclaims all warranties. Users ensure appropriate use.
- [Terms of use](https://www.unhcr.org/what-we-do/data-and-publications/data-and-statistics/terms-use-datasets)

## HDX

- **License**: Varies per dataset
- **Most UNHCR data**: CC BY-IGO (attribution required)
- **Other common licenses**: CC BY, CC BY-SA, ODC-ODbL, ODC-BY, CC0
- **Check**: Each dataset's `_info.json` includes `license_url` and `license_title`
- [HDX license FAQ](https://data.humdata.org/faqs/licenses)

## Netherlands

- **License**: CC0 (Public Domain) or CC BY (varies per dataset)
- **Commercial use**: Allowed on all datasets
- **Attribution**: Required for CC BY datasets; not required for CC0
- Most Dutch government data is published under CC0 (no restrictions)
- [data.overheid.nl](https://data.overheid.nl/en)

## Germany

- **License**: Datenlizenz Deutschland – Namensnennung 2.0 (DL-DE-BY-2.0) or CC BY 4.0
- **Commercial use**: Allowed
- **Attribution**: Required — cite source name and date
- DL-DE-BY-2.0 is equivalent to CC BY in effect — designed for German public sector data
- [GovData License Information](https://www.govdata.de/informationen/lizenzen)

## This Tool

This tool is licensed under the **Business Source License 1.1 (BSL 1.1)**.

- Non-production use: Free
- Production / commercial use: Requires a commercial license from the author
- Licensor: Alaa Alhorani
- [Full license text](https://github.com/compufreq/inter-stats-collector/blob/main/LICENSE)

The tool is a download client only — it does not bundle or redistribute any data. The data licenses above govern your use of the downloaded data, not the tool itself.
