# Prepare run report

- Date: 2026-12-09 (window 120 days), mode: daily
- Feed sources: 194/195 reachable (99%), 18 disabled
- Totals: fetched 2211, in-window France 591, after keyword filter 394, after dedupe 292, known 280, new 12, sent to Claude 12, deferred by cap 0
- Ledger: 1145 entries, 96 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 17 | 17 | 17 | 17 | 0 | 466 | ok |
| brainberg-fr | noisy | 171 | 137 | 58 | 57 | 30 | 0 | 2224 | ok |
| aieventlist-europe | curated | 167 | 5 | 4 | 4 | 0 | 0 | 999 | ok |
| confstech | noisy | 138 | 0 | 0 | 0 | 0 | 0 | 1094 | ok |
| luma-cal:claudecommunity | noisy | 92 | 2 | 1 | 1 | 1 | 0 | 17995 | ok |
| openagenda | noisy | 90 | 90 | 73 | 70 | 70 | 0 | 8352 | ok |
| briefia-meetups | curated | 50 | 50 | 46 | 41 | 24 | 0 | 427 | ok |
| devevents | noisy | 45 | 2 | 0 | 0 | 0 | 0 | 383 | ok |
| luma-cal:genai-collective | curated | 43 | 14 | 14 | 14 | 14 | 0 | 14007 | ok |
| luma-paris | noisy | 37 | 37 | 9 | 9 | 9 | 0 | 596 | ok |
| luma-cal:n8n-events | noisy | 34 | 9 | 3 | 3 | 3 | 0 | 12020 | ok |
| luma-cal:bond-paris | noisy | 27 | 27 | 16 | 16 | 9 | 0 | 1078 | ok |
| aitinkerers-paris | curated | 20 | 1 | 1 | 1 | 1 | 0 | 2809 | ok |
| afia | curated | 15 | 0 | 0 | 0 | 0 | 0 | 2197 | ok |
| luma-cal:clayclubs | noisy | 15 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| luma-cal:clickhouse-events | noisy | 13 | 6 | 6 | 6 | 6 | 0 | 8290 | ok |
| createwith-paris | noisy | 10 | 10 | 8 | 8 | 0 | 0 | 1920 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 7731 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 9 | 9 | 9 | 8 | 0 | 7056 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7328 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8920 | ok |
| aieventlist-paris | curated | 9 | 4 | 3 | 3 | 0 | 0 | 518 | ok |
| meetup:ai-growth-circle | noisy | 9 | 9 | 8 | 8 | 8 | 0 | 7310 | ok |
| luma-cal:mistral.ai | noisy | 8 | 4 | 3 | 3 | 1 | 0 | 7010 | ok |
| luma-cal:cal-cedsWn0tyHau5wm | noisy | 8 | 7 | 0 | 0 | 0 | 0 | 14290 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 7069 | ok |
| luma-cal:neo4j | noisy | 6 | 3 | 2 | 2 | 2 | 0 | 8177 | ok |
| luma-cal:ai-circle | noisy | 6 | 1 | 1 | 1 | 0 | 0 | 7012 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 5 | 5 | 4 | 4 | 4 | 0 | 8083 | ok |
| luma-cal:datacraft | curated | 5 | 5 | 5 | 5 | 4 | 0 | 514 | ok |
| toulouse-tech-hub | noisy | 5 | 5 | 0 | 0 | 0 | 0 | 210 | ok |
| meetup:ksug-in | noisy | 5 | 5 | 5 | 5 | 5 | 0 | 8643 | ok |
| luma-cal:sf-hackersquad | noisy | 5 | 0 | 0 | 0 | 0 | 0 | 1039 | ok |
| luma-cal:womenincode | noisy | 4 | 4 | 3 | 3 | 3 | 0 | 7054 | ok |
| numerique-gouv | curated | 4 | 2 | 0 | 0 | 0 | 0 | 464 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 4 | 4 | 4 | 2 | 2 | 0 | 8634 | ok |
| meetup:theproductcrew | noisy | 4 | 4 | 3 | 3 | 3 | 0 | 7037 | ok |
| meetup:lyondigitalhub | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 8140 | ok |
| meetup:le-wagon-lille-coding-station | curated | 3 | 3 | 2 | 2 | 2 | 0 | 8064 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 2059 | ok |
| meetup:yeeso-itwomen-network | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8842 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8605 | ok |
| meetup:paris-big-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 6216 | ok |
| meetup:lyon-data-science | curated | 2 | 1 | 1 | 1 | 1 | 0 | 8234 | ok |
| meetup:groupe-meetup-nice-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8047 | ok |
| meetup:les-meetups-de-l-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7948 | ok |
| luma-cal:cto-de-lyon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 6079 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7083 | ok |
| meetup:agile-testing-paris | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7941 | ok |
| meetup:ac-cdg | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 7100 | ok |
| meetup:lyondatascience | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 7186 | ok |
| luma-cal:innodata | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 161 | ok |
| luma-cal:generathon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 5001 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 7002 | ok |
| meetup:paris-ai-tech-talk | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3150 | ok |
| meetup:paris-ai | curated | 1 | 1 | 1 | 1 | 0 | 0 | 4136 | ok |
| meetup:artificial-intelligence-meetup-paris | curated | 1 | 1 | 1 | 1 | 0 | 0 | 5133 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8010 | ok |
| meetup:generative-ai-paris | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8043 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8038 | ok |
| meetup:generative-ai-rennes | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8113 | ok |
| meetup:strasbourg-deep-learning-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8057 | ok |
| meetup:ianancy | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7970 | ok |
| meetup:ai-first | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8004 | ok |
| luma-cal:dust | curated | 1 | 1 | 0 | 0 | 0 | 0 | 3081 | ok |
| luma-cal:hcompany.ai | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 4030 | ok |
| luma-cal:nouvellemachine | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7999 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8130 | ok |
| luma-cal:ai-automations-make-global-calendar | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7978 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| hi-paris-ics | curated | 1 | 0 | 0 | 0 | 0 | 0 | 2203 | ok |
| meetup:paris-power-bi-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1012 | ok |
| meetup:paris-transhumanisme | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1855 | ok |
| meetup:finistai-club | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2142 | ok |
| meetup:frenchproduit-toulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4581 | ok |
| meetup:data-science-responsable-et-de-confiance | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5313 | ok |
| meetup:grenoble-open-artificial-intelligence-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5631 | ok |
| meetup:postgresql-user-group-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6634 | ok |
| meetup:nantes-java-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7494 | ok |
| meetup:aws-sbg-at-polytechnic-institute-of-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7476 | ok |
| meetup:nocode-france | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5980 | ok |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6970 | ok |
| meetup:data-science-strasbourg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7013 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8542 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8459 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8247 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8527 | ok |
| meetup:agile-toulouse | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8479 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8429 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8576 | ok |
| meetup:mindstone-lyon-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8563 | ok |
| meetup:finistdevs | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8347 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8195 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8633 | ok |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8425 | ok |
| meetup:meetup-programmez | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8451 | ok |
| luma-cal:cal-xnDQkTnb7w62AMf | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 933 | ok |
| luma-cal:bioptimus | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1972 | ok |
| luma-cal:cal-TuVMkyvAzpvdxMP | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2103 | ok |
| luma-cal:complexintelligence | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4077 | ok |
| luma-cal:wimlds_paris | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 4987 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7002 | ok |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7018 | ok |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7373 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7997 | ok |
| luma-cal:softr-events | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8002 | ok |
| luma-cal:Paris-hardware-meetup | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8024 | ok |
| luma-cal:generaldata | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| luma-cal:cal-TkcoSrJzwXc0OoH | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| luma-cal:cal-nmlSbgrgUcSc38s | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 210 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1178 | empty |
| meetup:paris-dataladies | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2171 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7093 | empty |
| meetup:paris-dbt-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7914 | empty |
| meetup:paris-apache-airflow-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7977 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7911 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8039 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8014 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7969 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8071 | empty |
| meetup:health-data-hub | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8042 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7951 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8073 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7993 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7982 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7774 | empty |
| meetup:latoulboxducloudnatif | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:google-developer-group-aix-en-provence | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7944 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8053 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7857 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7829 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8036 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7963 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8034 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2978 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4984 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5022 | empty |
| luma-cal:aificionados | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5985 | empty |
| luma-cal:genainetwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7032 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 208 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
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
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 84991 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:generative-ai-nantes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 110 | empty |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8289 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8446 | empty |
| meetup:wptoulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8419 | empty |
| meetup:mug-toulouse-mobile-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8437 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 7034 | FAILED: HTTP 404 |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6989 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8498 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8395 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8621 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8477 | empty |
| meetup:parisapi | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6965 | empty |
| meetup:alpesjug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8189 | empty |
| meetup:lyonjs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8587 | empty |
| meetup:maxsessions | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8346 | empty |
| meetup:rladies-limoges | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8514 | empty |
| meetup:cara-grenoble | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8108 | empty |
| meetup:strasbourg-net-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8384 | empty |
| meetup:paris-philosophy-cafe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8551 | empty |
| luma-cal:cal-REHoVKcirC6ap3b | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2958 | empty |
| luma-cal:cal-2RFnNXsSmBv6jxb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3005 | empty |
| luma-cal:cal-qudVygmQRdEbrKC | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3999 | empty |
| luma-cal:blackboxai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5916 | empty |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6003 | empty |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6989 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7286 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6996 | empty |
| luma-cal:corgiparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6996 | empty |
| luma-cal:exapto | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7002 | empty |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6714 | empty |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7000 | empty |
| luma-cal:alpic | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7030 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6986 | empty |
| luma-cal:iq-project-ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| luma-cal:augmented-thiga | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7973 | empty |
| luma-cal:GdgEpita | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| luma-cal:alan.eu | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7978 | empty |
| luma-cal:cal-1hB7mHUJ8WZ0l8h | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7990 | empty |
| luma-cal:cal-8yPHi9oITkCB5CI | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |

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
| telecom-paris | ready | 32000 | 312 |  |
| epita | ready | 18305 | 37 |  |
| cnrs-agenda | FAILED |  |  | fetch failed |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 132 | 125 | 7 |
| Other France | 37 | 37 | 0 |
| Unknown | 27 | 27 | 0 |
| Online (FR) | 21 | 19 | 2 |
| Lyon | 12 | 12 | 0 |
| Rennes | 12 | 11 | 1 |
| Bordeaux | 11 | 10 | 1 |
| Montpellier | 10 | 9 | 1 |
| Toulouse | 6 | 6 | 0 |
| Marseille-Aix | 6 | 6 | 0 |
| Lille | 5 | 5 | 0 |
| Nice-Sophia | 5 | 5 | 0 |
| Grenoble | 4 | 4 | 0 |
| Strasbourg | 2 | 2 | 0 |
| Nantes | 2 | 2 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 4, Saint-Étienne 2, Bar-le-Duc 2, Nancy 1, Tremblay-en-France 1, Lorient 1, Montdidier 1, Le François 1, Royan 1, Rochefort 1, Vesoul 1, Vienne 1, Blois 1, Garges-lès-Gonesse 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1509 |
| keyword | 193 |
| window | 108 |
| excluded | 4 |
| cancelled | 3 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr, briefia-meetups, createwith-paris |
| 5 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr, briefia-meetups |
| 5 | AI Tech & Startup Night - Paris | meetup:nomad-founders-investorsamsterdam, brainberg-fr, briefia-meetups, createwith-paris |
| 4 | L'IA dans mon navigateur / Adapter vos APIs à un monde d'agents / Apéro | meetup:nantes-java-user-group, meetup:l-apero-de-l-ia, brainberg-fr |
| 4 | Paris AI Hackathon | luma-paris, luma-cal:bond-paris, luma-cal:cal-3G8iH6OhKXzkwOU, createwith-paris |
| 4 | AI Tinkerers Paris: Demo Night (Jan 18, 2027) | aitinkerers-paris, aieventlist-paris, aieventlist-europe, createwith-paris |
| 3 | AI Webinar (Diagrid and AWS) - Durable Execution for Agents | meetup:paris-ai-tech-talk, meetup:paris-ai, meetup:artificial-intelligence-meetup-paris |
| 3 | Serverless & IA : Go vs Python et Helpdesk automatisé | meetup:aws-lyon-amazon-web-services-user-group, brainberg-fr, briefia-meetups |
| 3 | IA & santé mentale | meetup:strasbourg-deep-learning-meetup, brainberg-fr, briefia-meetups |
| 3 | Le rendez-vous des AI Builders #14 - Hosted by « ever-T / Groupe Wold » | meetup:ai-first, brainberg-fr, createwith-paris |

## Failed or empty sources

- meetup:rencontres-tech-innovation: FAILED (HTTP 404)
- meetup:pydata-paris: empty (0 items) - Compute! Paris (ex PyData Paris)
- meetup:compute-paris: empty (0 items) - alias group of pydata-paris, same calendar
- meetup:paris-dataladies: empty (0 items)
- meetup:paris-big-data-meetup: empty (0 items)
- meetup:paris-dbt-meetup: empty (0 items)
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
- meetup:google-developer-group-aix-en-provence: empty (0 items) - GDG Aix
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
- luma-cal:aificionados: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:genainetwork: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- WARNING meetup:paris-dbt-meetup: returned zero items after 7 days of items
- WARNING meetup:google-developer-group-aix-en-provence: returned zero items after 7 days of items
- WARNING luma-cal:aificionados: returned zero items after 7 days of items
- WARNING meetup:mug-toulouse-mobile-user-group: returned zero items after 7 days of items
- WARNING meetup:strasbourg-net-group: returned zero items after 7 days of items
- WARNING luma-cal:cal-VZFH4S41YBw5OUR: returned zero items after 7 days of items
- WARNING luma-cal:cal-qFg6R8OBKsMjMhr: returned zero items after 7 days of items
- WARNING luma-cal:alpic: returned zero items after 7 days of items
- WARNING luma-cal:alan.eu: returned zero items after 7 days of items

## Discovery (Meetup groups and Luma calendars)

- luma generaldata: ok, polled from now on
- luma cal-TkcoSrJzwXc0OoH: ok, polled from now on
- luma cal-nmlSbgrgUcSc38s: ok, polled from now on
- luma clayclubs: ok, polled from now on

## Notes

- Ledger/ health/ cache files written; elapsed 196 s.
- Vanished accepted events to remove (apply handles it): les-opportunites-entrepreneuriales-de-demain-grace-a-l-ia-paris-2026-2026-12-17
