# Prepare run report

- Date: 2026-12-07 (window 120 days), mode: daily
- Feed sources: 191/192 reachable (99%), 18 disabled
- Totals: fetched 2210, in-window France 617, after keyword filter 422, after dedupe 308, known 302, new 6, sent to Claude 6, deferred by cap 0
- Ledger: 1175 entries, 6 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1016 | 18 | 18 | 18 | 17 | 0 | 270 | ok |
| brainberg-fr | noisy | 189 | 153 | 73 | 72 | 30 | 0 | 2778 | ok |
| aieventlist-europe | curated | 154 | 4 | 3 | 3 | 0 | 0 | 1109 | ok |
| confstech | noisy | 138 | 0 | 0 | 0 | 0 | 0 | 1090 | ok |
| luma-cal:claudecommunity | noisy | 101 | 2 | 2 | 2 | 1 | 0 | 21024 | ok |
| openagenda | noisy | 99 | 99 | 76 | 74 | 74 | 0 | 8679 | ok |
| briefia-meetups | curated | 45 | 45 | 42 | 40 | 26 | 0 | 572 | ok |
| luma-cal:genai-collective | curated | 43 | 13 | 13 | 13 | 13 | 0 | 12072 | ok |
| luma-cal:n8n-events | noisy | 40 | 9 | 3 | 3 | 3 | 0 | 12003 | ok |
| luma-paris | noisy | 37 | 37 | 13 | 13 | 13 | 0 | 317 | ok |
| devevents | noisy | 26 | 1 | 1 | 1 | 1 | 0 | 320 | ok |
| aitinkerers-paris | curated | 20 | 3 | 3 | 3 | 2 | 0 | 1684 | ok |
| luma-cal:bond-paris | noisy | 19 | 19 | 12 | 12 | 5 | 0 | 1060 | ok |
| afia | curated | 15 | 0 | 0 | 0 | 0 | 0 | 2246 | ok |
| createwith-paris | noisy | 10 | 10 | 8 | 8 | 0 | 0 | 810 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 7919 | ok |
| meetup:ai-growth-circle | noisy | 10 | 10 | 9 | 9 | 9 | 0 | 7864 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 9 | 9 | 9 | 8 | 0 | 8599 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 8841 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8736 | ok |
| luma-cal:clickhouse-events | noisy | 9 | 3 | 3 | 3 | 3 | 0 | 8031 | ok |
| toulouse-tech-hub | noisy | 9 | 9 | 3 | 3 | 0 | 0 | 393 | ok |
| luma-cal:mistral.ai | noisy | 9 | 4 | 3 | 3 | 1 | 0 | 7006 | ok |
| aieventlist-paris | curated | 8 | 3 | 2 | 2 | 0 | 0 | 606 | ok |
| luma-cal:cal-cedsWn0tyHau5wm | noisy | 8 | 7 | 0 | 0 | 0 | 0 | 16047 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 8558 | ok |
| luma-cal:cal-ouvsbv3Gj9kvRGD | noisy | 7 | 0 | 0 | 0 | 0 | 0 | 7999 | ok |
| luma-cal:ai-circle | noisy | 6 | 1 | 1 | 1 | 0 | 0 | 7005 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 5 | 5 | 4 | 4 | 4 | 0 | 8306 | ok |
| luma-cal:datacraft | curated | 5 | 5 | 5 | 5 | 4 | 0 | 735 | ok |
| numerique-gouv | curated | 5 | 3 | 0 | 0 | 0 | 0 | 623 | ok |
| meetup:theproductcrew | noisy | 5 | 5 | 4 | 4 | 4 | 0 | 7139 | ok |
| luma-cal:womenincode | noisy | 4 | 4 | 3 | 3 | 3 | 0 | 8042 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 4 | 4 | 4 | 3 | 3 | 0 | 8588 | ok |
| meetup:yeeso-itwomen-network | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 7149 | ok |
| meetup:lyondigitalhub | noisy | 4 | 4 | 4 | 4 | 4 | 0 | 6833 | ok |
| meetup:paris-big-data | curated | 3 | 3 | 3 | 3 | 3 | 0 | 6296 | ok |
| meetup:le-wagon-lille-coding-station | curated | 3 | 3 | 2 | 2 | 2 | 0 | 8146 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 2058 | ok |
| luma-cal:neo4j | noisy | 3 | 2 | 2 | 2 | 2 | 0 | 7982 | ok |
| meetup:agile-toulouse | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8601 | ok |
| meetup:ac-cdg | noisy | 3 | 3 | 3 | 3 | 0 | 0 | 8639 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 8505 | ok |
| meetup:ksug-in | noisy | 3 | 3 | 3 | 3 | 3 | 0 | 8606 | ok |
| meetup:lyon-data-science | curated | 2 | 1 | 1 | 1 | 1 | 0 | 8173 | ok |
| meetup:groupe-meetup-nice-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 7792 | ok |
| meetup:les-meetups-de-l-ia | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8037 | ok |
| luma-cal:cto-de-lyon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 6079 | ok |
| luma-cal:nouvellemachine | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 7980 | ok |
| hi-paris-ics | curated | 2 | 1 | 1 | 1 | 1 | 0 | 1924 | ok |
| meetup:paris-transhumanisme | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 1031 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 8467 | ok |
| meetup:agile-testing-paris | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 6519 | ok |
| meetup:lyondatascience | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 8623 | ok |
| luma-cal:generathon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 3996 | ok |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 7049 | ok |
| luma-cal:softr-events | noisy | 2 | 1 | 1 | 1 | 1 | 0 | 7998 | ok |
| meetup:paris-ai-tech-talk | curated | 1 | 1 | 1 | 1 | 1 | 0 | 3214 | ok |
| meetup:paris-ai | curated | 1 | 1 | 1 | 1 | 0 | 0 | 4176 | ok |
| meetup:artificial-intelligence-meetup-paris | curated | 1 | 1 | 1 | 1 | 0 | 0 | 5219 | ok |
| meetup:paris-dbt-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7890 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7992 | ok |
| meetup:generative-ai-paris | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8011 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7996 | ok |
| meetup:google-developer-group-aix-en-provence | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8036 | ok |
| meetup:generative-ai-rennes | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7870 | ok |
| meetup:strasbourg-deep-learning-meetup | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7987 | ok |
| meetup:ai-first | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8092 | ok |
| luma-cal:hcompany.ai | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 4030 | ok |
| luma-cal:aificionados | curated | 1 | 1 | 1 | 1 | 1 | 0 | 5970 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8168 | ok |
| luma-cal:ai-automations-make-global-calendar | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7920 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7989 | ok |
| meetup:paris-power-bi-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 179 | ok |
| meetup:finistai-club | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 1862 | ok |
| meetup:frenchproduit-toulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 2830 | ok |
| meetup:data-science-responsable-et-de-confiance | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 3563 | ok |
| meetup:grenoble-open-artificial-intelligence-meetup-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4278 | ok |
| meetup:postgresql-user-group-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5035 | ok |
| meetup:nantes-java-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5210 | ok |
| meetup:aws-sbg-at-polytechnic-institute-of-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5958 | ok |
| meetup:nocode-france | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 5981 | ok |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7461 | ok |
| meetup:data-science-strasbourg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8425 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8568 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6962 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6743 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8647 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8419 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8462 | ok |
| meetup:mindstone-lyon-ai-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8542 | ok |
| meetup:mug-toulouse-mobile-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6980 | ok |
| meetup:finistdevs | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8339 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8214 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8486 | ok |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8522 | ok |
| meetup:cara-grenoble | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8382 | ok |
| meetup:strasbourg-net-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6985 | ok |
| meetup:meetup-programmez | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7033 | ok |
| meetup:le-meetup-du-laptop-ux-creation | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8495 | ok |
| luma-cal:bioptimus | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 56 | ok |
| luma-cal:cal-TuVMkyvAzpvdxMP | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 980 | ok |
| luma-cal:cal-qudVygmQRdEbrKC | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2003 | ok |
| luma-cal:complexintelligence | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2948 | ok |
| luma-cal:wimlds_paris | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3022 | ok |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 4450 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 5540 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 6996 | ok |
| luma-cal:alpic | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7008 | ok |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 7018 | ok |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7002 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7007 | ok |
| luma-cal:alan.eu | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8001 | ok |
| luma-cal:Paris-hardware-meetup | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8008 | ok |
| luma-cal:cal-QEWfkaGcHSASBfq | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8007 | ok |
| luma-cal:cal-xnDQkTnb7w62AMf | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 0 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 299 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1212 | empty |
| meetup:paris-dataladies | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2222 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7198 | empty |
| meetup:paris-apache-airflow-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8026 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7931 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8008 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7854 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8040 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7921 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8042 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7989 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7970 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8037 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7952 | empty |
| meetup:health-data-hub | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8037 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8002 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8216 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8007 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8039 | empty |
| meetup:latoulboxducloudnatif | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7935 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8120 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7785 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8043 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8130 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7956 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7809 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7873 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:ianancy | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7952 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7966 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3016 | empty |
| luma-cal:dust | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3998 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4996 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4966 | empty |
| luma-cal:genainetwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7028 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 145 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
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
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 84715 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8477 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8486 | empty |
| meetup:wptoulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6834 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 8508 | FAILED: HTTP 404 |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8425 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8378 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7084 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8334 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8479 | empty |
| meetup:parisapi | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8264 | empty |
| meetup:alpesjug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7007 | empty |
| meetup:lyonjs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8524 | empty |
| meetup:maxsessions | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8417 | empty |
| meetup:rladies-limoges | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8497 | empty |
| meetup:paris-philosophy-cafe | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8517 | empty |
| luma-cal:cal-REHoVKcirC6ap3b | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1037 | empty |
| luma-cal:cal-2RFnNXsSmBv6jxb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1996 | empty |
| luma-cal:blackboxai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4019 | empty |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3993 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4976 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5992 | empty |
| luma-cal:corgiparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6504 | empty |
| luma-cal:exapto | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6986 | empty |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7001 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6997 | empty |
| luma-cal:iq-project-ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6948 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6998 | empty |
| luma-cal:augmented-thiga | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7024 | empty |
| luma-cal:GdgEpita | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| luma-cal:cal-1hB7mHUJ8WZ0l8h | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8004 | empty |
| luma-cal:cal-8yPHi9oITkCB5CI | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8034 | empty |
| luma-cal:cal-0ICm7FJKGW0OHUA | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |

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
| hub-franceia | ready | 14119 | 53 |  |
| allai-fr | ready | 11363 | 29 |  |
| bigdataparis | skipped |  |  | robots.txt disallows this path |
| vivatech | FAILED |  |  | HTTP 403 |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 135 | 131 | 4 |
| Other France | 41 | 41 | 0 |
| Unknown | 28 | 28 | 0 |
| Online (FR) | 18 | 17 | 1 |
| Lyon | 12 | 12 | 0 |
| Bordeaux | 12 | 12 | 0 |
| Rennes | 12 | 12 | 0 |
| Toulouse | 12 | 12 | 0 |
| Montpellier | 9 | 9 | 0 |
| Marseille-Aix | 8 | 8 | 0 |
| Lille | 6 | 5 | 1 |
| Nice-Sophia | 5 | 5 | 0 |
| Grenoble | 5 | 5 | 0 |
| Strasbourg | 3 | 3 | 0 |
| Nantes | 2 | 2 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 3, Tremblay-en-France 2, Saint-Étienne 2, Bar-le-Duc 2, Quimper 1, Nancy 1, Lézignan-Corbières 1, Lorient 1, Montdidier 1, Le François 1, Royan 1, Rochefort 1, Vesoul 1, Vienne 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1482 |
| keyword | 193 |
| window | 108 |
| cancelled | 3 |
| excluded | 2 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | AI Tech & Startup Night - Paris | meetup:nomad-founders-investorsamsterdam, brainberg-fr, briefia-meetups, createwith-paris |
| 5 | Is your product agent-ready? Second Opinion x Agent Connect | luma-paris, luma-cal:bond-paris, luma-cal:alpic, luma-cal:alan.eu, brainberg-fr |
| 5 | AI Tinkerers Paris: Data Analytics | agentconfs, aitinkerers-paris, luma-cal:bond-paris, luma-cal:cal-qFg6R8OBKsMjMhr, createwith-paris |
| 4 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr, createwith-paris |
| 4 | L'IA dans mon navigateur / Adapter vos APIs à un monde d'agents / Apéro | meetup:nantes-java-user-group, meetup:l-apero-de-l-ia, brainberg-fr |
| 3 | AI Webinar (Diagrid and AWS) - Durable Execution for Agents | meetup:paris-ai-tech-talk, meetup:paris-ai, meetup:artificial-intelligence-meetup-paris |
| 3 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr |
| 3 | Serverless & IA : Go vs Python et Helpdesk automatisé | meetup:aws-lyon-amazon-web-services-user-group, brainberg-fr, briefia-meetups |
| 3 | Le rendez-vous des AI Builders #14 - Hosted by « ever-T / Groupe Wold » | meetup:ai-first, brainberg-fr, createwith-paris |
| 3 | Labelia - Meetup #4 : Amortizing Label Shift in Tabular Foundation Models | meetup:data-science-responsable-et-de-confiance, luma-cal:datacraft, brainberg-fr |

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

- luma cal-xnDQkTnb7w62AMf: ok, polled from now on

## Notes

- Ledger/ health/ cache files written; elapsed 190 s.
- Vanished accepted events to remove (apply handles it): les-opportunites-entrepreneuriales-de-demain-grace-a-l-ia-paris-2026-2026-12-17
