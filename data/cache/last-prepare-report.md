# Prepare run report

- Date: 2026-11-30 (window 120 days), mode: daily
- Feed sources: 169/169 reachable (100%), 18 disabled
- Totals: fetched 1907, in-window France 727, after keyword filter 511, after dedupe 356, known 335, new 21, sent to Claude 21, deferred by cap 0
- Ledger: 1252 entries, 13 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 606 | 16 | 16 | 16 | 15 | 0 | 352 | ok |
| brainberg-fr | noisy | 203 | 172 | 89 | 89 | 33 | 0 | 2319 | ok |
| aieventlist-europe | curated | 161 | 8 | 7 | 7 | 0 | 0 | 1250 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1006 | ok |
| openagenda | noisy | 137 | 137 | 108 | 103 | 103 | 0 | 9341 | ok |
| luma-cal:claudecommunity | noisy | 94 | 2 | 2 | 2 | 0 | 0 | 21043 | ok |
| luma-cal:n8n-events | noisy | 52 | 16 | 6 | 6 | 6 | 0 | 12002 | ok |
| luma-cal:genai-collective | curated | 51 | 14 | 14 | 12 | 12 | 0 | 14084 | ok |
| briefia-meetups | curated | 50 | 50 | 44 | 42 | 25 | 0 | 544 | ok |
| luma-paris | noisy | 37 | 37 | 15 | 15 | 15 | 0 | 194 | ok |
| luma-cal:bond-paris | noisy | 31 | 31 | 19 | 19 | 9 | 0 | 1145 | ok |
| aitinkerers-paris | curated | 20 | 5 | 5 | 5 | 2 | 0 | 1491 | ok |
| afia | curated | 15 | 0 | 0 | 0 | 0 | 0 | 1727 | ok |
| luma-cal:clickhouse-events | noisy | 13 | 7 | 7 | 7 | 6 | 0 | 8025 | ok |
| aieventlist-paris | curated | 12 | 7 | 6 | 6 | 2 | 0 | 392 | ok |
| devevents | noisy | 12 | 0 | 0 | 0 | 0 | 0 | 516 | ok |
| toulouse-tech-hub | noisy | 12 | 12 | 4 | 4 | 0 | 0 | 278 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 7127 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8744 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 7297 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 8 | 8 | 7 | 7 | 7 | 0 | 8255 | ok |
| luma-cal:mistral.ai | noisy | 8 | 4 | 3 | 3 | 1 | 0 | 2000 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 8726 | ok |
| meetup:yeeso-itwomen-network | noisy | 7 | 7 | 1 | 1 | 1 | 0 | 8800 | ok |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 7 | 2 | 0 | 0 | 0 | 0 | 2999 | ok |
| luma-cal:datacraft | curated | 6 | 6 | 6 | 6 | 5 | 0 | 915 | ok |
| numerique-gouv | curated | 6 | 4 | 1 | 1 | 1 | 0 | 675 | ok |
| luma-cal:ai-circle | noisy | 6 | 1 | 1 | 1 | 0 | 0 | 5002 | ok |
| luma-cal:cal-cedsWn0tyHau5wm | noisy | 6 | 5 | 1 | 1 | 1 | 0 | 14007 | ok |
| luma-cal:cal-ouvsbv3Gj9kvRGD | noisy | 6 | 0 | 0 | 0 | 0 | 0 | 7249 | ok |
| meetup:paris-big-data | curated | 5 | 5 | 5 | 5 | 5 | 0 | 6360 | ok |
| meetup:le-wagon-lille-coding-station | curated | 5 | 5 | 4 | 4 | 4 | 0 | 8218 | ok |
| luma-cal:womenincode | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 7158 | ok |
| luma-cal:neo4j | noisy | 5 | 3 | 3 | 3 | 3 | 0 | 8007 | ok |
| createwith-paris | noisy | 5 | 5 | 5 | 4 | 2 | 0 | 806 | ok |
| hi-paris-ics | curated | 5 | 4 | 4 | 4 | 4 | 0 | 1891 | ok |
| meetup:theproductcrew | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 7125 | ok |
| meetup:ac-cdg | noisy | 5 | 5 | 5 | 5 | 0 | 0 | 7227 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 0 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 5 | 5 | 5 | 3 | 3 | 0 | 0 | ok |
| meetup:lyondigitalhub | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 8262 | ok |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 4 | 2 | 2 | 2 | 0 | 0 | 3428 | ok |
| luma-cal:alpic | noisy | 4 | 2 | 2 | 2 | 1 | 0 | 4003 | ok |
| luma-cal:softr-events | noisy | 4 | 2 | 2 | 2 | 1 | 0 | 7017 | ok |
| meetup:lyon-data-science | curated | 3 | 3 | 3 | 3 | 3 | 0 | 8241 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 2137 | ok |
| luma-cal:dust | curated | 3 | 2 | 2 | 2 | 0 | 0 | 3121 | ok |
| meetup:agile-testing-paris | noisy | 3 | 3 | 3 | 3 | 3 | 0 | 1913 | ok |
| meetup:agile-toulouse | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 4106 | ok |
| meetup:lyondatascience | noisy | 3 | 3 | 3 | 3 | 0 | 0 | 8833 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8833 | ok |
| meetup:paris-ai | curated | 2 | 2 | 2 | 2 | 1 | 0 | 4211 | ok |
| meetup:artificial-intelligence-meetup-paris | curated | 2 | 2 | 2 | 2 | 0 | 0 | 5210 | ok |
| meetup:groupe-meetup-nice-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8002 | ok |
| meetup:strasbourg-deep-learning-meetup | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8029 | ok |
| meetup:les-meetups-de-l-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7987 | ok |
| meetup:ai-first | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8074 | ok |
| luma-cal:cto-de-lyon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 6136 | ok |
| luma-cal:nouvellemachine | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8004 | ok |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 7080 | ok |
| meetup:ksug-in | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 6998 | ok |
| luma-cal:Paris-hardware-meetup | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 6981 | ok |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 0 | ok |
| meetup:paris-dataladies | curated | 1 | 1 | 1 | 1 | 1 | 0 | 2183 | ok |
| meetup:paris-ai-tech-talk | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3163 | ok |
| meetup:paris-dbt-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7934 | ok |
| meetup:paris-apache-airflow-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8025 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7919 | ok |
| meetup:search-and-data | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7971 | ok |
| meetup:health-data-hub | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8038 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8037 | ok |
| meetup:postgres-toulouse | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7993 | ok |
| meetup:latoulboxducloudnatif | curated | 1 | 1 | 0 | 0 | 0 | 0 | 7956 | ok |
| meetup:google-developer-group-aix-en-provence | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8094 | ok |
| meetup:generative-ai-rennes | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8007 | ok |
| meetup:ianancy | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7984 | ok |
| meetup:cfdatalovers | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| luma-cal:doctolib-ai-community | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2952 | ok |
| luma-cal:hcompany.ai | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 4085 | ok |
| luma-cal:aificionados | curated | 1 | 1 | 1 | 1 | 1 | 0 | 6007 | ok |
| luma-cal:genainetwork | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7001 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7950 | ok |
| luma-cal:ai-automations-make-global-calendar | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7991 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7976 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 89 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1019 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2655 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3341 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6314 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6394 | ok |
| meetup:mindstone-lyon-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7360 | ok |
| meetup:wptoulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7426 | ok |
| meetup:mug-toulouse-mobile-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6697 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8204 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8453 | ok |
| meetup:parisapi | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8608 | ok |
| meetup:alpesjug | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8502 | ok |
| meetup:lyonjs | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8514 | ok |
| meetup:maxsessions | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8302 | ok |
| meetup:rladies-limoges | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8416 | ok |
| meetup:cara-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8222 | ok |
| meetup:strasbourg-net-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8525 | ok |
| meetup:meetup-programmez | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8447 | ok |
| meetup:le-meetup-du-laptop-ux-creation | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8525 | ok |
| luma-cal:corgiparis | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 993 | ok |
| luma-cal:exapto | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1423 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2395 | ok |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4408 | ok |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5988 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 5999 | ok |
| luma-cal:augmented-thiga | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7017 | ok |
| luma-cal:alan.eu | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7025 | ok |
| luma-cal:cal-1hB7mHUJ8WZ0l8h | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6985 | ok |
| luma-cal:cal-8yPHi9oITkCB5CI | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 6984 | ok |
| luma-cal:cal-QEWfkaGcHSASBfq | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6989 | ok |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 241 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1147 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7111 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7935 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7763 | empty |
| meetup:generative-ai-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8015 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7922 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7951 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7941 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7963 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8098 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8064 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8034 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7745 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8054 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7923 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7913 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7731 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7811 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5039 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5034 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 187 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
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
| eventbrite-strasbourg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-montpellier | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-online | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| hackevents-fr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Returns an empty calendar (0 VEVENT) for country=fr on 2026-11-21. Re-test later. |
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 67158 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7503 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7473 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8474 | empty |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8514 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8383 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8375 | empty |
| meetup:finistdevs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8210 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6661 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7024 | empty |
| meetup:paris-philosophy-cafe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6978 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 109 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5442 | empty |
| luma-cal:iq-project-ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5989 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6921 | empty |
| luma-cal:GdgEpita | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7013 | empty |
| luma-cal:cal-0ICm7FJKGW0OHUA | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6996 | empty |
| luma-cal:cal-R4V662MAZSQBUp5 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |

## Scrape sources

| source | status | text chars | links | detail |
| --- | --- | --- | --- | --- |
| prairie-psai | not due |  |  | slot day 2 |
| miai | not due |  |  | slot day 2 |
| 3ia-cote-d-azur | not due |  |  | slot day 2 |
| dataia-saclay | not due |  |  | slot day 2 |
| sorbonne-evenements | not due |  |  | slot day 3 |
| telecom-paris | not due |  |  | slot day 3 |
| epita | not due |  |  | slot day 3 |
| stationf-events | skipped |  |  | js: true (Playwright arrives later) |
| systematic-paris-region | not due |  |  | slot day 4 |
| bpifrance-events | not due |  |  | slot day 4 |
| cnrs-agenda | not due |  |  | slot day 3 |
| cerim-lille | not due |  |  | slot day 3 |
| conftech-france-map | skipped |  |  | js: true (Playwright arrives later) |
| dotai | deferred |  |  | cap of 4 pages per run |
| hub-franceia | unchanged | 14156 | 53 | page text hash unchanged |
| allai-fr | ready | 11345 | 29 |  |
| bigdataparis | skipped |  |  | robots.txt disallows this path |
| vivatech | FAILED |  |  | HTTP 403 |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 152 | 137 | 15 |
| Other France | 60 | 59 | 1 |
| Online (FR) | 22 | 21 | 1 |
| Lyon | 17 | 17 | 0 |
| Unknown | 16 | 14 | 2 |
| Bordeaux | 15 | 15 | 0 |
| Rennes | 14 | 14 | 0 |
| Toulouse | 12 | 12 | 0 |
| Marseille-Aix | 12 | 12 | 0 |
| Lille | 10 | 9 | 1 |
| Montpellier | 10 | 10 | 0 |
| Nice-Sophia | 5 | 5 | 0 |
| Strasbourg | 4 | 3 | 1 |
| Grenoble | 4 | 4 | 0 |
| Nantes | 3 | 3 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 4, Nancy 2, Tremblay-en-France 2, Boves 2, Reims 2, Poitiers 2, Saint-Omer 2, Saint-Étienne 2, Bar-le-Duc 2, Clermont-Ferrand 1, Limoges 1, Lézignan-Corbières 1, Dammarie-les-Lys 1, Lorient 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1078 |
| keyword | 213 |
| window | 102 |
| excluded | 3 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr, briefia-meetups |
| 5 | AI Tech & Startup Night - Amsterdam | meetup:nomad-founders-investorsamsterdam, brainberg-fr, briefia-meetups |
| 5 | Cloud Native AI Summit Europe | agentconfs, aieventlist-paris, aieventlist-europe, brainberg-fr, createwith-paris |
| 4 | GenerationAI Conference for Agentic Enterprise (Free Tickets) | meetup:paris-ai-tech-talk, meetup:paris-ai, meetup:artificial-intelligence-meetup-paris, brainberg-fr |
| 4 | Ahead of Time: A Hackathon by Mistral and ClickHouse | luma-paris, luma-cal:bond-paris, luma-cal:clickhouse-events, luma-cal:mistral.ai |
| 4 | What happens when agents run every layer of the company? | luma-paris, luma-cal:dust, luma-cal:bond-paris, luma-cal:corgiparis |
| 4 | Is your product agent-ready? Second Opinion x Agent Connect | luma-paris, luma-cal:bond-paris, luma-cal:alpic, luma-cal:alan.eu |
| 4 | AI Tinkerers Paris: Data Analytics | agentconfs, aitinkerers-paris, luma-cal:bond-paris, luma-cal:cal-qFg6R8OBKsMjMhr |
| 3 | [Virtual] Google Agents in Production for Enterprises with Oracle | meetup:paris-ai, meetup:artificial-intelligence-meetup-paris, briefia-meetups |
| 3 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr |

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

## Discovery (Meetup groups and Luma calendars)

- meetup aumos-paris-ai-builders-open-source: ok, polled from now on
- meetup nomad-founders-investorsamsterdam: ok, polled from now on
- luma cal-TrGiVjKetTXeMC9: ok, polled from now on
- luma cal-VZFH4S41YBw5OUR: ok, polled from now on
- luma cal-yIoKkTuN36JIt3B: ok, polled from now on
- luma cal-rbLFY5RPeY737h0: ok, polled from now on

## Notes

- Ledger/ health/ cache files written; elapsed 162 s.
- Vanished accepted events to remove (apply handles it): les-opportunites-entrepreneuriales-de-demain-grace-a-l-ia-paris-2026-2026-12-17
