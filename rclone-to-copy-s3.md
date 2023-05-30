# SETUP 
rclone config

# COPY
## Test
rclone copy --metadata --dry-run ncsa:gleaner aws_dev:gleaner

## run
rclone copy --metadata  ncsa:gleaner aws_dev:gleaner