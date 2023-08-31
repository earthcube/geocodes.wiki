in portainer, log onto console for s3

## configure login

` mc alias set local http://localhost:9000 ACCESS SECRET`

## check:
mc alias ls

## remove older than 30 days: (remove --dry-run once tested)

`mc rm local/dvtest/summoned/geocodes_demo_datasets --older-than 30d -r --dangerous --dry-run --force `

## clean out the summoned and milled  (remove --dry-run once tested)

`mc rm local/dvtest/summoned/ local/dvtest/milled/  local/dvtest/prov/ --older-than 30d -r --dangerous --dry-run --force `