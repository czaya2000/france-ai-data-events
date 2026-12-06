# Prepare run report

- Date: 2026-12-06 (window 120 days), mode: daily
- Feed sources: 194/197 reachable (98%), 12 disabled
- Totals: fetched 2481, in-window France 858, after keyword filter 466, after dedupe 332, known 319, new 13, sent to Claude 13, deferred by cap 0
- Ledger: 1151 entries, 28 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1016 | 17 | 17 | 17 | 16 | 0 | 251 | ok |
| brainberg-fr | noisy | 190 | 154 | 74 | 72 | 21 | 0 | 2970 | ok |
| aieventlist-europe | curated | 154 | 4 | 3 | 3 | 0 | 0 | 1266 | ok |
| confstech | noisy | 138 | 0 | 0 | 0 | 0 | 0 | 1096 | ok |
| luma-cal:claudecommunity | noisy | 102 | 2 | 2 | 2 | 1 | 0 | 21015 | ok |
| openagenda | noisy | 98 | 98 | 75 | 73 | 73 | 0 | 9104 | ok |
| eventbrite-paris | noisy | 87 | 84 | 35 | 35 | 35 | 0 | 87694 | ok |
| eventbrite-toulouse | noisy | 71 | 61 | 3 | 3 | 3 | 0 | 92366 | ok |
| eventbrite-nantes | noisy | 65 | 57 | 5 | 5 | 5 | 0 | 103121 | ok |
| eventbrite-marseille | noisy | 50 | 44 | 3 | 3 | 3 | 0 | 86395 | ok |
| briefia-meetups | curated | 45 | 45 | 42 | 40 | 16 | 0 | 423 | ok |
| luma-cal:genai-collective | curated | 42 | 12 | 12 | 12 | 12 | 0 | 13993 | ok |
| luma-cal:n8n-events | noisy | 40 | 9 | 3 | 3 | 3 | 0 | 12008 | ok |
| luma-paris | noisy | 36 | 36 | 13 | 13 | 13 | 0 | 166 | ok |
| devevents | noisy | 26 | 1 | 1 | 1 | 1 | 0 | 963 | ok |
| aitinkerers-paris | curated | 20 | 3 | 3 | 3 | 2 | 0 | 1704 | ok |
| luma-cal:bond-paris | noisy | 19 | 19 | 12 | 12 | 5 | 0 | 1093 | ok |
| afia | curated | 15 | 0 | 0 | 0 | 0 | 0 | 2260 | ok |
| createwith-paris | noisy | 10 | 10 | 8 | 8 | 0 | 0 | 737 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 7952 | ok |
| meetup:ai-growth-circle | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 8412 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 9 | 9 | 9 | 8 | 0 | 8682 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7311 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8713 | ok |
| luma-cal:mistral.ai | noisy | 10 | 4 | 3 | 3 | 1 | 0 | 7002 | ok |
| luma-cal:clickhouse-events | noisy | 9 | 3 | 3 | 3 | 3 | 0 | 8010 | ok |
| aieventlist-paris | curated | 8 | 3 | 2 | 2 | 0 | 0 | 612 | ok |
| toulouse-tech-hub | noisy | 8 | 8 | 3 | 3 | 0 | 0 | 498 | ok |
| luma-cal:cal-cedsWn0tyHau5wm | noisy | 8 | 7 | 0 | 0 | 0 | 0 | 16003 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 7060 | ok |
| luma-cal:cal-ouvsbv3Gj9kvRGD | noisy | 7 | 0 | 0 | 0 | 0 | 0 | 8008 | ok |
| luma-cal:ai-circle | noisy | 6 | 1 | 1 | 1 | 0 | 0 | 7024 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 5 | 5 | 4 | 4 | 4 | 0 | 8189 | ok |
| luma-cal:datacraft | curated | 5 | 5 | 5 | 5 | 4 | 0 | 881 | ok |
| numerique-gouv | curated | 5 | 3 | 0 | 0 | 0 | 0 | 673 | ok |
| meetup:theproductcrew | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 8651 | ok |
| luma-cal:womenincode | noisy | 4 | 4 | 3 | 3 | 3 | 0 | 7097 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 4 | 4 | 4 | 3 | 3 | 0 | 7086 | ok |
| meetup:lyondigitalhub | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 8281 | ok |
| meetup:paris-big-data | curated | 3 | 3 | 3 | 3 | 3 | 0 | 6285 | ok |
| meetup:le-wagon-lille-coding-station | curated | 3 | 3 | 2 | 2 | 2 | 0 | 8036 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 2087 | ok |
| luma-cal:neo4j | noisy | 3 | 2 | 2 | 2 | 2 | 0 | 7999 | ok |
| meetup:agile-toulouse | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8585 | ok |
| meetup:ac-cdg | noisy | 3 | 3 | 3 | 3 | 0 | 0 | 8620 | ok |
| meetup:yeeso-itwomen-network | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8567 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 7032 | ok |
| luma-cal:generathon | noisy | 3 | 3 | 1 | 1 | 0 | 0 | 2998 | ok |
| meetup:lyon-data-science | curated | 2 | 1 | 1 | 1 | 1 | 0 | 8168 | ok |
| meetup:groupe-meetup-nice-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8016 | ok |
| meetup:les-meetups-de-l-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7908 | ok |
| luma-cal:cto-de-lyon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 6078 | ok |
| luma-cal:nouvellemachine | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7997 | ok |
| hi-paris-ics | curated | 2 | 1 | 1 | 1 | 1 | 0 | 1886 | ok |
| meetup:paris-transhumanisme | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 1036 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 6981 | ok |
| meetup:agile-testing-paris | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 6504 | ok |
| meetup:lyondatascience | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 8699 | ok |
| meetup:ksug-in | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8466 | ok |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 7023 | ok |
| luma-cal:softr-events | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 8004 | ok |
| meetup:paris-ai-tech-talk | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3259 | ok |
| meetup:paris-ai | curated | 1 | 1 | 1 | 1 | 0 | 0 | 4167 | ok |
| meetup:artificial-intelligence-meetup-paris | curated | 1 | 1 | 1 | 1 | 0 | 0 | 5195 | ok |
| meetup:paris-dbt-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7905 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8252 | ok |
| meetup:generative-ai-paris | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7972 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8029 | ok |
| meetup:google-developer-group-aix-en-provence | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8017 | ok |
| meetup:nice-natural-language-processing-meetup-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8014 | ok |
| meetup:generative-ai-rennes | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8156 | ok |
| meetup:strasbourg-deep-learning-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8051 | ok |
| meetup:ai-first | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8046 | ok |
| luma-cal:hcompany.ai | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 4036 | ok |
| luma-cal:aificionados | curated | 1 | 1 | 1 | 1 | 1 | 0 | 6000 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7978 | ok |
| luma-cal:ai-automations-make-global-calendar | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8001 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8001 | ok |
| meetup:paris-power-bi-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 248 | ok |
| meetup:finistai-club | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1647 | ok |
| meetup:frenchproduit-toulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2682 | ok |
| meetup:data-science-responsable-et-de-confiance | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2944 | ok |
| meetup:grenoble-open-artificial-intelligence-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 3994 | ok |
| meetup:postgresql-user-group-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 3998 | ok |
| meetup:nantes-java-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5633 | ok |
| meetup:aws-sbg-at-polytechnic-institute-of-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6450 | ok |
| meetup:nocode-france | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6521 | ok |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6510 | ok |
| meetup:data-science-strasbourg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8490 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7089 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7033 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8205 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8486 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8391 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8391 | ok |
| meetup:mindstone-lyon-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8481 | ok |
| meetup:mug-toulouse-mobile-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8484 | ok |
| meetup:finistdevs | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8384 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8278 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8539 | ok |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8490 | ok |
| meetup:cara-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6917 | ok |
| meetup:strasbourg-net-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8490 | ok |
| meetup:meetup-programmez | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8534 | ok |
| meetup:le-meetup-du-laptop-ux-creation | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8541 | ok |
| luma-cal:bioptimus | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 58 | ok |
| luma-cal:cal-TuVMkyvAzpvdxMP | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 982 | ok |
| luma-cal:cal-qudVygmQRdEbrKC | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1597 | ok |
| luma-cal:complexintelligence | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2141 | ok |
| luma-cal:wimlds_paris | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2529 | ok |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4567 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 5583 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7005 | ok |
| luma-cal:alpic | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6935 | ok |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7000 | ok |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6997 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7001 | ok |
| luma-cal:alan.eu | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8000 | ok |
| luma-cal:Paris-hardware-meetup | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8023 | ok |
| luma-cal:cal-QEWfkaGcHSASBfq | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8145 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 303 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1165 | empty |
| meetup:paris-dataladies | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2138 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7188 | empty |
| meetup:paris-apache-airflow-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7994 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8091 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7911 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7888 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7938 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7922 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8066 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7992 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7704 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8053 | empty |
| meetup:health-data-hub | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8026 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7907 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8040 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7862 | empty |
| meetup:latoulboxducloudnatif | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7953 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7851 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:ianancy | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2977 | empty |
| luma-cal:dust | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3103 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5010 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5052 | empty |
| luma-cal:genainetwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6997 | empty |
| eventbrite-lyon | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 111517 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-aix-en-provence | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 117514 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-bordeaux | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 93004 | FAILED: The operation was aborted due to timeout |
| eventbrite-lille | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 107008 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-grenoble | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 32307 | FAILED: The operation was aborted due to timeout |
| eventbrite-nice | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 30613 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 15651 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-strasbourg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 17509 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-montpellier | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 15896 | disabled: Eventbrite answered HTTP 429; disabled for the rest of this run |
| eventbrite-online | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 429); not retried |
| hackevents-fr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Returns an empty calendar (0 VEVENT) for country=fr on 2026-11-21. Re-test later. |
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 84623 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8464 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6997 | empty |
| meetup:wptoulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8486 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 8510 | FAILED: HTTP 404 |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6900 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8364 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8311 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8298 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8512 | empty |
| meetup:parisapi | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7025 | empty |
| meetup:alpesjug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8518 | empty |
| meetup:lyonjs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8487 | empty |
| meetup:maxsessions | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8486 | empty |
| meetup:rladies-limoges | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8483 | empty |
| meetup:paris-philosophy-cafe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8503 | empty |
| luma-cal:cal-REHoVKcirC6ap3b | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 997 | empty |
| luma-cal:cal-2RFnNXsSmBv6jxb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 995 | empty |
| luma-cal:blackboxai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3585 | empty |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3867 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4992 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6061 | empty |
| luma-cal:corgiparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6548 | empty |
| luma-cal:exapto | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6968 | empty |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7002 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6990 | empty |
| luma-cal:iq-project-ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6972 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7826 | empty |
| luma-cal:augmented-thiga | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| luma-cal:GdgEpita | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| luma-cal:cal-1hB7mHUJ8WZ0l8h | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8026 | empty |
| luma-cal:cal-8yPHi9oITkCB5CI | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| luma-cal:cal-0ICm7FJKGW0OHUA | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |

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
| Paris | 154 | 146 | 8 |
| Other France | 43 | 41 | 2 |
| Unknown | 28 | 28 | 0 |
| Online (FR) | 17 | 17 | 0 |
| Lyon | 12 | 12 | 0 |
| Bordeaux | 12 | 12 | 0 |
| Rennes | 12 | 12 | 0 |
| Toulouse | 11 | 11 | 0 |
| Marseille-Aix | 10 | 10 | 0 |
| Montpellier | 9 | 9 | 0 |
| Nice-Sophia | 6 | 6 | 0 |
| Lille | 5 | 5 | 0 |
| Nantes | 5 | 2 | 3 |
| Grenoble | 5 | 5 | 0 |
| Strasbourg | 3 | 3 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 3, Tremblay-en-France 2, Saint-Étienne 2, Bar-le-Duc 2, Quimper 1, Nancy 1, Vertou 1, Sautron 1, Lézignan-Corbières 1, Lorient 1, Montdidier 1, Le François 1, Royan 1, Rochefort 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1489 |
| keyword | 380 |
| window | 131 |
| excluded | 12 |
| cancelled | 3 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | AI Tech & Startup Night - Paris | meetup:nomad-founders-investorsamsterdam, brainberg-fr, briefia-meetups, createwith-paris |
| 5 | Is your product agent-ready? Second Opinion x Agent Connect | luma-paris, luma-cal:bond-paris, luma-cal:alpic, luma-cal:alan.eu, brainberg-fr |
| 5 | AI Tinkerers Paris: Data Analytics | agentconfs, aitinkerers-paris, luma-cal:bond-paris, luma-cal:cal-qFg6R8OBKsMjMhr, createwith-paris |
| 4 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr, createwith-paris |
| 4 | L'IA dans mon navigateur / Adapter vos APIs à un monde d'agents / Apéro | meetup:nantes-java-user-group, meetup:l-apero-de-l-ia, brainberg-fr |
| 4 | Future Intelligence - L'IA au service de l'environnement | eventbrite-toulouse, brainberg-fr, briefia-meetups |
| 3 | AI Webinar (Diagrid and AWS) - Durable Execution for Agents | meetup:paris-ai-tech-talk, meetup:paris-ai, meetup:artificial-intelligence-meetup-paris |
| 3 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr |
| 3 | Serverless & IA : Go vs Python et Helpdesk automatisé | meetup:aws-lyon-amazon-web-services-user-group, brainberg-fr, briefia-meetups |
| 3 | Le rendez-vous des AI Builders #14 - Hosted by « ever-T / Groupe Wold » | meetup:ai-first, brainberg-fr, createwith-paris |

## Failed or empty sources

- eventbrite-bordeaux: FAILED (The operation was aborted due to timeout)
- eventbrite-grenoble: FAILED (The operation was aborted due to timeout)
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

## Notes

- Ledger/ health/ cache files written; elapsed 295 s.
- Vanished accepted events to remove (apply handles it): les-opportunites-entrepreneuriales-de-demain-grace-a-l-ia-paris-2026-2026-12-17
