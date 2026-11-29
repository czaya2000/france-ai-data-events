# Prepare run report

- Date: 2026-11-29 (window 120 days), mode: daily
- Feed sources: 163/163 reachable (100%), 18 disabled
- Totals: fetched 1866, in-window France 687, after keyword filter 482, after dedupe 349, known 346, new 3, sent to Claude 3, deferred by cap 0
- Ledger: 1243 entries, 0 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 608 | 16 | 16 | 16 | 15 | 0 | 495 | ok |
| brainberg-fr | noisy | 203 | 172 | 89 | 89 | 34 | 0 | 2812 | ok |
| aieventlist-europe | curated | 159 | 8 | 7 | 7 | 0 | 0 | 1037 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1066 | ok |
| openagenda | noisy | 138 | 138 | 109 | 104 | 104 | 0 | 9360 | ok |
| luma-cal:claudecommunity | noisy | 96 | 2 | 2 | 2 | 1 | 0 | 21043 | ok |
| luma-cal:genai-collective | curated | 52 | 15 | 15 | 13 | 13 | 0 | 12883 | ok |
| luma-cal:n8n-events | noisy | 50 | 16 | 6 | 6 | 6 | 0 | 12015 | ok |
| briefia-meetups | curated | 46 | 46 | 42 | 40 | 30 | 0 | 826 | ok |
| luma-paris | noisy | 37 | 37 | 16 | 16 | 16 | 0 | 2412 | ok |
| aitinkerers-paris | curated | 20 | 4 | 4 | 4 | 1 | 0 | 1625 | ok |
| afia | curated | 15 | 0 | 0 | 0 | 0 | 0 | 2173 | ok |
| luma-cal:clickhouse-events | noisy | 13 | 7 | 7 | 7 | 6 | 0 | 8379 | ok |
| aieventlist-paris | curated | 12 | 7 | 6 | 6 | 2 | 0 | 380 | ok |
| toulouse-tech-hub | noisy | 12 | 12 | 4 | 4 | 0 | 0 | 765 | ok |
| luma-cal:bond-paris | noisy | 11 | 11 | 6 | 6 | 2 | 0 | 647 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8694 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8623 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8988 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 8 | 8 | 7 | 7 | 7 | 0 | 8272 | ok |
| devevents | noisy | 8 | 0 | 0 | 0 | 0 | 0 | 535 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 7160 | ok |
| meetup:yeeso-itwomen-network | noisy | 7 | 7 | 1 | 1 | 1 | 0 | 8746 | ok |
| luma-cal:mistral.ai | noisy | 7 | 3 | 2 | 2 | 0 | 0 | 1066 | ok |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 7 | 2 | 0 | 0 | 0 | 0 | 2088 | ok |
| luma-cal:cal-cedsWn0tyHau5wm | noisy | 7 | 6 | 1 | 1 | 1 | 0 | 13937 | ok |
| luma-cal:datacraft | curated | 6 | 6 | 6 | 6 | 5 | 0 | 1451 | ok |
| numerique-gouv | curated | 6 | 4 | 1 | 1 | 1 | 0 | 381 | ok |
| hi-paris-ics | curated | 6 | 5 | 5 | 5 | 5 | 0 | 1765 | ok |
| luma-cal:ai-circle | noisy | 6 | 1 | 1 | 1 | 0 | 0 | 3845 | ok |
| luma-cal:cal-ouvsbv3Gj9kvRGD | noisy | 6 | 0 | 0 | 0 | 0 | 0 | 7021 | ok |
| meetup:paris-big-data | curated | 5 | 5 | 5 | 5 | 5 | 0 | 6310 | ok |
| meetup:le-wagon-lille-coding-station | curated | 5 | 5 | 4 | 4 | 4 | 0 | 8556 | ok |
| luma-cal:womenincode | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 7244 | ok |
| createwith-paris | noisy | 5 | 5 | 5 | 4 | 1 | 0 | 369 | ok |
| meetup:theproductcrew | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 8634 | ok |
| meetup:ac-cdg | noisy | 5 | 5 | 5 | 5 | 0 | 0 | 8731 | ok |
| luma-cal:neo4j | noisy | 4 | 2 | 2 | 2 | 2 | 0 | 8064 | ok |
| meetup:lyondigitalhub | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 7999 | ok |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 4 | 0 | 0 | 0 | 0 | 0 | 2910 | ok |
| luma-cal:alpic | noisy | 4 | 2 | 2 | 2 | 1 | 0 | 3003 | ok |
| luma-cal:softr-events | noisy | 4 | 2 | 2 | 2 | 1 | 0 | 6998 | ok |
| meetup:lyon-data-science | curated | 3 | 3 | 3 | 3 | 3 | 0 | 9746 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 1745 | ok |
| luma-cal:dust | curated | 3 | 2 | 2 | 2 | 0 | 0 | 3265 | ok |
| meetup:agile-testing-paris | noisy | 3 | 3 | 3 | 3 | 3 | 0 | 2068 | ok |
| meetup:agile-toulouse | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 5729 | ok |
| meetup:lyondatascience | noisy | 3 | 3 | 3 | 3 | 0 | 0 | 8908 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 6862 | ok |
| meetup:paris-ai | curated | 2 | 2 | 2 | 2 | 1 | 0 | 4253 | ok |
| meetup:artificial-intelligence-meetup-paris | curated | 2 | 2 | 2 | 2 | 0 | 0 | 5198 | ok |
| meetup:groupe-meetup-nice-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7988 | ok |
| meetup:strasbourg-deep-learning-meetup | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7958 | ok |
| meetup:les-meetups-de-l-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7962 | ok |
| meetup:ai-first | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8068 | ok |
| luma-cal:cto-de-lyon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 6117 | ok |
| luma-cal:nouvellemachine | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8018 | ok |
| meetup:ksug-in | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8677 | ok |
| luma-cal:Paris-hardware-meetup | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 7002 | ok |
| meetup:paris-dataladies | curated | 1 | 1 | 1 | 1 | 1 | 0 | 2195 | ok |
| meetup:paris-ai-tech-talk | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3148 | ok |
| meetup:paris-dbt-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7976 | ok |
| meetup:paris-apache-airflow-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8113 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7974 | ok |
| meetup:search-and-data | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7911 | ok |
| meetup:health-data-hub | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7997 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8046 | ok |
| meetup:postgres-toulouse | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8010 | ok |
| meetup:latoulboxducloudnatif | curated | 1 | 1 | 0 | 0 | 0 | 0 | 7277 | ok |
| meetup:google-developer-group-aix-en-provence | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8101 | ok |
| meetup:generative-ai-rennes | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8050 | ok |
| meetup:ianancy | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8044 | ok |
| meetup:cfdatalovers | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7988 | ok |
| luma-cal:doctolib-ai-community | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2574 | ok |
| luma-cal:hcompany.ai | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 4214 | ok |
| luma-cal:aificionados | curated | 1 | 1 | 1 | 1 | 1 | 0 | 5880 | ok |
| luma-cal:genainetwork | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6869 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7996 | ok |
| luma-cal:ai-automations-make-global-calendar | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7986 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7958 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 144 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1212 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2866 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 5017 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6330 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6611 | ok |
| meetup:mindstone-lyon-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7474 | ok |
| meetup:wptoulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6004 | ok |
| meetup:mug-toulouse-mobile-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6512 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8320 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8500 | ok |
| meetup:parisapi | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7079 | ok |
| meetup:alpesjug | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8753 | ok |
| meetup:lyonjs | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8509 | ok |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8505 | ok |
| meetup:maxsessions | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8354 | ok |
| meetup:rladies-limoges | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8494 | ok |
| meetup:cara-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6744 | ok |
| meetup:strasbourg-net-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8527 | ok |
| meetup:meetup-programmez | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8769 | ok |
| meetup:le-meetup-du-laptop-ux-creation | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8471 | ok |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 155 | ok |
| luma-cal:corgiparis | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 959 | ok |
| luma-cal:exapto | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 997 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1678 | ok |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3810 | ok |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4827 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 5797 | ok |
| luma-cal:augmented-thiga | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 6630 | ok |
| luma-cal:alan.eu | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7003 | ok |
| luma-cal:cal-1hB7mHUJ8WZ0l8h | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6988 | ok |
| luma-cal:cal-8yPHi9oITkCB5CI | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7030 | ok |
| luma-cal:cal-QEWfkaGcHSASBfq | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6967 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 249 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1143 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7158 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8187 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7884 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7797 | empty |
| meetup:generative-ai-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8059 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7926 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7752 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8029 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7920 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8015 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8134 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7050 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8034 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7852 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7704 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7485 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8029 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5023 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5150 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 181 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
| eventbrite-lyon | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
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
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 68146 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7440 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5918 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8574 | empty |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8465 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8344 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8296 | empty |
| meetup:finistdevs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8275 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8100 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8445 | empty |
| meetup:paris-philosophy-cafe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8442 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4555 | empty |
| luma-cal:iq-project-ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5989 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6729 | empty |
| luma-cal:GdgEpita | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6996 | empty |
| luma-cal:cal-0ICm7FJKGW0OHUA | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6995 | empty |
| luma-cal:cal-R4V662MAZSQBUp5 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7093 | empty |

## Scrape sources

| source | status | text chars | links | detail |
| --- | --- | --- | --- | --- |
| hub-franceia | not due |  |  | weekend |
| allai-fr | not due |  |  | weekend |
| prairie-psai | not due |  |  | weekend |
| miai | not due |  |  | weekend |
| 3ia-cote-d-azur | not due |  |  | weekend |
| dataia-saclay | not due |  |  | weekend |
| sorbonne-evenements | not due |  |  | weekend |
| telecom-paris | not due |  |  | weekend |
| epita | not due |  |  | weekend |
| stationf-events | skipped |  |  | js: true (Playwright arrives later) |
| systematic-paris-region | not due |  |  | weekend |
| bpifrance-events | not due |  |  | weekend |
| cnrs-agenda | not due |  |  | weekend |
| bigdataparis | not due |  |  | weekend |
| vivatech | not due |  |  | weekend |
| dotai | not due |  |  | weekend |
| cerim-lille | not due |  |  | weekend |
| conftech-france-map | skipped |  |  | js: true (Playwright arrives later) |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 144 | 141 | 3 |
| Other France | 60 | 60 | 0 |
| Online (FR) | 23 | 23 | 0 |
| Lyon | 19 | 19 | 0 |
| Bordeaux | 15 | 15 | 0 |
| Unknown | 15 | 15 | 0 |
| Rennes | 14 | 14 | 0 |
| Marseille-Aix | 13 | 13 | 0 |
| Toulouse | 12 | 12 | 0 |
| Montpellier | 10 | 10 | 0 |
| Lille | 9 | 9 | 0 |
| Nice-Sophia | 5 | 5 | 0 |
| Grenoble | 4 | 4 | 0 |
| Strasbourg | 3 | 3 | 0 |
| Nantes | 3 | 3 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 4, Nancy 2, Tremblay-en-France 2, Boves 2, Reims 2, Poitiers 2, Saint-Omer 2, Saint-Étienne 2, Bar-le-Duc 2, Clermont-Ferrand 1, Limoges 1, Orchies 1, Lézignan-Corbières 1, Dammarie-les-Lys 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1076 |
| keyword | 202 |
| window | 103 |
| excluded | 3 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr, briefia-meetups |
| 5 | Cloud Native AI Summit Europe | agentconfs, aieventlist-paris, aieventlist-europe, brainberg-fr, createwith-paris |
| 4 | GenerationAI Conference for Agentic Enterprise (Free Tickets) | meetup:paris-ai-tech-talk, meetup:paris-ai, meetup:artificial-intelligence-meetup-paris, brainberg-fr |
| 3 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr |
| 3 | Forum des 10 ans de Lyon Data Science — Data, IA & communautés | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr |
| 3 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr |
| 3 | À travers les yeux d’une IA : atelier découverte de la data science | meetup:le-wagon-bordeaux-coding-station-bootcamp, brainberg-fr, briefia-meetups |
| 3 | Bière Agile - Agilité et IA ? | meetup:agile-toulouse, toulouse-tech-hub, brainberg-fr |
| 3 | Meetup #81 - IA et pros du web : on flippe, on s'adapte ou on change de métier ? | meetup:wptoulouse, toulouse-tech-hub, brainberg-fr |
| 3 | MUG TOULOUSE #7 - ANOM et IA Créative: le best-of mobile du DevFest | meetup:mug-toulouse-mobile-user-group, toulouse-tech-hub, brainberg-fr |

## Failed or empty sources

- meetup:pydata-paris: empty (0 items) - Compute! Paris (ex PyData Paris)
- meetup:compute-paris: empty (0 items) - alias group of pydata-paris, same calendar
- meetup:paris-big-data-meetup: empty (0 items)
- meetup:paris-machine-learning-study-group-in-english-meetup: empty (0 items)
- meetup:paris-women-in-machine-learning-data-science: empty (0 items) - WiMLDS Paris
- meetup:mlops-paris: empty (0 items)
- meetup:paris-nlp: empty (0 items)
- meetup:generative-ai-paris: empty (0 items)
- meetup:data-science-leaders: empty (0 items)
- meetup:data-for-good-france: empty (0 items)
- meetup:ia-paris: empty (0 items) - IA Generale
- meetup:rladies-paris: empty (0 items) - RLadies+ Paris; r-ladies-paris is an alias
- meetup:french-aws-ug: empty (0 items) - AWS User Group France, generic cloud
- meetup:gdg-paris: empty (0 items) - generic dev, AI talks sometimes
- meetup:semweb-pro: empty (0 items) - knowledge graphs / semantic web / AI
- meetup:lyon-ia: empty (0 items) - Lyon & IA
- meetup:lyon-dataviz: empty (0 items)
- meetup:tlse-data-science: empty (0 items) - Toulouse Data Science
- meetup:meetup-visualisation-des-donnees-toulouse: empty (0 items) - Toulouse DataViz
- meetup:ia-innovateurs: empty (0 items) - IA Innovateurs / IA & Apero
- meetup:python-toulouse: empty (0 items)
- meetup:intelligence-artificielle-aix-marseille: empty (0 items)
- meetup:bordeaux-ia: empty (0 items)
- meetup:meetup-postgresql-lille: empty (0 items)
- meetup:nice-natural-language-processing-meetup-group: empty (0 items) - GAP Nice AI & ML
- meetup:python-rennes: empty (0 items)
- meetup:strasbourg-dev: empty (0 items) - Build with AI - Strasbourg
- meetup:strasbourg-aws-user-group: empty (0 items)
- meetup:afterwork-ia-montpellier: empty (0 items)
- meetup:ai-for-dev: empty (0 items)
- meetup:it-business-club-data-cloud-dev: empty (0 items)
- luma-cal:amilabs: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:notionparis: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.

## Notes

- Ledger/ health/ cache files written; elapsed 153 s.
