Curate, or manage, your Elasticsearch indices and snapshots

==Delete indexes (older than 30 days)

/bin/curator_cli --host elkprd01.cosmote.gr delete_indices --filter_list '{"filtertype":"age","source":"name","timestring":"%Y.%m.%d","unit":"days","unit_count":30,"direction":"older
"}'

==Show indexes

curator_cli --host elkprd01.cosmote.gr show_indices