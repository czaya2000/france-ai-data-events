# Prepare run report

- Date: 2026-12-02 (window 120 days), mode: daily
- Feed sources: 176/176 reachable (100%), 18 disabled
- Totals: fetched 1884, in-window France 695, after keyword filter 487, after dedupe 355, known 318, new 37, sent to Claude 37, deferred by cap 0
- Ledger: 1164 entries, 145 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 604 | 15 | 15 | 15 | 14 | 0 | 384 | ok |
| brainberg-fr | noisy | 186 | 157 | 75 | 75 | 31 | 0 | 2820 | ok |
| aieventlist-europe | curated | 165 | 8 | 7 | 7 | 0 | 0 | 1104 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1072 | ok |
| openagenda | noisy | 125 | 125 | 97 | 93 | 93 | 0 | 8516 | ok |
| luma-cal:claudecommunity | noisy | 105 | 1 | 1 | 1 | 0 | 0 | 21023 | ok |
| luma-cal:genai-collective | curated | 53 | 16 | 16 | 15 | 15 | 0 | 13979 | ok |
| luma-cal:n8n-events | noisy | 51 | 16 | 6 | 6 | 6 | 0 | 12013 | ok |
| briefia-meetups | curated | 50 | 50 | 47 | 45 | 27 | 0 | 361 | ok |
| luma-paris | noisy | 35 | 35 | 14 | 14 | 14 | 0 | 284 | ok |
| luma-cal:bond-paris | noisy | 25 | 24 | 15 | 15 | 7 | 0 | 1070 | ok |
| aitinkerers-paris | curated | 20 | 3 | 3 | 3 | 2 | 0 | 1532 | ok |
| afia | curated | 15 | 0 | 0 | 0 | 0 | 0 | 2510 | ok |
| luma-cal:clickhouse-events | noisy | 14 | 7 | 7 | 7 | 6 | 0 | 8020 | ok |
| aieventlist-paris | curated | 12 | 7 | 6 | 6 | 2 | 0 | 635 | ok |
| devevents | noisy | 12 | 1 | 1 | 1 | 1 | 0 | 559 | ok |
| toulouse-tech-hub | noisy | 12 | 11 | 4 | 4 | 0 | 0 | 485 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 7389 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8663 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 7200 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 0 | ok |
| meetup:ai-growth-circle | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 0 | ok |
| luma-cal:mistral.ai | noisy | 8 | 5 | 4 | 4 | 2 | 0 | 4002 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 7 | 7 | 6 | 6 | 6 | 0 | 8176 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 8564 | ok |
| luma-cal:ai-circle | noisy | 7 | 1 | 1 | 1 | 0 | 0 | 6003 | ok |
| luma-cal:cal-cedsWn0tyHau5wm | noisy | 7 | 6 | 1 | 1 | 1 | 0 | 14003 | ok |
| luma-cal:datacraft | curated | 6 | 6 | 6 | 6 | 5 | 0 | 795 | ok |
| numerique-gouv | curated | 6 | 4 | 1 | 1 | 1 | 0 | 559 | ok |
| luma-cal:cal-ouvsbv3Gj9kvRGD | noisy | 6 | 0 | 0 | 0 | 0 | 0 | 7033 | ok |
| meetup:paris-big-data | curated | 5 | 5 | 5 | 5 | 5 | 0 | 6349 | ok |
| luma-cal:womenincode | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 7047 | ok |
| meetup:ac-cdg | noisy | 5 | 5 | 5 | 5 | 0 | 0 | 8595 | ok |
| meetup:yeeso-itwomen-network | noisy | 5 | 5 | 0 | 0 | 0 | 0 | 8583 | ok |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 5 | 1 | 0 | 0 | 0 | 0 | 4952 | ok |
| meetup:le-wagon-lille-coding-station | curated | 4 | 4 | 3 | 3 | 3 | 0 | 8165 | ok |
| hi-paris-ics | curated | 4 | 3 | 3 | 3 | 3 | 0 | 2035 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 4 | 4 | 3 | 3 | 3 | 0 | 233 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 4 | 4 | 4 | 3 | 3 | 0 | 1023 | ok |
| meetup:theproductcrew | noisy | 4 | 4 | 3 | 3 | 3 | 0 | 7067 | ok |
| meetup:lyondigitalhub | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 8340 | ok |
| luma-cal:alpic | noisy | 4 | 2 | 2 | 2 | 1 | 0 | 5004 | ok |
| luma-cal:generathon | noisy | 4 | 4 | 2 | 1 | 0 | 0 | 0 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 1954 | ok |
| luma-cal:nouvellemachine | noisy | 3 | 3 | 2 | 2 | 2 | 0 | 7996 | ok |
| luma-cal:neo4j | noisy | 3 | 2 | 2 | 2 | 2 | 0 | 7994 | ok |
| createwith-paris | noisy | 3 | 3 | 3 | 3 | 1 | 0 | 2823 | ok |
| meetup:agile-testing-paris | noisy | 3 | 3 | 3 | 3 | 3 | 0 | 3402 | ok |
| meetup:agile-toulouse | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 5331 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8474 | ok |
| meetup:lyon-data-science | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8123 | ok |
| meetup:groupe-meetup-nice-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8049 | ok |
| meetup:strasbourg-deep-learning-meetup | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8085 | ok |
| meetup:les-meetups-de-l-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8040 | ok |
| luma-cal:dust | curated | 2 | 2 | 2 | 2 | 0 | 0 | 3044 | ok |
| luma-cal:cto-de-lyon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 6013 | ok |
| meetup:lyondatascience | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 8735 | ok |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8685 | ok |
| meetup:ksug-in | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7061 | ok |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 987 | ok |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 4999 | ok |
| luma-cal:softr-events | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 7064 | ok |
| luma-cal:Paris-hardware-meetup | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 6996 | ok |
| meetup:paris-dataladies | curated | 1 | 1 | 1 | 1 | 1 | 0 | 2195 | ok |
| meetup:paris-ai-tech-talk | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3192 | ok |
| meetup:paris-ai | curated | 1 | 1 | 1 | 1 | 0 | 0 | 4240 | ok |
| meetup:artificial-intelligence-meetup-paris | curated | 1 | 1 | 1 | 1 | 0 | 0 | 5189 | ok |
| meetup:paris-dbt-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7794 | ok |
| meetup:paris-apache-airflow-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8046 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8035 | ok |
| meetup:health-data-hub | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8014 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7995 | ok |
| meetup:latoulboxducloudnatif | curated | 1 | 1 | 0 | 0 | 0 | 0 | 8154 | ok |
| meetup:google-developer-group-aix-en-provence | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8055 | ok |
| meetup:generative-ai-rennes | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8043 | ok |
| meetup:ianancy | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8067 | ok |
| meetup:ai-first | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| luma-cal:hcompany.ai | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 4002 | ok |
| luma-cal:aificionados | curated | 1 | 1 | 1 | 1 | 1 | 0 | 6004 | ok |
| luma-cal:genainetwork | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6995 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8011 | ok |
| luma-cal:ai-automations-make-global-calendar | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7990 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7992 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1442 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2306 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 3994 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4800 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7522 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7484 | ok |
| meetup:mindstone-lyon-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7450 | ok |
| meetup:wptoulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8466 | ok |
| meetup:mug-toulouse-mobile-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8452 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8349 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8553 | ok |
| meetup:parisapi | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8569 | ok |
| meetup:maxsessions | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8337 | ok |
| meetup:rladies-limoges | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8437 | ok |
| meetup:cara-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8503 | ok |
| meetup:strasbourg-net-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8495 | ok |
| meetup:meetup-programmez | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6790 | ok |
| meetup:le-meetup-du-laptop-ux-creation | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8451 | ok |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 66 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1999 | ok |
| luma-cal:corgiparis | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2989 | ok |
| luma-cal:exapto | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3023 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4004 | ok |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 5537 | ok |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7019 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 6994 | ok |
| luma-cal:augmented-thiga | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7000 | ok |
| luma-cal:alan.eu | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7010 | ok |
| luma-cal:cal-8yPHi9oITkCB5CI | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7088 | ok |
| luma-cal:cal-QEWfkaGcHSASBfq | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6915 | ok |
| meetup:nocode-france | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:data-science-strasbourg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| luma-cal:blackboxai | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 408 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1156 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7228 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7964 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7811 | empty |
| meetup:generative-ai-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7955 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7967 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7937 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8100 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8029 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7954 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7920 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7938 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7854 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7991 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8070 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7782 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8303 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7826 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8033 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7504 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2936 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4959 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5000 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 103 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
| eventbrite-lyon | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-marseille | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-aix-en-provence | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-nantes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-bordeaux | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-lille | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-grenoble | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-nice | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-strasbourg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-montpellier | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-online | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| hackevents-fr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Returns an empty calendar (0 VEVENT) for country=fr on 2026-11-21. Re-test later. |
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 73361 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7444 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8326 | empty |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8490 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8522 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8105 | empty |
| meetup:finistdevs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6820 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6758 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8552 | empty |
| meetup:alpesjug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8514 | empty |
| meetup:lyonjs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6942 | empty |
| meetup:paris-philosophy-cafe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8511 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1048 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1991 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6492 | empty |
| luma-cal:iq-project-ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7000 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6992 | empty |
| luma-cal:GdgEpita | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6999 | empty |
| luma-cal:cal-1hB7mHUJ8WZ0l8h | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7026 | empty |
| luma-cal:cal-0ICm7FJKGW0OHUA | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6985 | empty |
| luma-cal:cal-R4V662MAZSQBUp5 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |

## Scrape sources

| source | status | text chars | links | detail |
| --- | --- | --- | --- | --- |
| hub-franceia | not due |  |  | slot day 1 |
| allai-fr | not due |  |  | slot day 1 |
| prairie-psai | not due |  |  | slot day 2 |
| miai | not due |  |  | slot day 2 |
| 3ia-cote-d-azur | not due |  |  | slot day 2 |
| dataia-saclay | not due |  |  | slot day 2 |
| stationf-events | skipped |  |  | js: true (Playwright arrives later) |
| systematic-paris-region | not due |  |  | slot day 4 |
| bpifrance-events | not due |  |  | slot day 4 |
| bigdataparis | not due |  |  | slot day 1 |
| vivatech | not due |  |  | slot day 1 |
| dotai | not due |  |  | slot day 1 |
| conftech-france-map | skipped |  |  | js: true (Playwright arrives later) |
| cerim-lille | deferred |  |  | cap of 4 pages per run |
| sorbonne-evenements | skipped |  |  | robots.txt disallows this path |
| telecom-paris | ready | 32000 | 313 |  |
| epita | ready | 17962 | 37 |  |
| cnrs-agenda | skipped |  |  | robots.txt disallows this path |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 159 | 139 | 20 |
| Other France | 54 | 53 | 1 |
| Unknown | 27 | 16 | 11 |
| Online (FR) | 19 | 18 | 1 |
| Lyon | 14 | 13 | 1 |
| Bordeaux | 14 | 14 | 0 |
| Rennes | 13 | 13 | 0 |
| Toulouse | 12 | 11 | 1 |
| Marseille-Aix | 10 | 10 | 0 |
| Montpellier | 10 | 10 | 0 |
| Lille | 8 | 8 | 0 |
| Nice-Sophia | 5 | 5 | 0 |
| Strasbourg | 4 | 3 | 1 |
| Grenoble | 4 | 3 | 1 |
| Nantes | 2 | 2 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 3, Nancy 2, Tremblay-en-France 2, Poitiers 2, Saint-Omer 2, Saint-Étienne 2, Bar-le-Duc 2, Limoges 1, Lézignan-Corbières 1, Dammarie-les-Lys 1, Lorient 1, Montdidier 1, Reims 1, Toulon 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1086 |
| keyword | 205 |
| window | 103 |
| excluded | 3 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 4 | AI Tech & Startup Night - Paris | meetup:nomad-founders-investorsamsterdam, brainberg-fr, briefia-meetups |
| 4 | Ahead of Time: A Hackathon by Mistral and ClickHouse | luma-paris, luma-cal:bond-paris, luma-cal:clickhouse-events, luma-cal:mistral.ai |
| 4 | What happens when agents run every layer of the company? | luma-paris, luma-cal:dust, luma-cal:bond-paris, luma-cal:corgiparis |
| 4 | Is your product agent-ready? Second Opinion x Agent Connect | luma-paris, luma-cal:bond-paris, luma-cal:alpic, luma-cal:alan.eu |
| 4 | AI Tinkerers Paris: Data Analytics | agentconfs, aitinkerers-paris, luma-cal:bond-paris, luma-cal:cal-qFg6R8OBKsMjMhr |
| 4 | Cloud Native AI Summit Europe | agentconfs, aieventlist-paris, aieventlist-europe, createwith-paris |
| 3 | GenerationAI Conference for Agentic Enterprise (Free Tickets) | meetup:paris-ai-tech-talk, meetup:paris-ai, meetup:artificial-intelligence-meetup-paris |
| 3 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr |
| 3 | Forum des 10 ans de Lyon Data Science — Data, IA & communautés | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr |
| 3 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr |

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
- meetup:search-and-data: empty (0 items) - Search, Data and AI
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
- meetup:postgres-toulouse: empty (0 items)
- meetup:python-toulouse: empty (0 items)
- meetup:intelligence-artificielle-aix-marseille: empty (0 items)
- meetup:bordeaux-ia: empty (0 items)
- meetup:meetup-postgresql-lille: empty (0 items)
- meetup:nice-natural-language-processing-meetup-group: empty (0 items) - GAP Nice AI & ML
- meetup:python-rennes: empty (0 items)
- meetup:strasbourg-dev: empty (0 items) - Build with AI - Strasbourg
- meetup:strasbourg-aws-user-group: empty (0 items)
- meetup:afterwork-ia-montpellier: empty (0 items)
- meetup:cfdatalovers: empty (0 items) - Clermont-Ferrand Data Lovers
- meetup:ai-for-dev: empty (0 items)
- meetup:it-business-club-data-cloud-dev: empty (0 items)
- luma-cal:doctolib-ai-community: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:amilabs: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:notionparis: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- WARNING meetup:postgres-toulouse: returned zero items after 7 days of items
- WARNING meetup:cfdatalovers: returned zero items after 7 days of items
- WARNING luma-cal:doctolib-ai-community: returned zero items after 7 days of items
- WARNING meetup:alpesjug: returned zero items after 7 days of items
- WARNING meetup:lyonjs: returned zero items after 7 days of items
- WARNING luma-cal:cal-1hB7mHUJ8WZ0l8h: returned zero items after 7 days of items

## Discovery (Meetup groups and Luma calendars)

- meetup nocode-france: ok, polled from now on
- meetup groupe-dutilisateurs-python-grenoble: ok, polled from now on
- meetup paris-ai-machine-learning-and-computer-vision-meetup: ok, polled from now on
- meetup ai-growth-circle: ok, polled from now on
- meetup data-science-strasbourg: ok, polled from now on
- luma generathon: ok, polled from now on
- luma blackboxai: ok, polled from now on

## Notes

- Ledger/ health/ cache files written; elapsed 171 s.
- Vanished accepted events to remove (apply handles it): les-opportunites-entrepreneuriales-de-demain-grace-a-l-ia-paris-2026-2026-12-17
