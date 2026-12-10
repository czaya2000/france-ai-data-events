# Prepare run report

- Date: 2026-12-10 (window 120 days), mode: daily
- Feed sources: 190/191 reachable (99%), 18 disabled
- Totals: fetched 2117, in-window France 516, after keyword filter 340, after dedupe 258, known 248, new 10, sent to Claude 10, deferred by cap 0
- Ledger: 1117 entries, 65 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 17 | 17 | 17 | 17 | 0 | 453 | ok |
| aieventlist-europe | curated | 168 | 5 | 4 | 4 | 0 | 0 | 719 | ok |
| brainberg-fr | noisy | 151 | 117 | 43 | 43 | 25 | 0 | 2415 | ok |
| confstech | noisy | 138 | 0 | 0 | 0 | 0 | 0 | 1087 | ok |
| luma-cal:claudecommunity | noisy | 90 | 1 | 1 | 1 | 1 | 0 | 13980 | ok |
| openagenda | noisy | 87 | 87 | 71 | 68 | 68 | 0 | 8539 | ok |
| briefia-meetups | curated | 50 | 50 | 46 | 41 | 22 | 0 | 432 | ok |
| luma-cal:genai-collective | curated | 39 | 13 | 13 | 13 | 13 | 0 | 13993 | ok |
| devevents | noisy | 36 | 0 | 0 | 0 | 0 | 0 | 531 | ok |
| luma-paris | noisy | 30 | 30 | 6 | 6 | 6 | 0 | 293 | ok |
| luma-cal:n8n-events | noisy | 29 | 9 | 3 | 3 | 3 | 0 | 12010 | ok |
| aitinkerers-paris | curated | 20 | 1 | 1 | 1 | 1 | 0 | 1858 | ok |
| luma-cal:clickhouse-events | noisy | 16 | 10 | 10 | 10 | 10 | 0 | 7989 | ok |
| luma-cal:bond-paris | noisy | 15 | 15 | 10 | 10 | 5 | 0 | 1484 | ok |
| afia | curated | 14 | 0 | 0 | 0 | 0 | 0 | 1834 | ok |
| luma-cal:clayclubs | noisy | 13 | 1 | 1 | 1 | 0 | 0 | 1830 | ok |
| createwith-paris | noisy | 10 | 10 | 8 | 8 | 0 | 0 | 1566 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8586 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 7 | 7 | 7 | 7 | 0 | 8639 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8707 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8831 | ok |
| aieventlist-paris | curated | 9 | 4 | 3 | 3 | 0 | 0 | 523 | ok |
| meetup:ai-growth-circle | noisy | 9 | 9 | 8 | 8 | 8 | 0 | 9131 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 8659 | ok |
| luma-cal:cal-cedsWn0tyHau5wm | noisy | 7 | 6 | 0 | 0 | 0 | 0 | 9997 | ok |
| luma-cal:mistral.ai | noisy | 6 | 2 | 2 | 2 | 1 | 0 | 6973 | ok |
| luma-cal:womenincode | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 7113 | ok |
| toulouse-tech-hub | noisy | 5 | 5 | 0 | 0 | 0 | 0 | 291 | ok |
| luma-cal:sf-hackersquad | noisy | 5 | 0 | 0 | 0 | 0 | 0 | 3085 | ok |
| luma-cal:ai-circle | noisy | 5 | 1 | 1 | 1 | 0 | 0 | 8020 | ok |
| luma-cal:datacraft | curated | 4 | 4 | 4 | 4 | 3 | 0 | 804 | ok |
| luma-cal:neo4j | noisy | 4 | 2 | 1 | 1 | 1 | 0 | 7890 | ok |
| numerique-gouv | curated | 4 | 2 | 0 | 0 | 0 | 0 | 657 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 4 | 4 | 4 | 2 | 2 | 0 | 7074 | ok |
| meetup:ksug-in | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 8578 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 3 | 3 | 2 | 2 | 2 | 0 | 8125 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 2050 | ok |
| meetup:theproductcrew | noisy | 3 | 3 | 2 | 2 | 2 | 0 | 8510 | ok |
| meetup:yeeso-itwomen-network | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8529 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8842 | ok |
| meetup:lyondigitalhub | noisy | 3 | 3 | 3 | 3 | 3 | 0 | 8179 | ok |
| meetup:paris-big-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 6334 | ok |
| meetup:lyon-data-science | curated | 2 | 1 | 1 | 1 | 1 | 0 | 8180 | ok |
| meetup:le-wagon-lille-coding-station | curated | 2 | 2 | 1 | 1 | 1 | 0 | 8076 | ok |
| luma-cal:cto-de-lyon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 6222 | ok |
| luma-cal:nouvellemachine | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7981 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 6968 | ok |
| meetup:agile-testing-paris | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7912 | ok |
| meetup:ac-cdg | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 8602 | ok |
| meetup:lyondatascience | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 7159 | ok |
| luma-cal:generathon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7012 | ok |
| luma-cal:softr-events | noisy | 2 | 0 | 0 | 0 | 0 | 0 | 7999 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8054 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7899 | ok |
| meetup:ianancy | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8077 | ok |
| meetup:les-meetups-de-l-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7726 | ok |
| meetup:ai-first | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7987 | ok |
| luma-cal:dust | curated | 1 | 1 | 0 | 0 | 0 | 0 | 3178 | ok |
| luma-cal:hcompany.ai | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 4129 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8004 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8016 | ok |
| hi-paris-ics | curated | 1 | 0 | 0 | 0 | 0 | 0 | 1652 | ok |
| meetup:paris-power-bi-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1141 | ok |
| meetup:paris-transhumanisme | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1974 | ok |
| meetup:frenchproduit-toulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 3366 | ok |
| meetup:data-science-responsable-et-de-confiance | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4216 | ok |
| meetup:nantes-java-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7514 | ok |
| meetup:aws-sbg-at-polytechnic-institute-of-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7527 | ok |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7420 | ok |
| meetup:data-science-strasbourg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7046 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8521 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8494 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7810 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8509 | ok |
| meetup:agile-toulouse | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8550 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8490 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7016 | ok |
| meetup:finistdevs | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8460 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6780 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 6896 | ok |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8506 | ok |
| luma-cal:cal-TkcoSrJzwXc0OoH | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 999 | ok |
| luma-cal:cal-nmlSbgrgUcSc38s | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1241 | ok |
| luma-cal:cal-xnDQkTnb7w62AMf | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2716 | ok |
| luma-cal:cal-TuVMkyvAzpvdxMP | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4107 | ok |
| luma-cal:wimlds_paris | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7122 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7033 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6956 | ok |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7965 | ok |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7996 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7999 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 403 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1148 | empty |
| meetup:paris-dataladies | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2175 | empty |
| meetup:paris-ai-tech-talk | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3143 | empty |
| meetup:paris-ai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 4124 | empty |
| meetup:artificial-intelligence-meetup-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5146 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7166 | empty |
| meetup:paris-dbt-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7731 | empty |
| meetup:paris-apache-airflow-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8070 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8053 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8088 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8162 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7811 | empty |
| meetup:generative-ai-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7925 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7949 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7913 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:health-data-hub | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8071 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7932 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8033 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7945 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7806 | empty |
| meetup:latoulboxducloudnatif | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8041 | empty |
| meetup:google-developer-group-aix-en-provence | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:groupe-meetup-nice-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:generative-ai-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8264 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8037 | empty |
| meetup:strasbourg-deep-learning-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8047 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7838 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8041 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2663 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4999 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5085 | empty |
| luma-cal:aificionados | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6003 | empty |
| luma-cal:genainetwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6967 | empty |
| luma-cal:ai-automations-make-global-calendar | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 165 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
| eventbrite-lyon | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-marseille | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-aix-en-provence | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-nantes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-bordeaux | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-lille | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-grenoble | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-nice | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-strasbourg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-montpellier | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-online | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| hackevents-fr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Returns an empty calendar (0 VEVENT) for country=fr on 2026-11-21. Re-test later. |
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 85435 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:generative-ai-nantes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 231 | empty |
| meetup:finistai-club | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2899 | empty |
| meetup:grenoble-open-artificial-intelligence-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5082 | empty |
| meetup:postgresql-user-group-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6635 | empty |
| meetup:nocode-france | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7418 | empty |
| meetup:mindstone-lyon-ai-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7001 | empty |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8354 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8435 | empty |
| meetup:wptoulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8481 | empty |
| meetup:mug-toulouse-mobile-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8392 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 7047 | FAILED: HTTP 404 |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8625 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8407 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8313 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8297 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8480 | empty |
| meetup:parisapi | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8510 | empty |
| meetup:alpesjug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8515 | empty |
| meetup:lyonjs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8499 | empty |
| meetup:maxsessions | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6858 | empty |
| meetup:rladies-limoges | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8490 | empty |
| meetup:cara-grenoble | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8420 | empty |
| meetup:strasbourg-net-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8465 | empty |
| meetup:meetup-programmez | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8494 | empty |
| meetup:paris-philosophy-cafe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7007 | empty |
| luma-cal:generaldata | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 137 | empty |
| luma-cal:innodata | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2139 | empty |
| luma-cal:bioptimus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3925 | empty |
| luma-cal:cal-REHoVKcirC6ap3b | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4994 | empty |
| luma-cal:cal-2RFnNXsSmBv6jxb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5015 | empty |
| luma-cal:cal-qudVygmQRdEbrKC | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6014 | empty |
| luma-cal:complexintelligence | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6108 | empty |
| luma-cal:blackboxai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7017 | empty |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7041 | empty |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7053 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7025 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6906 | empty |
| luma-cal:corgiparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6998 | empty |
| luma-cal:exapto | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6995 | empty |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6959 | empty |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6948 | empty |
| luma-cal:alpic | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7051 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| luma-cal:iq-project-ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| luma-cal:augmented-thiga | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| luma-cal:GdgEpita | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |

## Scrape sources

| source | status | text chars | links | detail |
| --- | --- | --- | --- | --- |
| hub-franceia | not due |  |  | slot day 1 |
| allai-fr | not due |  |  | slot day 1 |
| prairie-psai | not due |  |  | slot day 2 |
| miai | not due |  |  | slot day 2 |
| 3ia-cote-d-azur | not due |  |  | slot day 2 |
| dataia-saclay | not due |  |  | slot day 2 |
| sorbonne-evenements | not due |  |  | slot day 3 |
| telecom-paris | not due |  |  | slot day 3 |
| epita | not due |  |  | slot day 3 |
| stationf-events | skipped |  |  | js: true (Playwright arrives later) |
| cnrs-agenda | not due |  |  | slot day 3 |
| bigdataparis | not due |  |  | slot day 1 |
| vivatech | not due |  |  | slot day 1 |
| dotai | not due |  |  | slot day 1 |
| cerim-lille | not due |  |  | slot day 3 |
| conftech-france-map | skipped |  |  | js: true (Playwright arrives later) |
| systematic-paris-region | ready | 1532 | 1 |  |
| bpifrance-events | unchanged | 3125 | 11 | page text hash unchanged |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 122 | 113 | 9 |
| Other France | 33 | 32 | 1 |
| Unknown | 23 | 23 | 0 |
| Online (FR) | 19 | 19 | 0 |
| Rennes | 11 | 11 | 0 |
| Lyon | 10 | 10 | 0 |
| Montpellier | 10 | 10 | 0 |
| Bordeaux | 8 | 8 | 0 |
| Marseille-Aix | 5 | 5 | 0 |
| Lille | 4 | 4 | 0 |
| Toulouse | 4 | 4 | 0 |
| Grenoble | 3 | 3 | 0 |
| Nice-Sophia | 3 | 3 | 0 |
| Nantes | 2 | 2 | 0 |
| Strasbourg | 1 | 1 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 3, Saint-Étienne 2, Bar-le-Duc 2, Nancy 1, Tremblay-en-France 1, Lorient 1, Montdidier 1, Le François 1, Royan 1, Rochefort 1, Vesoul 1, Vienne 1, Orléans 1, Blois 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1488 |
| keyword | 175 |
| window | 110 |
| cancelled | 3 |
| excluded | 1 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr, briefia-meetups, createwith-paris |
| 5 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr, briefia-meetups |
| 5 | AI Tech & Startup Night - Paris | meetup:nomad-founders-investorsamsterdam, brainberg-fr, briefia-meetups, createwith-paris |
| 4 | Paris AI Hackathon | luma-paris, luma-cal:bond-paris, luma-cal:cal-3G8iH6OhKXzkwOU, createwith-paris |
| 4 | AI Tinkerers Paris: Demo Night (Jan 18, 2027) | aitinkerers-paris, aieventlist-paris, aieventlist-europe, createwith-paris |
| 3 | Serverless & IA : Go vs Python et Helpdesk automatisé | meetup:aws-lyon-amazon-web-services-user-group, brainberg-fr, briefia-meetups |
| 3 | Le rendez-vous des AI Builders #14 - Hosted by « ever-T / Groupe Wold » | meetup:ai-first, brainberg-fr, createwith-paris |
| 3 | Labelia - Meetup #4: Learning from Unlabeled Test Data in Tabular Prediction | meetup:data-science-responsable-et-de-confiance, luma-cal:datacraft, brainberg-fr |
| 3 | Make an agent safer to operate: permissions, tests and traces | meetup:aumos-paris-ai-builders-open-source, briefia-meetups |
| 3 | AI Tech & Startup Night - Zurich | meetup:nomad-founders-investorsamsterdam |

## Failed or empty sources

- meetup:rencontres-tech-innovation: FAILED (HTTP 404)
- meetup:pydata-paris: empty (0 items) - Compute! Paris (ex PyData Paris)
- meetup:compute-paris: empty (0 items) - alias group of pydata-paris, same calendar
- meetup:paris-dataladies: empty (0 items)
- meetup:paris-ai-tech-talk: empty (0 items) - Paris AI Developers Group
- meetup:paris-ai: empty (0 items) - Paris Enterprise AI
- meetup:artificial-intelligence-meetup-paris: empty (0 items) - AICamp Paris
- meetup:paris-big-data-meetup: empty (0 items)
- meetup:paris-dbt-meetup: empty (0 items)
- meetup:paris-apache-airflow-meetup: empty (0 items)
- meetup:paris-machine-learning-study-group-in-english-meetup: empty (0 items)
- meetup:paris-women-in-machine-learning-data-science: empty (0 items) - WiMLDS Paris
- meetup:mlops-paris: empty (0 items)
- meetup:paris-nlp: empty (0 items)
- meetup:generative-ai-paris: empty (0 items)
- meetup:data-science-leaders: empty (0 items)
- meetup:search-and-data: empty (0 items) - Search, Data and AI
- meetup:data-for-good-france: empty (0 items)
- meetup:ia-paris: empty (0 items) - IA Generale
- meetup:rladies-paris: empty (0 items) - RLadies+ Paris; r-ladies-paris is an alias
- meetup:french-aws-ug: empty (0 items) - AWS User Group France, generic cloud
- meetup:gdg-paris: empty (0 items) - generic dev, AI talks sometimes
- meetup:semweb-pro: empty (0 items) - knowledge graphs / semantic web / AI
- meetup:health-data-hub: empty (0 items) - Health Data Hub
- meetup:lyon-ia: empty (0 items) - Lyon & IA
- meetup:lyon-dataviz: empty (0 items)
- meetup:tlse-data-science: empty (0 items) - Toulouse Data Science
- meetup:meetup-visualisation-des-donnees-toulouse: empty (0 items) - Toulouse DataViz
- meetup:ia-innovateurs: empty (0 items) - IA Innovateurs / IA & Apero
- meetup:postgres-toulouse: empty (0 items)
- meetup:python-toulouse: empty (0 items)
- meetup:latoulboxducloudnatif: empty (0 items)
- meetup:intelligence-artificielle-aix-marseille: empty (0 items)
- meetup:google-developer-group-aix-en-provence: empty (0 items) - GDG Aix
- meetup:bordeaux-ia: empty (0 items)
- meetup:meetup-postgresql-lille: empty (0 items)
- meetup:groupe-meetup-nice-data: empty (0 items) - Club Data Nice
- meetup:nice-natural-language-processing-meetup-group: empty (0 items) - GAP Nice AI & ML
- meetup:generative-ai-rennes: empty (0 items)
- meetup:python-rennes: empty (0 items)
- meetup:strasbourg-deep-learning-meetup: empty (0 items) - IA Strasbourg
- meetup:strasbourg-dev: empty (0 items) - Build with AI - Strasbourg
- meetup:strasbourg-aws-user-group: empty (0 items)
- meetup:afterwork-ia-montpellier: empty (0 items)
- meetup:cfdatalovers: empty (0 items) - Clermont-Ferrand Data Lovers
- meetup:ai-for-dev: empty (0 items)
- meetup:it-business-club-data-cloud-dev: empty (0 items)
- luma-cal:doctolib-ai-community: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:amilabs: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:notionparis: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:aificionados: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:genainetwork: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:ai-automations-make-global-calendar: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- WARNING meetup:groupe-meetup-nice-data: returned zero items after 7 days of items
- WARNING meetup:generative-ai-rennes: returned zero items after 7 days of items
- WARNING meetup:strasbourg-deep-learning-meetup: returned zero items after 7 days of items
- WARNING luma-cal:ai-automations-make-global-calendar: returned zero items after 7 days of items
- WARNING meetup:grenoble-open-artificial-intelligence-meetup-group: returned zero items after 7 days of items
- WARNING meetup:postgresql-user-group-paris: returned zero items after 7 days of items
- WARNING meetup:nocode-france: returned zero items after 7 days of items
- WARNING meetup:mindstone-lyon-ai-meetup: returned zero items after 7 days of items
- WARNING meetup:meetup-programmez: returned zero items after 7 days of items
- WARNING luma-cal:complexintelligence: returned zero items after 7 days of items

## Notes

- Ledger/ health/ cache files written; elapsed 187 s.
- Vanished accepted events to remove (apply handles it): les-opportunites-entrepreneuriales-de-demain-grace-a-l-ia-paris-2026-2026-12-17
