in portainer, log onto console for s3

## configure login

` mc alias set local http://localhost:9000 ACCESS SECRET`

## check:
mc alias ls

## how may files in a summoned directory
`mc ls --summarize local/gleaner-wf/summoned/ssdbiodp`

## remove older than 30 days: (remove --dry-run once tested)

`mc rm local/dvtest/summoned/geocodes_demo_datasets --older-than 30d -r --dangerous --dry-run --force `

## clean out the summoned and milled  (remove --dry-run once tested)

`mc rm local/dvtest/summoned/ local/dvtest/milled/  local/dvtest/prov/ --older-than 30d -r --dangerous --dry-run --force `

## find by metadata

https://min.io/docs/minio/linux/reference/minio-mc/mc-find.html#find-objects-with-matching-metadata

`mc find --metadata="X-Amz-Meta-Url=https://raw.githubusercontent.com/earthcube/GeoCODES-Metadata/main/metadata/Dataset/allgood/argo-20220707.json" local/dvtest/summoned/`
