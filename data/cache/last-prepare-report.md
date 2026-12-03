# Prepare run report

- Date: 2026-12-03 (window 120 days), mode: daily
- Feed sources: 188/188 reachable (100%), 15 disabled
- Totals: fetched 2086, in-window France 878, after keyword filter 529, after dedupe 367, known 332, new 35, sent to Claude 35, deferred by cap 0
- Ledger: 1189 entries, 71 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 598 | 14 | 14 | 14 | 13 | 0 | 167 | ok |
| brainberg-fr | noisy | 197 | 166 | 84 | 82 | 25 | 0 | 1316 | ok |
| aieventlist-europe | curated | 161 | 8 | 7 | 7 | 0 | 0 | 1072 | ok |
| confstech | noisy | 138 | 1 | 0 | 0 | 0 | 0 | 1041 | ok |
| openagenda | noisy | 120 | 120 | 92 | 88 | 88 | 0 | 8496 | ok |
| luma-cal:claudecommunity | noisy | 104 | 1 | 1 | 1 | 0 | 0 | 21206 | ok |
| eventbrite-paris | noisy | 83 | 78 | 34 | 34 | 34 | 0 | 81585 | ok |
| eventbrite-lyon | noisy | 67 | 55 | 5 | 5 | 4 | 0 | 92261 | ok |
| eventbrite-toulouse | noisy | 57 | 53 | 3 | 3 | 3 | 0 | 91845 | ok |
| luma-cal:n8n-events | noisy | 50 | 15 | 6 | 6 | 6 | 0 | 11928 | ok |
| briefia-meetups | curated | 50 | 50 | 47 | 45 | 17 | 0 | 251 | ok |
| luma-cal:genai-collective | curated | 49 | 14 | 14 | 13 | 13 | 0 | 13984 | ok |
| luma-paris | noisy | 34 | 34 | 14 | 14 | 14 | 0 | 263 | ok |
| luma-cal:bond-paris | noisy | 27 | 27 | 19 | 19 | 11 | 0 | 1165 | ok |
| devevents | noisy | 25 | 0 | 0 | 0 | 0 | 0 | 231 | ok |
| aitinkerers-paris | curated | 20 | 3 | 3 | 3 | 2 | 0 | 1998 | ok |
| afia | curated | 15 | 0 | 0 | 0 | 0 | 0 | 1914 | ok |
| aieventlist-paris | curated | 12 | 7 | 6 | 6 | 2 | 0 | 378 | ok |
| luma-cal:clickhouse-events | noisy | 11 | 4 | 4 | 4 | 3 | 0 | 8006 | ok |
| toulouse-tech-hub | noisy | 11 | 10 | 3 | 3 | 0 | 0 | 263 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 3589 | ok |
| meetup:ai-growth-circle | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 4046 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8702 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8755 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8798 | ok |
| luma-cal:cal-cedsWn0tyHau5wm | noisy | 9 | 8 | 1 | 1 | 1 | 0 | 15970 | ok |
| luma-cal:mistral.ai | noisy | 8 | 5 | 4 | 4 | 1 | 0 | 5005 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 7 | 7 | 6 | 6 | 6 | 0 | 8236 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 8687 | ok |
| luma-cal:datacraft | curated | 6 | 6 | 6 | 6 | 5 | 0 | 849 | ok |
| createwith-paris | noisy | 6 | 6 | 6 | 6 | 0 | 0 | 1365 | ok |
| numerique-gouv | curated | 6 | 4 | 1 | 1 | 1 | 0 | 320 | ok |
| luma-cal:ai-circle | noisy | 6 | 1 | 1 | 1 | 0 | 0 | 6953 | ok |
| luma-cal:cal-ouvsbv3Gj9kvRGD | noisy | 6 | 0 | 0 | 0 | 0 | 0 | 8058 | ok |
| luma-cal:womenincode | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 7215 | ok |
| meetup:theproductcrew | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 8668 | ok |
| meetup:paris-big-data | curated | 4 | 4 | 4 | 4 | 4 | 0 | 6275 | ok |
| meetup:le-wagon-lille-coding-station | curated | 4 | 4 | 3 | 3 | 3 | 0 | 8147 | ok |
| hi-paris-ics | curated | 4 | 3 | 3 | 3 | 3 | 0 | 1502 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 4 | 4 | 3 | 3 | 3 | 0 | 3368 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 4 | 4 | 4 | 3 | 3 | 0 | 3465 | ok |
| meetup:ac-cdg | noisy | 4 | 4 | 4 | 4 | 0 | 0 | 8620 | ok |
| meetup:yeeso-itwomen-network | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 8568 | ok |
| meetup:lyondigitalhub | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 8248 | ok |
| luma-cal:generathon | noisy | 4 | 4 | 2 | 1 | 0 | 0 | 130 | ok |
| luma-cal:alpic | noisy | 4 | 2 | 2 | 2 | 0 | 0 | 7017 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 2124 | ok |
| luma-cal:neo4j | noisy | 3 | 2 | 2 | 2 | 2 | 0 | 7997 | ok |
| meetup:agile-testing-paris | noisy | 3 | 3 | 3 | 3 | 3 | 0 | 6590 | ok |
| meetup:agile-toulouse | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 7475 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8528 | ok |
| meetup:lyon-data-science | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8254 | ok |
| meetup:groupe-meetup-nice-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8028 | ok |
| meetup:strasbourg-deep-learning-meetup | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8031 | ok |
| meetup:les-meetups-de-l-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7983 | ok |
| luma-cal:cto-de-lyon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 5986 | ok |
| luma-cal:nouvellemachine | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8060 | ok |
| meetup:lyondatascience | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 7294 | ok |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 2 | 2 | 1 | 1 | 1 | 0 | 8560 | ok |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 2007 | ok |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 6092 | ok |
| luma-cal:softr-events | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 8006 | ok |
| luma-cal:Paris-hardware-meetup | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 7953 | ok |
| meetup:paris-dbt-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7958 | ok |
| meetup:paris-apache-airflow-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7996 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8019 | ok |
| meetup:health-data-hub | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8081 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8000 | ok |
| meetup:latoulboxducloudnatif | curated | 1 | 1 | 0 | 0 | 0 | 0 | 8010 | ok |
| meetup:google-developer-group-aix-en-provence | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7997 | ok |
| meetup:generative-ai-rennes | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8083 | ok |
| meetup:ianancy | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7995 | ok |
| meetup:ai-first | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8031 | ok |
| luma-cal:dust | curated | 1 | 1 | 1 | 1 | 0 | 0 | 3165 | ok |
| luma-cal:hcompany.ai | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 4094 | ok |
| luma-cal:aificionados | curated | 1 | 1 | 1 | 1 | 1 | 0 | 6162 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8013 | ok |
| luma-cal:ai-automations-make-global-calendar | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7983 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7923 | ok |
| meetup:nocode-france | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 127 | ok |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 983 | ok |
| meetup:data-science-strasbourg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4505 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4102 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4585 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7215 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7270 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7615 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8479 | ok |
| meetup:mindstone-lyon-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8518 | ok |
| meetup:mug-toulouse-mobile-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8434 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6744 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 6978 | ok |
| meetup:parisapi | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8544 | ok |
| meetup:maxsessions | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6838 | ok |
| meetup:rladies-limoges | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6967 | ok |
| meetup:cara-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8423 | ok |
| meetup:strasbourg-net-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8529 | ok |
| meetup:meetup-programmez | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8488 | ok |
| meetup:ksug-in | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8510 | ok |
| meetup:le-meetup-du-laptop-ux-creation | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7016 | ok |
| luma-cal:blackboxai | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 984 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3005 | ok |
| luma-cal:exapto | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4155 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 5126 | ok |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6964 | ok |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7045 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7039 | ok |
| luma-cal:augmented-thiga | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7045 | ok |
| luma-cal:alan.eu | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7973 | ok |
| luma-cal:cal-8yPHi9oITkCB5CI | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8009 | ok |
| luma-cal:cal-QEWfkaGcHSASBfq | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8022 | ok |
| meetup:grenoble-open-artificial-intelligence-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:postgresql-user-group-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:nantes-java-user-group | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| meetup:aws-sbg-at-polytechnic-institute-of-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| luma-cal:cal-REHoVKcirC6ap3b | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| luma-cal:cal-2RFnNXsSmBv6jxb | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| luma-cal:cal-qudVygmQRdEbrKC | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| luma-cal:complexintelligence | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| luma-cal:wimlds_paris | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 174 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1115 | empty |
| meetup:paris-dataladies | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2088 | empty |
| meetup:paris-ai-tech-talk | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3112 | empty |
| meetup:paris-ai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 4082 | empty |
| meetup:artificial-intelligence-meetup-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5089 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7106 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8041 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7813 | empty |
| meetup:generative-ai-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8019 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8027 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7964 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7917 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7725 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8034 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7741 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7898 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8166 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2986 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4985 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5112 | empty |
| luma-cal:genainetwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6924 | empty |
| eventbrite-marseille | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 104508 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-aix-en-provence | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 110008 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-nantes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 111509 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-bordeaux | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 95507 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-lille | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 96907 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-grenoble | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 18422 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-nice | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 16687 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 18655 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-strasbourg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1 | disabled: Eventbrite blocked this run (HTTP 429); not retried |
| eventbrite-montpellier | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 429); not retried |
| eventbrite-online | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 429); not retried |
| hackevents-fr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Returns an empty calendar (0 VEVENT) for country=fr on 2026-11-21. Re-test later. |
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 74885 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8449 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8422 | empty |
| meetup:wptoulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8457 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6977 | empty |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8494 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8294 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8328 | empty |
| meetup:finistdevs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8347 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8160 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8508 | empty |
| meetup:alpesjug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8478 | empty |
| meetup:lyonjs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8465 | empty |
| meetup:paris-philosophy-cafe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8470 | empty |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1093 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2082 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3062 | empty |
| luma-cal:corgiparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4038 | empty |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5996 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6991 | empty |
| luma-cal:iq-project-ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7008 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6977 | empty |
| luma-cal:GdgEpita | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6998 | empty |
| luma-cal:cal-1hB7mHUJ8WZ0l8h | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| luma-cal:cal-0ICm7FJKGW0OHUA | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6988 | empty |
| luma-cal:cal-R4V662MAZSQBUp5 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |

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
| systematic-paris-region | ready | 2104 | 4 |  |
| bpifrance-events | ready | 3125 | 11 |  |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 175 | 147 | 28 |
| Other France | 52 | 51 | 1 |
| Unknown | 26 | 23 | 3 |
| Online (FR) | 18 | 18 | 0 |
| Lyon | 14 | 13 | 1 |
| Bordeaux | 14 | 14 | 0 |
| Rennes | 12 | 12 | 0 |
| Toulouse | 11 | 10 | 1 |
| Marseille-Aix | 10 | 10 | 0 |
| Montpellier | 10 | 10 | 0 |
| Lille | 8 | 8 | 0 |
| Nice-Sophia | 5 | 5 | 0 |
| Grenoble | 5 | 4 | 1 |
| Strasbourg | 4 | 4 | 0 |
| Nantes | 3 | 3 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 3, Nancy 2, Tremblay-en-France 2, Saint-Étienne 2, Bar-le-Duc 2, Limoges 1, Chambéry 1, Lézignan-Corbières 1, Dammarie-les-Lys 1, Lorient 1, Montdidier 1, Reims 1, Toulon 1, Le François 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1084 |
| keyword | 339 |
| window | 123 |
| excluded | 10 |
| long | 1 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | Is your product agent-ready? Second Opinion x Agent Connect | luma-paris, luma-cal:bond-paris, luma-cal:alpic, luma-cal:alan.eu, brainberg-fr |
| 5 | AI Tinkerers Paris: Data Analytics | agentconfs, aitinkerers-paris, luma-cal:bond-paris, luma-cal:cal-qFg6R8OBKsMjMhr, createwith-paris |
| 4 | AI Tech & Startup Night - Paris | meetup:nomad-founders-investorsamsterdam, brainberg-fr, briefia-meetups |
| 4 | Apéro de l'IA | meetup:l-apero-de-l-ia, meetup:nantes-java-user-group, brainberg-fr |
| 4 | Ahead of Time: A Hackathon by Mistral and ClickHouse | luma-paris, luma-cal:bond-paris, luma-cal:clickhouse-events, luma-cal:mistral.ai |
| 4 | Future Intelligence - L'IA au service de l'environnement | eventbrite-toulouse, brainberg-fr, briefia-meetups |
| 3 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr |
| 3 | Forum des 10 ans de Lyon Data Science — Data, IA & communautés | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr |
| 3 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr |
| 3 | À travers les yeux d’une IA : atelier découverte de la data science | meetup:le-wagon-bordeaux-coding-station-bootcamp, brainberg-fr, briefia-meetups |

## Failed or empty sources

- meetup:pydata-paris: empty (0 items) - Compute! Paris (ex PyData Paris)
- meetup:compute-paris: empty (0 items) - alias group of pydata-paris, same calendar
- meetup:paris-dataladies: empty (0 items)
- meetup:paris-ai-tech-talk: empty (0 items) - Paris AI Developers Group
- meetup:paris-ai: empty (0 items) - Paris Enterprise AI
- meetup:artificial-intelligence-meetup-paris: empty (0 items) - AICamp Paris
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
- luma-cal:genainetwork: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- WARNING meetup:paris-dataladies: returned zero items after 7 days of items
- WARNING meetup:paris-ai-tech-talk: returned zero items after 7 days of items
- WARNING meetup:paris-ai: returned zero items after 7 days of items
- WARNING meetup:artificial-intelligence-meetup-paris: returned zero items after 7 days of items
- WARNING luma-cal:genainetwork: returned zero items after 7 days of items
- WARNING meetup:wptoulouse: returned zero items after 7 days of items

## Discovery (Meetup groups and Luma calendars)

- meetup grenoble-open-artificial-intelligence-meetup-group: ok, polled from now on
- meetup postgresql-user-group-paris: ok, polled from now on
- meetup nantes-java-user-group: ok, polled from now on
- meetup aws-sbg-at-polytechnic-institute-of-paris: ok, polled from now on
- luma cal-REHoVKcirC6ap3b: ok, polled from now on
- luma cal-2RFnNXsSmBv6jxb: ok, polled from now on
- luma cal-qudVygmQRdEbrKC: ok, polled from now on
- luma complexintelligence: ok, polled from now on
- luma wimlds_paris: ok, polled from now on

## Notes

- Ledger/ health/ cache files written; elapsed 282 s.
- Vanished accepted events to remove (apply handles it): les-opportunites-entrepreneuriales-de-demain-grace-a-l-ia-paris-2026-2026-12-17
