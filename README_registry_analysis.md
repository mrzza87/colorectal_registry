# Python
__pycache__/
*.py[cod]
.venv/
venv/
.ipynb_checkpoints/

# macOS
.DS_Store

# Restricted SEER case-level data
data/raw/
data/processed/



# Ignore all CSVs by default
*.csv

# Allow only aggregate output tables
!outputs/
!outputs/tables/
!outputs/tables/*.csv