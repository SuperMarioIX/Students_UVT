# whisper2-alt

For now starting the tool is trivial, tool might not be optimized fully with CLOUD LOGS, but shall work at least minimal

# Option --overview
```
TRIGGER: python main.py --file=<your_log_file_name>.log --overview
OUTPUT: output_<your_log_file_name>/<your_log_file_name>_overview.json & <your_log_file_name>_overview.log
NOTE:
    If in overview you have all the EXPECTED INFO_MODEL EVENTS matched, you will not see deeper analysis. Feature ongoing now
```
# Option --frames
```
TRIGGER: python main.py --file=<your_log_file_name>.log --frames
OUTPUT: output_<your_log_file_name>/<your_log_file_name>_frames.json & <your_log_file_name>_frames_summary.log
```

# Option --lowActivity
```
TRIGGER: python main.py --file=<your_log_file_name>.log --frames --lowActivity
OUTPUT: output_<your_log_file_name>/<your_log_file_name>_frames.json & <your_log_file_name>_frames_summary.log
NOTE: 
    When used --lowActivity with --frames or --overview, drop low-activity components from output
    INTERNAL IN TOOL: LOW_ACTIVITY_MAX_FRAMES = 6          # e.g. components with <= 6 frames
    INTERNAL IN TOOL: LOW_ACTIVITY_MAX_TOTAL_MSGS = 4      # and total (in+consume+out) <= 4

    Rules (OR together):

      0) Completely silent:
         - last frame's (in + consume + out) == 0

      1) Threshold rule:
         - number of frames <= LOW_ACTIVITY_MAX_FRAMES, AND
         - last frame's (in + consume + out) <= LOW_ACTIVITY_MAX_TOTAL_MSGS

      2) No-out rule (updated):
         - last frame has out == 0, AND
         - EITHER
              (in >= 1 AND consume >= 1)
           OR (in == 0 AND consume == 0)
```