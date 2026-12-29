# Prepare run report

- Date: 2026-12-29 (window 120 days), mode: daily
- Feed sources: 192/193 reachable (99%), 18 disabled
- Totals: fetched 2065, in-window France 547, after keyword filter 350, after dedupe 258, known 246, new 12, sent to Claude 12, deferred by cap 0
- Ledger: 805 entries, 5 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 14 | 14 | 14 | 14 | 0 | 298 | ok |
| aieventlist-europe | curated | 190 | 4 | 4 | 4 | 0 | 0 | 985 | ok |
| brainberg-fr | noisy | 166 | 129 | 44 | 42 | 27 | 0 | 2503 | ok |
| confstech | noisy | 138 | 0 | 0 | 0 | 0 | 0 | 1100 | ok |
| openagenda | noisy | 81 | 81 | 67 | 60 | 60 | 0 | 8590 | ok |
| briefia-meetups | curated | 50 | 50 | 40 | 37 | 22 | 0 | 598 | ok |
| luma-cal:genai-collective | curated | 31 | 16 | 15 | 15 | 15 | 0 | 2021 | ok |
| luma-paris | noisy | 24 | 24 | 10 | 10 | 10 | 0 | 455 | ok |
| luma-cal:n8n-events | noisy | 24 | 11 | 0 | 0 | 0 | 0 | 8014 | ok |
| devevents | noisy | 24 | 2 | 0 | 0 | 0 | 0 | 114 | ok |
| luma-cal:clickhouse-events | noisy | 18 | 4 | 4 | 4 | 3 | 0 | 8012 | ok |
| luma-cal:bond-paris | noisy | 16 | 16 | 11 | 11 | 2 | 0 | 1064 | ok |
| afia | curated | 14 | 1 | 1 | 1 | 1 | 0 | 2388 | ok |
| luma-cal:genspark | noisy | 11 | 0 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:health-data-hub | curated | 10 | 6 | 6 | 6 | 6 | 0 | 8338 | ok |
| createwith-paris | noisy | 10 | 7 | 6 | 6 | 0 | 0 | 1368 | ok |
| meetup:expats-in-toulouse | noisy | 10 | 10 | 0 | 0 | 0 | 0 | 2170 | ok |
| meetup:scale-up-business-growth-paris | noisy | 10 | 10 | 8 | 8 | 8 | 0 | 3527 | ok |
| meetup:computer-vision-israel-meetup | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 8114 | ok |
| meetup:ai-performance-engineering-paris | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7882 | ok |
| meetup:duc-bitcoin-meetup-paris | noisy | 10 | 8 | 0 | 0 | 0 | 0 | 7173 | ok |
| meetup:game-dev-idf | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7226 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 10 | 10 | 0 | 0 | 9152 | ok |
| meetup:ai-growth-circle | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 8834 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8636 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7254 | ok |
| luma-cal:neo4j | noisy | 8 | 3 | 2 | 2 | 2 | 0 | 8017 | ok |
| aieventlist-paris | curated | 8 | 3 | 3 | 3 | 0 | 0 | 683 | ok |
| luma-cal:clayclubs | noisy | 8 | 0 | 0 | 0 | 0 | 0 | 7000 | ok |
| luma-cal:womenincode | noisy | 7 | 7 | 7 | 7 | 7 | 0 | 6941 | ok |
| meetup:le-wagon-lille-coding-station | curated | 6 | 6 | 3 | 3 | 3 | 0 | 8271 | ok |
| luma-cal:cto-de-lyon | noisy | 6 | 3 | 0 | 0 | 0 | 0 | 5881 | ok |
| aitinkerers-paris | curated | 6 | 1 | 1 | 1 | 1 | 0 | 1165 | ok |
| luma-cal:womenincodefr | noisy | 6 | 1 | 1 | 1 | 0 | 0 | 5023 | ok |
| toulouse-tech-hub | noisy | 5 | 5 | 1 | 1 | 0 | 0 | 332 | ok |
| luma-cal:datacraft | curated | 4 | 4 | 4 | 4 | 4 | 0 | 616 | ok |
| numerique-gouv | curated | 4 | 3 | 1 | 1 | 1 | 0 | 566 | ok |
| meetup:software-crafters-strasbourg | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 6738 | ok |
| meetup:kong-paris | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 0 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 3 | 3 | 1 | 1 | 1 | 0 | 8033 | ok |
| meetup:ai-first | curated | 3 | 3 | 3 | 3 | 3 | 0 | 8140 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 1998 | ok |
| luma-cal:dust | curated | 3 | 3 | 1 | 1 | 0 | 0 | 3055 | ok |
| hi-paris-ics | curated | 3 | 3 | 3 | 3 | 3 | 0 | 1751 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 3 | 3 | 3 | 2 | 2 | 0 | 8510 | ok |
| meetup:theproductcrew | noisy | 3 | 3 | 2 | 2 | 2 | 0 | 8452 | ok |
| luma-cal:hub-france-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8005 | ok |
| meetup:cafes-debats-nantais | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7503 | ok |
| meetup:paris-data-science-odsc | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7571 | ok |
| meetup:paris-transhumanisme | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8418 | ok |
| luma-cal:educationfuturesai | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 2984 | ok |
| luma-cal:generathon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8005 | ok |
| meetup:french-aws-ug | curated | 1 | 1 | 0 | 0 | 0 | 0 | 8029 | ok |
| meetup:lyon-data-science | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8065 | ok |
| meetup:google-developer-group-aix-en-provence | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8034 | ok |
| meetup:groupe-meetup-nice-data | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7973 | ok |
| meetup:ianancy | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8147 | ok |
| meetup:les-meetups-de-l-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8019 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8007 | ok |
| meetup:flutter-nantes | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 148 | ok |
| meetup:grafana-and-friends-france | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2387 | ok |
| meetup:ekitup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4029 | ok |
| meetup:software-crafters-rennes | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4796 | ok |
| meetup:grenoble-conversational-english | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7173 | ok |
| meetup:finistai-club | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7898 | ok |
| meetup:postgresql-user-group-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8519 | ok |
| meetup:aws-sbg-at-polytechnic-institute-of-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7009 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8201 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8568 | ok |
| meetup:mug-toulouse-mobile-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8547 | ok |
| meetup:lyondatascience | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8535 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8305 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7022 | ok |
| luma-cal:cal-hQkYVnJW9N2azM7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 110 | ok |
| luma-cal:cal-JaujTz7KvfWH66E | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 957 | ok |
| luma-cal:wearekindai | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1079 | ok |
| luma-cal:cal-MrHdV7h3xlVkwwz | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2022 | ok |
| luma-cal:cal-mjXUX2mIQ3TvGTe | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2061 | ok |
| luma-cal:DAISS | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3059 | ok |
| luma-cal:thunders | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4128 | ok |
| luma-cal:hexa | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4085 | ok |
| luma-cal:googleforstartupsfrance | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4996 | ok |
| luma-cal:cal-jtrIoPnuMQa2RBA | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6008 | ok |
| luma-cal:aitinkerers | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 6015 | ok |
| luma-cal:cal-k6udONLxrwDvKPr | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6981 | ok |
| luma-cal:cal-TkcoSrJzwXc0OoH | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7002 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8015 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 275 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1151 | empty |
| meetup:paris-dataladies | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2132 | empty |
| meetup:paris-ai-tech-talk | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3149 | empty |
| meetup:paris-ai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 4155 | empty |
| meetup:artificial-intelligence-meetup-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5210 | empty |
| meetup:paris-big-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 6451 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7146 | empty |
| meetup:paris-dbt-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7875 | empty |
| meetup:paris-apache-airflow-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8038 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:paris-dataops | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7916 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7688 | empty |
| meetup:generative-ai-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8009 | empty |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7990 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7968 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7616 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:latoulboxducloudnatif | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7985 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:generative-ai-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:strasbourg-deep-learning-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8051 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7731 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8088 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7968 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2887 | empty |
| luma-cal:hcompany.ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3971 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4040 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4980 | empty |
| luma-cal:aificionados | curated | 0 | 0 | 0 | 0 | 0 | 0 | 4988 | empty |
| luma-cal:genainetwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5981 | empty |
| luma-cal:nouvellemachine | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7066 | empty |
| luma-cal:ai-automations-make-global-calendar | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 103 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
| eventbrite-lyon | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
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
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 81458 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:meetup-group-tetsfbbg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 998 | empty |
| meetup:les-ambassadeurs-du-changement | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6726 | empty |
| meetup:generative-ai-nantes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6948 | empty |
| meetup:paris-power-bi-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8460 | empty |
| meetup:frenchproduit-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8368 | empty |
| meetup:data-science-responsable-et-de-confiance | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8257 | empty |
| meetup:grenoble-open-artificial-intelligence-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8303 | empty |
| meetup:nantes-java-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7009 | empty |
| meetup:nocode-france | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8435 | empty |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8490 | empty |
| meetup:data-science-strasbourg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8536 | empty |
| meetup:aumos-paris-ai-builders-open-source | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8479 | empty |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7025 | empty |
| meetup:alpescraft-grenoble-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6996 | empty |
| meetup:agile-testing-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7921 | empty |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8426 | empty |
| meetup:agile-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8533 | empty |
| meetup:data-cloud-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8495 | empty |
| meetup:mindstone-lyon-ai-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8511 | empty |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6935 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6982 | empty |
| meetup:wptoulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8507 | empty |
| meetup:ac-cdg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8473 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 8479 | FAILED: HTTP 404 |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8438 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8431 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8356 | empty |
| meetup:finistdevs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8508 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8459 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8475 | empty |
| luma-cal:Nomad_Global_Hub | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6878 | empty |
| luma-cal:cal-ffRVBGHY7mTYyo2 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7071 | empty |
| luma-cal:frenchproduit-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6973 | empty |
| luma-cal:softpyramid | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7002 | empty |
| luma-cal:generaldata | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6979 | empty |
| luma-cal:cal-nmlSbgrgUcSc38s | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6995 | empty |
| luma-cal:innodata | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6897 | empty |
| luma-cal:cal-xnDQkTnb7w62AMf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6993 | empty |
| luma-cal:sf-hackersquad | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7071 | empty |
| luma-cal:bioptimus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| luma-cal:cal-TuVMkyvAzpvdxMP | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| luma-cal:cal-REHoVKcirC6ap3b | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| luma-cal:cal-2RFnNXsSmBv6jxb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| luma-cal:cal-qudVygmQRdEbrKC | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7963 | empty |
| luma-cal:complexintelligence | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| luma-cal:wimlds_paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| luma-cal:blackboxai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8041 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| luma-cal:corgiparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8013 | empty |

## Scrape sources

| source | status | text chars | links | detail |
| --- | --- | --- | --- | --- |
| hub-franceia | not due |  |  | slot day 1 |
| allai-fr | not due |  |  | slot day 1 |
| sorbonne-evenements | not due |  |  | slot day 3 |
| telecom-paris | not due |  |  | slot day 3 |
| epita | not due |  |  | slot day 3 |
| stationf-events | skipped |  |  | js: true (Playwright arrives later) |
| systematic-paris-region | not due |  |  | slot day 4 |
| bpifrance-events | not due |  |  | slot day 4 |
| cnrs-agenda | not due |  |  | slot day 3 |
| bigdataparis | not due |  |  | slot day 1 |
| vivatech | not due |  |  | slot day 1 |
| dotai | not due |  |  | slot day 1 |
| cerim-lille | not due |  |  | slot day 3 |
| conftech-france-map | skipped |  |  | js: true (Playwright arrives later) |
| prairie-psai | skipped |  |  | robots.txt disallows this path |
| miai | unchanged | 3345 | 17 | page text hash unchanged |
| 3ia-cote-d-azur | ready | 17707 | 117 |  |
| dataia-saclay | skipped |  |  | robots.txt disallows this path |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 131 | 123 | 8 |
| Other France | 33 | 32 | 1 |
| Unknown | 32 | 32 | 0 |
| Online (FR) | 18 | 18 | 0 |
| Rennes | 11 | 11 | 0 |
| Lille | 6 | 6 | 0 |
| Nice-Sophia | 6 | 6 | 0 |
| Bordeaux | 5 | 3 | 2 |
| Nantes | 4 | 4 | 0 |
| Toulouse | 4 | 3 | 1 |
| Marseille-Aix | 3 | 3 | 0 |
| Lyon | 2 | 2 | 0 |
| Grenoble | 2 | 2 | 0 |
| Montpellier | 1 | 1 | 0 |

Places inside "Other France" (after dedupe): Rouen 7, Other France 2, Labouheyre 2, Bar-le-Duc 2, Allonnes 1, AMNÉVILLE 1, FLOIRAC 1, Dijon 1, PUGET SUR ARGENS 1, Orléans 1, Caen 1, Le Havre 1, Annecy 1, Garges-lès-Gonesse 1, Saint-Dizier 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1399 |
| keyword | 196 |
| window | 118 |
| cancelled | 1 |
| excluded | 1 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 6 | AI Tinkerers Paris: Demo Night (Jan 18, 2027) | aitinkerers-paris, luma-cal:bond-paris, aieventlist-paris, aieventlist-europe, briefia-meetups, createwith-paris |
| 5 | Meetup Agents IA #2 — Ce qui marche (et ce qui coince) en production | luma-cal:datacraft, luma-cal:bond-paris, briefia-meetups, createwith-paris |
| 4 | L'industrie de la santé à l'heure de l'IA et de la data: êtes-vous prêt? | luma-paris, luma-cal:bond-paris, luma-cal:cal-MrHdV7h3xlVkwwz, briefia-meetups |
| 4 | Piloter l'adoption de l'IA à l'échelle - Témoignage Sicame Group | luma-paris, luma-cal:dust, luma-cal:bond-paris, luma-cal:cal-jtrIoPnuMQa2RBA |
| 4 | AI x Finance Sciences Po Paris Hackathon | luma-paris, luma-cal:bond-paris, luma-cal:cal-k6udONLxrwDvKPr, briefia-meetups |
| 4 | Paris AI Agent Summit 2027 | agentconfs, aieventlist-paris, aieventlist-europe, createwith-paris |
| 3 | Le rendez-vous des AI Builders #15 - Hosted by « ever-T / Groupe Wold » | meetup:ai-first, brainberg-fr, briefia-meetups |
| 3 | Jan 13 - Physical AI Meetup: General Purpose Robots | meetup:computer-vision-israel-meetup, meetup:paris-ai-machine-learning-and-computer-vision-meetup, briefia-meetups |
| 3 | Jan 14 - MCP, Agents and Skills Meetup | meetup:computer-vision-israel-meetup, meetup:paris-ai-machine-learning-and-computer-vision-meetup, briefia-meetups |
| 3 | MUG TOULOUSE #8 - Full remote & Android : quand l’IA change la donne | meetup:mug-toulouse-mobile-user-group, toulouse-tech-hub, brainberg-fr |

## Failed or empty sources

- meetup:rencontres-tech-innovation: FAILED (HTTP 404)
- meetup:pydata-paris: empty (0 items) - Compute! Paris (ex PyData Paris)
- meetup:compute-paris: empty (0 items) - alias group of pydata-paris, same calendar
- meetup:paris-dataladies: empty (0 items)
- meetup:paris-ai-tech-talk: empty (0 items) - Paris AI Developers Group
- meetup:paris-ai: empty (0 items) - Paris Enterprise AI
- meetup:artificial-intelligence-meetup-paris: empty (0 items) - AICamp Paris
- meetup:paris-big-data: empty (0 items) - Analytics.Club Paris, up to 10 events listed
- meetup:paris-big-data-meetup: empty (0 items)
- meetup:paris-dbt-meetup: empty (0 items)
- meetup:paris-apache-airflow-meetup: empty (0 items)
- meetup:paris-machine-learning-study-group-in-english-meetup: empty (0 items)
- meetup:paris-women-in-machine-learning-data-science: empty (0 items) - WiMLDS Paris
- meetup:mlops-paris: empty (0 items)
- meetup:paris-dataops: empty (0 items) - now AI Agent Builders Paris (Dataiku)
- meetup:paris-nlp: empty (0 items)
- meetup:generative-ai-paris: empty (0 items)
- meetup:data-science-leaders: empty (0 items)
- meetup:search-and-data: empty (0 items) - Search, Data and AI
- meetup:data-for-good-france: empty (0 items)
- meetup:ia-paris: empty (0 items) - IA Generale
- meetup:rladies-paris: empty (0 items) - RLadies+ Paris; r-ladies-paris is an alias
- meetup:gdg-paris: empty (0 items) - generic dev, AI talks sometimes
- meetup:semweb-pro: empty (0 items) - knowledge graphs / semantic web / AI
- meetup:lyon-ia: empty (0 items) - Lyon & IA
- meetup:lyon-dataviz: empty (0 items)
- meetup:aws-lyon-amazon-web-services-user-group: empty (0 items)
- meetup:tlse-data-science: empty (0 items) - Toulouse Data Science
- meetup:meetup-visualisation-des-donnees-toulouse: empty (0 items) - Toulouse DataViz
- meetup:ia-innovateurs: empty (0 items) - IA Innovateurs / IA & Apero
- meetup:postgres-toulouse: empty (0 items)
- meetup:python-toulouse: empty (0 items)
- meetup:latoulboxducloudnatif: empty (0 items)
- meetup:intelligence-artificielle-aix-marseille: empty (0 items)
- meetup:bordeaux-ia: empty (0 items)
- meetup:meetup-postgresql-lille: empty (0 items)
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
- luma-cal:hcompany.ai: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:amilabs: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:notionparis: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:aificionados: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:genainetwork: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:nouvellemachine: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:ai-automations-make-global-calendar: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.

## Discovery (Meetup groups and Luma calendars)

- meetup kong-paris: ok, polled from now on
- meetup meetup-group-nowkyhnm: not usable
- meetup hike-oholics-hub: not usable
- luma genspark: ok, polled from now on

## Notes

- Ledger/ health/ cache files written; elapsed 186 s.
