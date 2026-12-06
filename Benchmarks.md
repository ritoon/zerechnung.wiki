> Cette page a porté jusqu'au 6 décembre 2026 l'analyse de la campagne du 22 novembre 2026 : ZeRechnung face aux quatorze autres librairies Go. ZeRechnung ne garde plus de comparaison avec d'autres librairies ([#223](https://github.com/ritoon/zerechnung/issues/223)) : elle vit dans le dépôt [ritoon/invoice-bench](https://github.com/ritoon/invoice-bench), en anglais, à côté des résultats qu'elle commente.

## Où trouver quoi

| Sujet | Dans invoice-bench |
|---|---|
| Dernière campagne, en pages : temps CPU et mémoire, conformité (score de confiance par pays, exactitude sur le corpus) | le site [ritoon.github.io/invoice-bench](https://ritoon.github.io/invoice-bench/) |
| Analyse de la campagne Go du 22 novembre 2026 (temps, allocations, exactitude, objectifs de ZeRechnung) | [`go/results/2026-11-22/ANALYSIS.md`](https://github.com/ritoon/invoice-bench/blob/main/go/results/2026-11-22/ANALYSIS.md) |
| Tableaux complets et sorties brutes de chaque campagne Go | [`go/results/`](https://github.com/ritoon/invoice-bench/tree/main/go/results) |
| Harnais, appel de chaque librairie, particularités connues | [`go/README.md`](https://github.com/ritoon/invoice-bench/blob/main/go/README.md) |
| Librairies Go recensées, matrice « qui couvre quoi », règles levées sur le corpus officiel | [`go/COVERAGE.md`](https://github.com/ritoon/invoice-bench/blob/main/go/COVERAGE.md) |
| Librairies des huit autres langages (TypeScript, Python, Rust, Java, C#, C, C++, PHP) | voir la page [Benchmarks : autres langages](Benchmarks-autres-langages) |
| Score de confiance par pays, sur des cas de conformité jugés par le validateur de référence | [`cases/`](https://github.com/ritoon/invoice-bench/tree/main/cases) |

## Les mesures de ZeRechnung seul

Les benchmarks du dépôt (`go test -bench`), les budgets d'allocations vérifiés à chaque pull request et le profil PGO de la commande sont décrits sur la page [[Testing|Testing#benchmarks]] ; les chiffres, remesurés à un commit donné, sont dans la section [Performance](https://github.com/ritoon/zerechnung#performance) du README.
