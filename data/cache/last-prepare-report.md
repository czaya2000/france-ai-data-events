# Prepare run report

- Date: 2026-12-14 (window 120 days), mode: daily
- Feed sources: 193/195 reachable (99%), 18 disabled
- Totals: fetched 1999, in-window France 479, after keyword filter 312, after dedupe 236, known 220, new 16, sent to Claude 16, deferred by cap 0
- Ledger: 1014 entries, 0 pruned

## Per source (feed)

Columns: fetched = items parsed and normalised; in-window FR = passed country, window, cancelled and duration checks; kept = also passed the keyword filter; dedupe = clusters the source took part in; primary = clusters whose best record came from this source.

| source | trust | fetched | in-window FR | kept | dedupe | primary | errors | ms | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| agentconfs | curated | 1014 | 15 | 15 | 15 | 15 | 0 | 345 | ok |
| aieventlist-europe | curated | 168 | 4 | 4 | 4 | 0 | 0 | 1113 | ok |
| brainberg-fr | noisy | 155 | 119 | 40 | 40 | 22 | 0 | 2973 | ok |
| confstech | noisy | 138 | 0 | 0 | 0 | 0 | 0 | 1099 | ok |
| openagenda | noisy | 77 | 77 | 63 | 60 | 60 | 0 | 8406 | ok |
| briefia-meetups | curated | 50 | 50 | 44 | 40 | 25 | 0 | 497 | ok |
| luma-cal:genai-collective | curated | 35 | 11 | 11 | 11 | 11 | 0 | 13996 | ok |
| luma-cal:n8n-events | noisy | 30 | 13 | 2 | 2 | 2 | 0 | 12012 | ok |
| devevents | noisy | 28 | 0 | 0 | 0 | 0 | 0 | 845 | ok |
| luma-cal:Nomad_Global_Hub | noisy | 21 | 1 | 1 | 1 | 0 | 0 | 1098 | ok |
| luma-cal:clickhouse-events | noisy | 17 | 10 | 10 | 10 | 10 | 0 | 8020 | ok |
| luma-paris | noisy | 16 | 16 | 2 | 2 | 2 | 0 | 315 | ok |
| afia | curated | 14 | 0 | 0 | 0 | 0 | 0 | 2586 | ok |
| luma-cal:clayclubs | noisy | 11 | 1 | 1 | 1 | 0 | 0 | 4333 | ok |
| meetup:health-data-hub | curated | 10 | 5 | 5 | 5 | 5 | 0 | 8337 | ok |
| createwith-paris | noisy | 10 | 9 | 7 | 7 | 1 | 0 | 2945 | ok |
| meetup:ai-performance-engineering-paris | noisy | 10 | 3 | 3 | 3 | 3 | 0 | 1170 | ok |
| meetup:duc-bitcoin-meetup-paris | noisy | 10 | 7 | 1 | 1 | 1 | 0 | 2000 | ok |
| meetup:game-dev-idf | noisy | 10 | 4 | 4 | 4 | 4 | 0 | 2770 | ok |
| meetup:paris-ai-machine-learning-and-computer-vision-meetup | noisy | 10 | 10 | 10 | 10 | 10 | 0 | 9024 | ok |
| meetup:l-apero-de-l-ia | noisy | 10 | 7 | 7 | 7 | 7 | 0 | 8607 | ok |
| meetup:aperos-agiles-montpellier | noisy | 10 | 4 | 0 | 0 | 0 | 0 | 7199 | ok |
| meetup:digital-nomads-remote-workers-montpellier | noisy | 10 | 9 | 9 | 9 | 9 | 0 | 8637 | ok |
| meetup:computer-vision-israel-meetup | noisy | 10 | 10 | 10 | 10 | 0 | 0 | 0 | ok |
| meetup:ai-growth-circle | noisy | 9 | 9 | 8 | 8 | 8 | 0 | 8744 | ok |
| aieventlist-paris | curated | 8 | 3 | 3 | 3 | 0 | 0 | 586 | ok |
| meetup:hacksxb | noisy | 7 | 4 | 0 | 0 | 0 | 0 | 7100 | ok |
| aitinkerers-paris | curated | 6 | 1 | 1 | 1 | 1 | 0 | 1051 | ok |
| luma-cal:datacraft | curated | 4 | 4 | 4 | 4 | 3 | 0 | 766 | ok |
| luma-cal:womenincode | noisy | 4 | 4 | 3 | 3 | 3 | 0 | 7101 | ok |
| toulouse-tech-hub | noisy | 4 | 4 | 0 | 0 | 0 | 0 | 596 | ok |
| meetup:nomad-founders-investorsamsterdam | noisy | 4 | 4 | 4 | 2 | 2 | 0 | 7083 | ok |
| luma-cal:mistral.ai | noisy | 4 | 1 | 1 | 1 | 1 | 0 | 8018 | ok |
| luma-cal:airstreet | noisy | 3 | 0 | 0 | 0 | 0 | 0 | 2052 | ok |
| numerique-gouv | curated | 3 | 2 | 0 | 0 | 0 | 0 | 619 | ok |
| meetup:cafes-debats-nantais | noisy | 3 | 3 | 1 | 1 | 1 | 0 | 304 | ok |
| meetup:theproductcrew | noisy | 3 | 3 | 2 | 2 | 2 | 0 | 8667 | ok |
| meetup:software-craftsmanship-lille | noisy | 3 | 3 | 0 | 0 | 0 | 0 | 8493 | ok |
| meetup:paris-data-science-odsc | noisy | 3 | 3 | 3 | 3 | 3 | 0 | 0 | ok |
| meetup:paris-big-data | curated | 2 | 2 | 2 | 2 | 2 | 0 | 6306 | ok |
| meetup:lyon-data-science | curated | 2 | 1 | 1 | 1 | 1 | 0 | 8060 | ok |
| meetup:le-wagon-bordeaux-coding-station-bootcamp | curated | 2 | 2 | 1 | 1 | 1 | 0 | 8038 | ok |
| luma-cal:bond-paris | noisy | 2 | 2 | 2 | 2 | 1 | 0 | 1122 | ok |
| luma-cal:neo4j | noisy | 2 | 1 | 0 | 0 | 0 | 0 | 8014 | ok |
| meetup:ac-cdg | noisy | 2 | 2 | 2 | 2 | 0 | 0 | 8535 | ok |
| meetup:lyondatascience | noisy | 2 | 1 | 1 | 1 | 0 | 0 | 8592 | ok |
| luma-cal:sf-hackersquad | noisy | 2 | 0 | 0 | 0 | 0 | 0 | 5009 | ok |
| luma-cal:generathon | noisy | 2 | 2 | 0 | 0 | 0 | 0 | 7007 | ok |
| luma-cal:ai-circle | noisy | 2 | 0 | 0 | 0 | 0 | 0 | 7998 | ok |
| meetup:paris-dataops | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7990 | ok |
| meetup:aws-lyon-amazon-web-services-user-group | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8042 | ok |
| meetup:le-wagon-lille-coding-station | curated | 1 | 1 | 0 | 0 | 0 | 0 | 8057 | ok |
| meetup:ianancy | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7894 | ok |
| meetup:les-meetups-de-l-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 7901 | ok |
| luma-cal:cto-de-lyon | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 6089 | ok |
| luma-cal:nouvellemachine | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 7880 | ok |
| luma-cal:machina | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7974 | ok |
| luma-cal:hub-france-ia | curated | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:paris-transhumanisme | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6112 | ok |
| meetup:frenchproduit-toulouse | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7176 | ok |
| meetup:data-science-responsable-et-de-confiance | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 7369 | ok |
| meetup:postgresql-user-group-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6994 | ok |
| meetup:aws-sbg-at-polytechnic-institute-of-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8522 | ok |
| meetup:data-science-strasbourg | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8424 | ok |
| meetup:aumos-paris-ai-builders-open-source | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8536 | ok |
| meetup:lille-aws-amazon-web-services-user-group | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 6983 | ok |
| meetup:alpescraft-grenoble-meetup | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8503 | ok |
| meetup:agile-testing-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8002 | ok |
| meetup:afup-lorraine-php | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8272 | ok |
| meetup:ai-agent-builders-paris-by-dataiku | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8507 | ok |
| meetup:agile-toulouse | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8625 | ok |
| meetup:code-is-art | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8409 | ok |
| meetup:data-cloud-paris | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8515 | ok |
| meetup:finistdevs | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8603 | ok |
| meetup:solutiontech | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8413 | ok |
| meetup:android-paris | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7017 | ok |
| meetup:yeeso-itwomen-network | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8448 | ok |
| meetup:cara-grenoble | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 6899 | ok |
| luma-cal:cal-k6udONLxrwDvKPr | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 105 | ok |
| luma-cal:frenchproduit-toulouse | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 1876 | ok |
| luma-cal:cal-rbLFY5RPeY737h0 | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 7005 | ok |
| luma-cal:cal-SAUG6EzjYA1R4M7 | noisy | 1 | 1 | 1 | 1 | 0 | 0 | 8003 | ok |
| luma-cal:cal-zEeI5VCF8jeLwjB | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 8000 | ok |
| luma-cal:iq-project-ai | noisy | 1 | 1 | 1 | 1 | 1 | 0 | 8007 | ok |
| meetup:grenoble-conversational-english | noisy | 1 | 1 | 0 | 0 | 0 | 0 | 0 | ok |
| luma-cal:aitinkerers | noisy | 1 | 0 | 0 | 0 | 0 | 0 | 0 | ok |
| meetup:pydata-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 279 | empty |
| meetup:compute-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 1185 | empty |
| meetup:paris-dataladies | curated | 0 | 0 | 0 | 0 | 0 | 0 | 2135 | empty |
| meetup:paris-ai-tech-talk | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3160 | empty |
| meetup:paris-ai | curated | 0 | 0 | 0 | 0 | 0 | 0 | 4198 | empty |
| meetup:artificial-intelligence-meetup-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5182 | empty |
| meetup:paris-big-data-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7162 | empty |
| meetup:paris-dbt-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7877 | empty |
| meetup:paris-apache-airflow-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7962 | empty |
| meetup:paris-machine-learning-study-group-in-english-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8138 | empty |
| meetup:paris-women-in-machine-learning-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:mlops-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7957 | empty |
| meetup:paris-nlp | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7845 | empty |
| meetup:generative-ai-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:data-science-leaders | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| meetup:search-and-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8137 | empty |
| meetup:data-for-good-france | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7885 | empty |
| meetup:ia-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:rladies-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7981 | empty |
| meetup:french-aws-ug | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8022 | empty |
| meetup:gdg-paris | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| meetup:semweb-pro | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8021 | empty |
| meetup:lyon-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7979 | empty |
| meetup:lyon-dataviz | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| meetup:tlse-data-science | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7960 | empty |
| meetup:meetup-visualisation-des-donnees-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8025 | empty |
| meetup:ia-innovateurs | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:postgres-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7665 | empty |
| meetup:python-toulouse | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7811 | empty |
| meetup:latoulboxducloudnatif | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8012 | empty |
| meetup:intelligence-artificielle-aix-marseille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7997 | empty |
| meetup:google-developer-group-aix-en-provence | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| meetup:bordeaux-ia | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8031 | empty |
| meetup:meetup-postgresql-lille | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7995 | empty |
| meetup:groupe-meetup-nice-data | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8147 | empty |
| meetup:nice-natural-language-processing-meetup-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7986 | empty |
| meetup:generative-ai-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8117 | empty |
| meetup:python-rennes | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7953 | empty |
| meetup:strasbourg-deep-learning-meetup | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8006 | empty |
| meetup:strasbourg-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7946 | empty |
| meetup:strasbourg-aws-user-group | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7972 | empty |
| meetup:afterwork-ia-montpellier | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7984 | empty |
| meetup:cfdatalovers | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8024 | empty |
| meetup:ai-first | curated | 0 | 0 | 0 | 0 | 0 | 0 | 8003 | empty |
| meetup:ai-for-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7965 | empty |
| meetup:it-business-club-data-cloud-dev | curated | 0 | 0 | 0 | 0 | 0 | 0 | 7987 | empty |
| luma-cal:doctolib-ai-community | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3005 | empty |
| luma-cal:dust | curated | 0 | 0 | 0 | 0 | 0 | 0 | 3078 | empty |
| luma-cal:hcompany.ai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4189 | empty |
| luma-cal:amilabs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5018 | empty |
| luma-cal:notionparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5074 | empty |
| luma-cal:aificionados | curated | 0 | 0 | 0 | 0 | 0 | 0 | 5972 | empty |
| luma-cal:genainetwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6997 | empty |
| luma-cal:ai-automations-make-global-calendar | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8010 | empty |
| eventbrite-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 199 | disabled: Eventbrite answered HTTP 405; disabled for the rest of this run |
| eventbrite-lyon | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
| eventbrite-marseille | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1 | disabled: Eventbrite blocked this run (HTTP 405); not retried |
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
| meetup-city-pages | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 83822 | empty |
| hi-paris-ics | curated | 0 | 0 | 0 | 0 | 0 | 1 | 3335 | FAILED: HTTP 503 |
| aniti-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| saclay-rss | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| actuia-events | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 0 | disabled: News feed, not an event calendar: its dates are publication dates, so it would list news as events. Kept for reference. |
| meetup:generative-ai-nantes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5037 | empty |
| meetup:paris-power-bi-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5165 | empty |
| meetup:finistai-club | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6811 | empty |
| meetup:grenoble-open-artificial-intelligence-meetup-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6013 | empty |
| meetup:nantes-java-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6991 | empty |
| meetup:nocode-france | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8460 | empty |
| meetup:groupe-dutilisateurs-python-grenoble | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8421 | empty |
| meetup:mindstone-lyon-ai-meetup | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7012 | empty |
| meetup:afterwork | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7006 | empty |
| meetup:golang-paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8469 | empty |
| meetup:wptoulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8495 | empty |
| meetup:mug-toulouse-mobile-user-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8360 | empty |
| meetup:rencontres-tech-innovation | noisy | 0 | 0 | 0 | 0 | 0 | 1 | 7037 | FAILED: HTTP 404 |
| meetup:chtijug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8509 | empty |
| meetup:paris-tech-afterwork-talks-networking | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8292 | empty |
| meetup:gdg-rennes | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8366 | empty |
| meetup:staff42 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8327 | empty |
| meetup:proxiadnord | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8477 | empty |
| meetup:parisapi | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8512 | empty |
| meetup:alpesjug | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8577 | empty |
| meetup:lyonjs | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8521 | empty |
| meetup:meetup-harrycow-coworking-toulouse | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8493 | empty |
| meetup:maxsessions | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8417 | empty |
| meetup:rladies-limoges | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6992 | empty |
| meetup:strasbourg-net-group | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8710 | empty |
| luma-cal:cal-ffRVBGHY7mTYyo2 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 1307 | empty |
| luma-cal:softpyramid | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3111 | empty |
| luma-cal:generaldata | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3006 | empty |
| luma-cal:cal-TkcoSrJzwXc0OoH | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3334 | empty |
| luma-cal:cal-nmlSbgrgUcSc38s | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 3990 | empty |
| luma-cal:innodata | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 4283 | empty |
| luma-cal:cal-xnDQkTnb7w62AMf | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5046 | empty |
| luma-cal:bioptimus | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5754 | empty |
| luma-cal:cal-TuVMkyvAzpvdxMP | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 5995 | empty |
| luma-cal:cal-REHoVKcirC6ap3b | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6586 | empty |
| luma-cal:cal-2RFnNXsSmBv6jxb | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6987 | empty |
| luma-cal:cal-qudVygmQRdEbrKC | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6928 | empty |
| luma-cal:complexintelligence | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6946 | empty |
| luma-cal:wimlds_paris | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7136 | empty |
| luma-cal:blackboxai | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7003 | empty |
| luma-cal:cal-TrGiVjKetTXeMC9 | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7003 | empty |
| luma-cal:cal-VZFH4S41YBw5OUR | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7006 | empty |
| luma-cal:cal-yIoKkTuN36JIt3B | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6994 | empty |
| luma-cal:cal-KKIuOnJM0JzdhFo | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 6931 | empty |
| luma-cal:corgiparis | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7847 | empty |
| luma-cal:exapto | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8000 | empty |
| luma-cal:cal-SqDwK6XAVF8AiZh | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7998 | empty |
| luma-cal:cal-qFg6R8OBKsMjMhr | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8020 | empty |
| luma-cal:alpic | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7999 | empty |
| luma-cal:cal-3G8iH6OhKXzkwOU | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 8201 | empty |
| luma-cal:cal-iRk0Ck3LB66OAMa | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7996 | empty |
| luma-cal:cal-5QALGbpeLcvA6dg | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7980 | empty |
| luma-cal:cal-5a2J8U3e8jKPu3W | noisy | 0 | 0 | 0 | 0 | 0 | 0 | 7983 | empty |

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
| hub-franceia | ready | 14681 | 57 |  |
| allai-fr | FAILED |  |  | HTTP 403 |
| bigdataparis | skipped |  |  | robots.txt disallows this path |
| vivatech | FAILED |  |  | HTTP 403 |

## Per city (after dedupe)

| city group | clusters | known | new |
| --- | --- | --- | --- |
| Paris | 115 | 102 | 13 |
| Other France | 29 | 28 | 1 |
| Unknown | 28 | 26 | 2 |
| Online (FR) | 13 | 13 | 0 |
| Rennes | 10 | 10 | 0 |
| Montpellier | 9 | 9 | 0 |
| Lyon | 6 | 6 | 0 |
| Bordeaux | 6 | 6 | 0 |
| Marseille-Aix | 6 | 6 | 0 |
| Nice-Sophia | 4 | 4 | 0 |
| Toulouse | 3 | 3 | 0 |
| Lille | 3 | 3 | 0 |
| Grenoble | 2 | 2 | 0 |
| Strasbourg | 1 | 1 | 0 |
| Nantes | 1 | 1 | 0 |

Places inside "Other France" (after dedupe): Rouen 6, Other France 2, Saint-Étienne 2, Bar-le-Duc 2, Nancy 1, Tremblay-en-France 1, Lorient 1, Royan 1, Rochefort 1, Vesoul 1, Orléans 1, Blois 1, Garges-lès-Gonesse 1, Saint-Dizier 1, Poitiers 1

## Dropped by filters (all sources)

| reason | count |
| --- | --- |
| country | 1398 |
| keyword | 166 |
| window | 118 |
| cancelled | 4 |
| excluded | 1 |

## 10 largest dedupe clusters

| members | title | sources |
| --- | --- | --- |
| 6 | AI Tech & Startup Night - Paris | meetup:nomad-founders-investorsamsterdam, luma-cal:Nomad_Global_Hub, brainberg-fr, briefia-meetups, createwith-paris |
| 5 | Let’s Talk Tech: Building and managing multi-agent systems | meetup:paris-dataops, meetup:ai-agent-builders-paris-by-dataiku, brainberg-fr, briefia-meetups, createwith-paris |
| 5 | Data & IA à Lyon : projets, blocages et retours terrain — Table ronde | meetup:lyon-data-science, meetup:lyondatascience, brainberg-fr, briefia-meetups |
| 5 | AI Tinkerers Paris: Demo Night (Jan 18, 2027) | aitinkerers-paris, aieventlist-paris, aieventlist-europe, briefia-meetups, createwith-paris |
| 4 | Paris AI Agent Summit 2027 | agentconfs, aieventlist-paris, aieventlist-europe, createwith-paris |
| 3 | Serverless & IA : Go vs Python et Helpdesk automatisé | meetup:aws-lyon-amazon-web-services-user-group, brainberg-fr, briefia-meetups |
| 3 | L’IA, votre alliée pour gagner du temps et développer votre projet | meetup:le-wagon-bordeaux-coding-station-bootcamp, brainberg-fr, briefia-meetups |
| 3 | Comment travaille une organisation produit AI-native ? | meetup:frenchproduit-toulouse, luma-cal:frenchproduit-toulouse, brainberg-fr |
| 3 | Labelia - Meetup #4: Learning from Unlabeled Test Data in Tabular Prediction | meetup:data-science-responsable-et-de-confiance, luma-cal:datacraft, brainberg-fr |
| 3 | Jan 13 - Physical AI Meetup: General Purpose Robots | meetup:paris-ai-machine-learning-and-computer-vision-meetup, meetup:computer-vision-israel-meetup, briefia-meetups |

## Failed or empty sources

- hi-paris-ics: FAILED (HTTP 503)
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
- meetup:ai-first: empty (0 items)
- meetup:ai-for-dev: empty (0 items)
- meetup:it-business-club-data-cloud-dev: empty (0 items)
- luma-cal:doctolib-ai-community: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:dust: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:hcompany.ai: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:amilabs: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:notionparis: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:aificionados: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:genainetwork: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- luma-cal:ai-automations-make-global-calendar: empty (0 items) - Fetch via https://api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future&pagination_limit=50 (id from the page's __NEXT_DATA__ props.pageProps.initialData.data.calendar.api_id), or the ICS https://api.lu.ma/ics/get?entity=calendar&id=<id>. Global calendars: keep only events whose geo_address_info.city is French.
- WARNING meetup:ai-first: returned zero items after 7 days of items
- WARNING luma-cal:wimlds_paris: returned zero items after 7 days of items
- WARNING luma-cal:cal-5QALGbpeLcvA6dg: returned zero items after 7 days of items

## Discovery (Meetup groups and Luma calendars)

- meetup grenoble-conversational-english: ok, polled from now on
- meetup paris-data-science-odsc: ok, polled from now on
- meetup computer-vision-israel-meetup: ok, polled from now on
- luma aitinkerers: ok, polled from now on

## Notes

- Ledger/ health/ cache files written; elapsed 184 s.
