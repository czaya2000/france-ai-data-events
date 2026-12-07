# Prepare run report

- Date: 2026-12-07 (window 120 days), mode: daily
- Feed sources: 192/193 reachable (99%), 18 disabled
- Totals: fetched 2246, in-window France 636, after keyword filter 429, after dedupe 312, known 303, new 9, sent to Claude 9, deferred by cap 0
- Ledger: 1195 entries, 0 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 18 | 18 | 18 | 17 | 0 | 405 | ok |
| brainberg-fr | noisy | 195 | 159 | 74 | 73 | 33 | 0 | 2300 | ok |
| aieventlist-europe | curated | 160 | 5 | 4 | 4 | 0 | 0 | 897 | ok |
| confstech | noisy | 138 | 0 | 0 | 0 | 0 | 0 | 1158 | ok |
| luma-cal:claudecommunity | noisy | 104 | 3 | 2 | 2 | 1 | 0 | 19971 | ok |
| openagenda | noisy | 99 | 99 | 76 | 74 | 74 | 0 | 8476 | ok |
| briefia-meetups | curated | 50 | 50 | 43 | 39 | 26 | 0 | 437 | ok |
| luma-cal:genai-collective | curated | 46 | 14 | 14 | 14 | 14 | 0 | 14019 | ok |
| luma-cal:n8n-events | noisy | 40 | 9 | 3 | 3 | 3 | 0 | 12006 | ok |
| luma-paris | noisy | 38 | 38 | 14 | 14 | 14 | 0 | 318 | ok |
| devevents | noisy | 37 | 1 | 0 | 0 | 0 | 0 | 661 | ok |
| aitinkerers-paris | curated | 20 | 3 | 3 | 3 | 2 | 0 | 2578 | ok |
| luma-cal:bond-paris | noisy | 19 | 19 | 12 | 12 | 5 | 0 | 1345 | ok |
| afia | curated | 15 | 0 | 0 | 0 | 0 | 0 | 1461 | ok |
| createwith-paris | noisy | 10 | 10 | 8 | 8 | 0 | 0 | 1531 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 7991 | ok |
| meetup:ai-growth-circle | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 7884 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 9 | 9 | 9 | 8 | 0 | 8619 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7299 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 9192 | ok |
| aieventlist-paris | curated | 9 | 4 | 3 | 3 | 0 | 0 | 585 | ok |
| toulouse-tech-hub | noisy | 9 | 9 | 3 | 3 | 0 | 0 | 272 | ok |
| luma-cal:mistral.ai | noisy | 9 | 4 | 3 | 3 | 1 | 0 | 7004 | ok |
| luma-cal:clickhouse-events | noisy | 8 | 3 | 3 | 3 | 3 | 0 | 8185 | ok |
| luma-cal:cal-cedsWn0tyHau5wm | noisy | 8 | 7 | 0 | 0 | 0 | 0 | 16005 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 7116 | ok |
| luma-cal:ai-circle | noisy | 6 | 1 | 1 | 1 | 0 | 0 | 7046 | ok |
| luma-cal:datacraft | curated | 5 | 5 | 5 | 5 | 4 | 0 | 778 | ok |
| luma-cal:neo4j | noisy | 5 | 3 | 2 | 2 | 2 | 0 | 8014 | ok |
| numerique-gouv | curated | 5 | 3 | 0 | 0 | 0 | 0 | 509 | ok |
| meetup:theproductcrew | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 8593 | ok |
| meetup:ksug-in | noisy | 5 | 5 | 5 | 5 | 5 | 0 | 8740 | ok |
| luma-cal:sf-hackersquad | noisy | 5 | 0 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 4 | 4 | 3 | 3 | 3 | 0 | 8560 | ok |
| luma-cal:womenincode | noisy | 4 | 4 | 3 | 3 | 3 | 0 | 7328 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 4 | 4 | 4 | 2 | 2 | 0 | 7033 | ok |
| meetup:lyondigitalhub | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 7860 | ok |
| meetup:paris-big-data | curated | 3 | 3 | 3 | 3 | 3 | 0 | 6358 | ok |
| meetup:le-wagon-lille-coding-station | curated | 3 | 3 | 2 | 2 | 2 | 0 | 8134 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 2234 | ok |
| meetup:agile-toulouse | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8655 | ok |
| meetup:ac-cdg | noisy | 3 | 3 | 3 | 3 | 0 | 0 | 8699 | ok |
| meetup:yeeso-itwomen-network | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8545 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8537 | ok |
| meetup:lyon-data-science | curated | 2 | 1 | 1 | 1 | 1 | 0 | 8266 | ok |
| meetup:groupe-meetup-nice-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7962 | ok |
| meetup:les-meetups-de-l-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7937 | ok |
| luma-cal:cto-de-lyon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 6286 | ok |
| luma-cal:nouvellemachine | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 8013 | ok |
| luma-cal:hub-france-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7987 | ok |
| hi-paris-ics | curated | 2 | 1 | 1 | 1 | 1 | 0 | 1650 | ok |
| meetup:paris-transhumanisme | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 983 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 6979 | ok |
| meetup:agile-testing-paris | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7997 | ok |
| meetup:lyondatascience | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 8659 | ok |
| luma-cal:generathon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 3957 | ok |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 7006 | ok |
| luma-cal:softr-events | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 7993 | ok |
| meetup:paris-ai-tech-talk | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3266 | ok |
| meetup:paris-ai | curated | 1 | 1 | 1 | 1 | 0 | 0 | 4184 | ok |
| meetup:artificial-intelligence-meetup-paris | curated | 1 | 1 | 1 | 1 | 0 | 0 | 5119 | ok |
| meetup:paris-dbt-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7892 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8070 | ok |
| meetup:generative-ai-paris | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8022 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8291 | ok |
| meetup:google-developer-group-aix-en-provence | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7775 | ok |
| meetup:generative-ai-rennes | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8080 | ok |
| meetup:strasbourg-deep-learning-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8103 | ok |
| meetup:ai-first | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8112 | ok |
| luma-cal:hcompany.ai | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 4272 | ok |
| luma-cal:aificionados | curated | 1 | 1 | 1 | 1 | 1 | 0 | 5985 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7981 | ok |
| luma-cal:ai-automations-make-global-calendar | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7997 | ok |
| meetup:paris-power-bi-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 243 | ok |
| meetup:finistai-club | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1768 | ok |
| meetup:frenchproduit-toulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2393 | ok |
| meetup:data-science-responsable-et-de-confiance | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2972 | ok |
| meetup:grenoble-open-artificial-intelligence-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 3830 | ok |
| meetup:postgresql-user-group-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4224 | ok |
| meetup:nantes-java-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6561 | ok |
| meetup:aws-sbg-at-polytechnic-institute-of-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7283 | ok |
| meetup:nocode-france | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7589 | ok |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7555 | ok |
| meetup:data-science-strasbourg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8446 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7013 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6925 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8117 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8677 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8500 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8465 | ok |
| meetup:mindstone-lyon-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8911 | ok |
| meetup:mug-toulouse-mobile-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8323 | ok |
| meetup:finistdevs | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7901 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8244 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8528 | ok |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8521 | ok |
| meetup:cara-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6898 | ok |
| meetup:strasbourg-net-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8516 | ok |
| meetup:meetup-programmez | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8500 | ok |
| meetup:le-meetup-du-laptop-ux-creation | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8590 | ok |
| luma-cal:cal-xnDQkTnb7w62AMf | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 118 | ok |
| luma-cal:bioptimus | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 984 | ok |
| luma-cal:cal-TuVMkyvAzpvdxMP | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1125 | ok |
| luma-cal:cal-qudVygmQRdEbrKC | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3003 | ok |
| luma-cal:complexintelligence | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3105 | ok |
| luma-cal:wimlds_paris | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3962 | ok |
| luma-cal:blackboxai | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 4897 | ok |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6102 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6992 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6975 | ok |
| luma-cal:alpic | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7014 | ok |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7074 | ok |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6925 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7006 | ok |
| luma-cal:alan.eu | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8090 | ok |
| luma-cal:Paris-hardware-meetup | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8003 | ok |
| luma-cal:cal-QEWfkaGcHSASBfq | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8005 | ok |
| meetup:generative-ai-nantes | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 253 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1132 | empty |
| meetup:paris-dataladies | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2128 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7240 | empty |
| meetup:paris-apache-airflow-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8030 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8047 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7934 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7943 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7785 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7948 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7927 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7868 | empty |
| meetup:health-data-hub | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8059 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8011 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8082 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7912 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7793 | empty |
| meetup:latoulboxducloudnatif | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7914 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8063 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8087 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7914 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7421 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8085 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:ianancy | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8062 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7945 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2998 | empty |
| luma-cal:dust | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3292 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5008 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5212 | empty |
| luma-cal:genainetwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6984 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 156 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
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
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 86649 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6944 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7018 | empty |
| meetup:wptoulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8302 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 8559 | FAILED: HTTP 404 |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6967 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8336 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8337 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8352 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8350 | empty |
| meetup:parisapi | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6992 | empty |
| meetup:alpesjug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8497 | empty |
| meetup:lyonjs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8518 | empty |
| meetup:maxsessions | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8398 | empty |
| meetup:rladies-limoges | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8509 | empty |
| meetup:paris-philosophy-cafe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8563 | empty |
| luma-cal:cal-REHoVKcirC6ap3b | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2051 | empty |
| luma-cal:cal-2RFnNXsSmBv6jxb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2130 | empty |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5048 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6290 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6970 | empty |
| luma-cal:corgiparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6968 | empty |
| luma-cal:exapto | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6991 | empty |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6774 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7005 | empty |
| luma-cal:iq-project-ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7101 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6985 | empty |
| luma-cal:augmented-thiga | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7311 | empty |
| luma-cal:GdgEpita | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7934 | empty |
| luma-cal:cal-1hB7mHUJ8WZ0l8h | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7900 | empty |
| luma-cal:cal-8yPHi9oITkCB5CI | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| luma-cal:cal-0ICm7FJKGW0OHUA | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |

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
| hub-franceia | unchanged | 14119 | 53 | page text hash unchanged |
| allai-fr | FAILED |  |  | HTTP 403 |
| bigdataparis | skipped |  |  | robots.txt disallows this path |
| vivatech | FAILED |  |  | HTTP 403 |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 134 | 131 | 3 |
| Other France | 41 | 41 | 0 |
| Unknown | 28 | 27 | 1 |
| Online (FR) | 22 | 17 | 5 |
| Lyon | 12 | 12 | 0 |
| Bordeaux | 12 | 12 | 0 |
| Rennes | 12 | 12 | 0 |
| Toulouse | 12 | 12 | 0 |
| Montpellier | 9 | 9 | 0 |
| Marseille-Aix | 8 | 8 | 0 |
| Lille | 6 | 6 | 0 |
| Nice-Sophia | 5 | 5 | 0 |
| Grenoble | 5 | 5 | 0 |
| Strasbourg | 3 | 3 | 0 |
| Nantes | 3 | 3 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 3, Tremblay-en-France 2, Saint-Étienne 2, Bar-le-Duc 2, Quimper 1, Nancy 1, Lézignan-Corbières 1, Lorient 1, Montdidier 1, Le François 1, Royan 1, Rochefort 1, Vesoul 1, Vienne 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1499 |
| keyword | 204 |
| window | 108 |
| cancelled | 3 |
| excluded | 3 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr, briefia-meetups, createwith-paris |
| 5 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr, briefia-meetups |
| 5 | AI Tech & Startup Night - Paris | meetup:nomad-founders-investorsamsterdam, brainberg-fr, briefia-meetups, createwith-paris |
| 5 | Is your product agent-ready? Second Opinion x Agent Connect | luma-paris, luma-cal:bond-paris, luma-cal:alpic, luma-cal:alan.eu, brainberg-fr |
| 5 | AI Tinkerers Paris: Data Analytics | agentconfs, aitinkerers-paris, luma-cal:bond-paris, luma-cal:cal-qFg6R8OBKsMjMhr, createwith-paris |
| 4 | AI Webinar (Diagrid and AWS) - Durable Execution for Agents | meetup:paris-ai-tech-talk, meetup:paris-ai, meetup:artificial-intelligence-meetup-paris, briefia-meetups |
| 4 | L'IA dans mon navigateur / Adapter vos APIs à un monde d'agents / Apéro | meetup:nantes-java-user-group, meetup:l-apero-de-l-ia, brainberg-fr |
| 3 | Serverless & IA : Go vs Python et Helpdesk automatisé | meetup:aws-lyon-amazon-web-services-user-group, brainberg-fr, briefia-meetups |
| 3 | IA & santé mentale | meetup:strasbourg-deep-learning-meetup, brainberg-fr, briefia-meetups |
| 3 | Le rendez-vous des AI Builders #14 - Hosted by « ever-T / Groupe Wold » | meetup:ai-first, brainberg-fr, createwith-paris |

## Failed or empty sources

- meetup:rencontres-tech-innovation: FAILED (HTTP 404)
- meetup:pydata-paris: empty (0 items) - Compute! Paris (ex PyData Paris)
- meetup:compute-paris: empty (0 items) - alias group of pydata-paris, same calendar
- meetup:paris-dataladies: empty (0 items)
- meetup:paris-big-data-meetup: empty (0 items)
- meetup:paris-apache-airflow-meetup: empty (0 items)
- meetup:paris-machine-learning-study-group-in-english-meetup: empty (0 items)
- meetup:paris-women-in-machine-learning-data-science: empty (0 items) - WiMLDS Paris
- meetup:mlops-paris: empty (0 items)
- meetup:paris-nlp: empty (0 items)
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
- meetup:bordeaux-ia: empty (0 items)
- meetup:meetup-postgresql-lille: empty (0 items)
- meetup:nice-natural-language-processing-meetup-group: empty (0 items) - GAP Nice AI & ML
- meetup:python-rennes: empty (0 items)
- meetup:strasbourg-dev: empty (0 items) - Build with AI - Strasbourg
- meetup:strasbourg-aws-user-group: empty (0 items)
- meetup:afterwork-ia-montpellier: empty (0 items)
- meetup:ianancy: empty (0 items) - Nancy
- meetup:cfdatalovers: empty (0 items) - Clermont-Ferrand Data Lovers
- meetup:ai-for-dev: empty (0 items)
- meetup:it-business-club-data-cloud-dev: empty (0 items)
- luma-cal:doctolib-ai-community: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:dust: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:amilabs: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:notionparis: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:genainetwork: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.

## Discovery (Meetup groups and Luma calendars)

- meetup generative-ai-nantes: ok, polled from now on
- luma sf-hackersquad: ok, polled from now on

## Notes

- Ledger/ health/ cache files written; elapsed 190 s.
