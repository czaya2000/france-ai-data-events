# Prepare run report

- Date: 2026-12-19 (window 120 days), mode: daily
- Feed sources: 191/192 reachable (99%), 18 disabled
- Totals: fetched 1959, in-window France 459, after keyword filter 312, after dedupe 237, known 229, new 8, sent to Claude 8, deferred by cap 0
- Ledger: 885 entries, 44 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 14 | 14 | 14 | 14 | 0 | 293 | ok |
| aieventlist-europe | curated | 168 | 4 | 4 | 4 | 0 | 0 | 1017 | ok |
| confstech | noisy | 138 | 0 | 0 | 0 | 0 | 0 | 1094 | ok |
| brainberg-fr | noisy | 133 | 96 | 33 | 33 | 24 | 0 | 2585 | ok |
| openagenda | noisy | 88 | 88 | 72 | 65 | 65 | 0 | 8400 | ok |
| briefia-meetups | curated | 50 | 50 | 46 | 43 | 20 | 0 | 302 | ok |
| luma-cal:n8n-events | noisy | 28 | 13 | 2 | 2 | 2 | 0 | 11991 | ok |
| luma-cal:genai-collective | curated | 27 | 15 | 15 | 15 | 15 | 0 | 13993 | ok |
| devevents | noisy | 26 | 0 | 0 | 0 | 0 | 0 | 184 | ok |
| luma-cal:clickhouse-events | noisy | 18 | 7 | 7 | 7 | 7 | 0 | 8016 | ok |
| luma-paris | noisy | 16 | 16 | 5 | 5 | 5 | 0 | 420 | ok |
| afia | curated | 14 | 1 | 1 | 1 | 1 | 0 | 2125 | ok |
| meetup:health-data-hub | curated | 10 | 6 | 6 | 6 | 6 | 0 | 8337 | ok |
| createwith-paris | noisy | 10 | 6 | 5 | 5 | 0 | 0 | 669 | ok |
| meetup:computer-vision-israel-meetup | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 6333 | ok |
| meetup:ai-performance-engineering-paris | noisy | 10 | 3 | 3 | 3 | 3 | 0 | 6633 | ok |
| meetup:duc-bitcoin-meetup-paris | noisy | 10 | 6 | 0 | 0 | 0 | 0 | 6671 | ok |
| meetup:game-dev-idf | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 7566 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 10 | 10 | 0 | 0 | 7751 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8586 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 3 | 0 | 0 | 0 | 0 | 8800 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 8 | 8 | 8 | 8 | 0 | 8847 | ok |
| aieventlist-paris | curated | 8 | 3 | 3 | 3 | 0 | 0 | 525 | ok |
| luma-cal:Nomad_Global_Hub | noisy | 8 | 1 | 1 | 1 | 0 | 0 | 2996 | ok |
| luma-cal:clayclubs | noisy | 8 | 0 | 0 | 0 | 0 | 0 | 6007 | ok |
| luma-cal:womenincode | noisy | 7 | 7 | 7 | 7 | 7 | 0 | 7125 | ok |
| meetup:ai-growth-circle | noisy | 7 | 7 | 6 | 6 | 6 | 0 | 7186 | ok |
| meetup:le-wagon-lille-coding-station | curated | 6 | 6 | 3 | 3 | 3 | 0 | 8276 | ok |
| aitinkerers-paris | curated | 6 | 1 | 1 | 1 | 1 | 0 | 1231 | ok |
| meetup:hacksxb | noisy | 6 | 3 | 0 | 0 | 0 | 0 | 8626 | ok |
| luma-cal:womenincodefr | noisy | 6 | 1 | 1 | 1 | 0 | 0 | 793 | ok |
| toulouse-tech-hub | noisy | 5 | 5 | 1 | 1 | 0 | 0 | 388 | ok |
| meetup:yeeso-itwomen-network | noisy | 5 | 5 | 0 | 0 | 0 | 0 | 7106 | ok |
| luma-cal:datacraft | curated | 4 | 4 | 4 | 4 | 4 | 0 | 668 | ok |
| meetup:software-crafters-strasbourg | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 155 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 4 | 4 | 4 | 2 | 2 | 0 | 8691 | ok |
| luma-cal:mistral.ai | noisy | 4 | 1 | 1 | 1 | 1 | 0 | 7997 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 3 | 3 | 1 | 1 | 1 | 0 | 8092 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 2152 | ok |
| numerique-gouv | curated | 3 | 2 | 0 | 0 | 0 | 0 | 495 | ok |
| meetup:cafes-debats-nantais | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 1991 | ok |
| meetup:theproductcrew | noisy | 3 | 3 | 2 | 2 | 2 | 0 | 7098 | ok |
| meetup:ai-first | curated | 2 | 2 | 2 | 2 | 2 | 0 | 8220 | ok |
| hi-paris-ics | curated | 2 | 2 | 2 | 2 | 2 | 0 | 1972 | ok |
| meetup:paris-data-science-odsc | noisy | 2 | 2 | 2 | 2 | 2 | 0 | 3709 | ok |
| luma-cal:hexa | noisy | 2 | 2 | 1 | 1 | 0 | 0 | 307 | ok |
| luma-cal:generathon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 8031 | ok |
| meetup:paris-big-data | curated | 1 | 1 | 1 | 1 | 1 | 0 | 6190 | ok |
| meetup:lyon-data-science | curated | 1 | 0 | 0 | 0 | 0 | 0 | 8084 | ok |
| meetup:ianancy | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7996 | ok |
| meetup:les-meetups-de-l-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| luma-cal:dust | curated | 1 | 1 | 1 | 1 | 0 | 0 | 3300 | ok |
| luma-cal:nouvellemachine | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7986 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7982 | ok |
| luma-cal:neo4j | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8027 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7995 | ok |
| meetup:paris-transhumanisme | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6806 | ok |
| meetup:postgresql-user-group-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8527 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8550 | ok |
| meetup:mug-toulouse-mobile-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7007 | ok |
| meetup:ac-cdg | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8564 | ok |
| meetup:lyondatascience | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8587 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8199 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8500 | ok |
| luma-cal:googleforstartupsfrance | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1221 | ok |
| luma-cal:cal-jtrIoPnuMQa2RBA | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 2003 | ok |
| luma-cal:aitinkerers | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 2116 | ok |
| luma-cal:cal-k6udONLxrwDvKPr | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 3003 | ok |
| luma-cal:cal-TkcoSrJzwXc0OoH | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 5029 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8002 | ok |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8427 | ok |
| luma-cal:ai-circle | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 8015 | ok |
| meetup:software-crafters-rennes | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 0 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 436 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1189 | empty |
| meetup:paris-dataladies | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2119 | empty |
| meetup:paris-ai-tech-talk | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3116 | empty |
| meetup:paris-ai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 4116 | empty |
| meetup:artificial-intelligence-meetup-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5115 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7204 | empty |
| meetup:paris-dbt-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7726 | empty |
| meetup:paris-apache-airflow-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7945 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8062 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:paris-dataops | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8028 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7947 | empty |
| meetup:generative-ai-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7907 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7988 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7958 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8046 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8009 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7971 | empty |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8023 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8001 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7927 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7642 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7916 | empty |
| meetup:latoulboxducloudnatif | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8055 | empty |
| meetup:google-developer-group-aix-en-provence | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8016 | empty |
| meetup:groupe-meetup-nice-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8017 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |
| meetup:generative-ai-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7950 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7975 | empty |
| meetup:strasbourg-deep-learning-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8043 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7935 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7760 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7976 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8035 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| luma-cal:bond-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1122 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3010 | empty |
| luma-cal:hcompany.ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4126 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4968 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4992 | empty |
| luma-cal:aificionados | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5919 | empty |
| luma-cal:cto-de-lyon | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6096 | empty |
| luma-cal:genainetwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6784 | empty |
| luma-cal:ai-automations-make-global-calendar | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8018 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 243 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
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
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 80845 | empty |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:les-ambassadeurs-du-changement | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 980 | empty |
| meetup:grenoble-conversational-english | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2867 | empty |
| meetup:generative-ai-nantes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7536 | empty |
| meetup:paris-power-bi-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7432 | empty |
| meetup:finistai-club | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6146 | empty |
| meetup:frenchproduit-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6784 | empty |
| meetup:data-science-responsable-et-de-confiance | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8247 | empty |
| meetup:grenoble-open-artificial-intelligence-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8354 | empty |
| meetup:nantes-java-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8500 | empty |
| meetup:aws-sbg-at-polytechnic-institute-of-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8459 | empty |
| meetup:nocode-france | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8476 | empty |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8524 | empty |
| meetup:data-science-strasbourg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8476 | empty |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8539 | empty |
| meetup:alpescraft-grenoble-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8478 | empty |
| meetup:agile-testing-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7728 | empty |
| meetup:afup-lorraine-php | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8288 | empty |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6995 | empty |
| meetup:agile-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8468 | empty |
| meetup:code-is-art | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8304 | empty |
| meetup:data-cloud-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8508 | empty |
| meetup:mindstone-lyon-ai-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8480 | empty |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8523 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8522 | empty |
| meetup:wptoulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8465 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 8481 | FAILED: HTTP 404 |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8495 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8410 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6867 | empty |
| meetup:finistdevs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8437 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8432 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8500 | empty |
| meetup:parisapi | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8504 | empty |
| meetup:alpesjug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8532 | empty |
| meetup:lyonjs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8496 | empty |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8497 | empty |
| luma-cal:cal-ffRVBGHY7mTYyo2 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 2997 | empty |
| luma-cal:frenchproduit-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3655 | empty |
| luma-cal:softpyramid | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3996 | empty |
| luma-cal:generaldata | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4721 | empty |
| luma-cal:cal-nmlSbgrgUcSc38s | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5384 | empty |
| luma-cal:innodata | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6710 | empty |
| luma-cal:cal-xnDQkTnb7w62AMf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6988 | empty |
| luma-cal:sf-hackersquad | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6997 | empty |
| luma-cal:bioptimus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6996 | empty |
| luma-cal:cal-TuVMkyvAzpvdxMP | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6961 | empty |
| luma-cal:cal-REHoVKcirC6ap3b | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6988 | empty |
| luma-cal:cal-2RFnNXsSmBv6jxb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6997 | empty |
| luma-cal:cal-qudVygmQRdEbrKC | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6992 | empty |
| luma-cal:complexintelligence | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7004 | empty |
| luma-cal:wimlds_paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7445 | empty |
| luma-cal:blackboxai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| luma-cal:corgiparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| luma-cal:exapto | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8005 | empty |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| luma-cal:alpic | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |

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
| Paris | 124 | 121 | 3 |
| Other France | 32 | 32 | 0 |
| Unknown | 24 | 23 | 1 |
| Rennes | 11 | 10 | 1 |
| Online (FR) | 10 | 10 | 0 |
| Montpellier | 8 | 8 | 0 |
| Nice-Sophia | 6 | 6 | 0 |
| Bordeaux | 5 | 5 | 0 |
| Lille | 4 | 2 | 2 |
| Toulouse | 3 | 2 | 1 |
| Nantes | 3 | 3 | 0 |
| Marseille-Aix | 3 | 3 | 0 |
| Grenoble | 2 | 2 | 0 |
| Lyon | 2 | 2 | 0 |

Places inside "Other France" (after dedupe): Rouen 7, Other France 2, Labouheyre 2, Bar-le-Duc 2, Allonnes 1, AMNÉVILLE 1, FLOIRAC 1, Dijon 1, PUGET SUR ARGENS 1, Orléans 1, Caen 1, Le Havre 1, Annecy 1, Garges-lès-Gonesse 1, Saint-Dizier 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1375 |
| keyword | 146 |
| window | 122 |
| cancelled | 3 |
| excluded | 1 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 5 | AI Tinkerers Paris: Demo Night (Jan 18, 2027) | aitinkerers-paris, aieventlist-paris, aieventlist-europe, briefia-meetups, createwith-paris |
| 4 | AI Tech & Startup Night - Amsterdam | meetup:nomad-founders-investorsamsterdam, luma-cal:Nomad_Global_Hub, brainberg-fr |
| 4 | Paris AI Agent Summit 2027 | agentconfs, aieventlist-paris, aieventlist-europe, createwith-paris |
| 4 | Meetup Agents IA #2 — Ce qui marche (et ce qui coince) en production | luma-cal:datacraft, briefia-meetups, createwith-paris |
| 3 | Jan 13 - Physical AI Meetup: General Purpose Robots | meetup:computer-vision-israel-meetup, meetup:paris-ai-machine-learning-and-computer-vision-meetup, briefia-meetups |
| 3 | Jan 14 - MCP, Agents and Skills Meetup | meetup:computer-vision-israel-meetup, meetup:paris-ai-machine-learning-and-computer-vision-meetup, briefia-meetups |
| 3 | Jan 27 - Physical AI, ML and Computer Vision Meetup: Purpose-Built Robots | meetup:computer-vision-israel-meetup, meetup:paris-ai-machine-learning-and-computer-vision-meetup, briefia-meetups |
| 3 | Feb 9 - MCP, Agents and Skills Meetup | meetup:computer-vision-israel-meetup, meetup:paris-ai-machine-learning-and-computer-vision-meetup, briefia-meetups |
| 3 | Feb 10 - Physical AI Meetup: Robot Brains and Models | meetup:computer-vision-israel-meetup, meetup:paris-ai-machine-learning-and-computer-vision-meetup, briefia-meetups |
| 3 | Feb 25 - MCP, Agents and Skills Meetup | meetup:computer-vision-israel-meetup, meetup:paris-ai-machine-learning-and-computer-vision-meetup, briefia-meetups |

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
- meetup:paris-dataops: empty (0 items) - now AI Agent Builders Paris (Dataiku)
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
- meetup:aws-lyon-amazon-web-services-user-group: empty (0 items)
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
- luma-cal:bond-paris: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:doctolib-ai-community: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:hcompany.ai: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:amilabs: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:notionparis: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:aificionados: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:cto-de-lyon: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:genainetwork: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:ai-automations-make-global-calendar: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.

## Discovery (Meetup groups and Luma calendars)

- meetup software-crafters-rennes: ok, polled from now on

## Notes

- Ledger/ health/ cache files written; elapsed 172 s.
