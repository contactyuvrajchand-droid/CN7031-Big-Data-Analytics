# CN7031 Big Data Analytics — Datasets

This folder collects the data files supplied with the lab materials, including the full GHTorrent log.

| Week | Files |
|---|---|
| 4 | Customers.txt, Orders.txt, Sample.txt, wordcount_simple.txt |
| 5 | CompleteDataset.csv, PlayerAttributeData.csv, PlayerPersonalData.csv, PlayerPlayingPositionData.csv |
| 6 | kddcup.data_10_percent.gz |
| 8 | kddcup.data.gz |
| 9 | ghtorrent-logs.txt.gz (319,954,955 bytes) |

## Other datasets

- Week 2: Use the notebook to download the public July 1995 NASA log. The Moodle copy was not included.
- Week 3: The notebook downloads retail_db.sql.
- Week 5 extra: The notebook generates access.log.
- Week 7: The notebook downloads the IMDb dataset via Hugging Face.

## GitHub

Copy this datasets folder into the existing repository. The full GHTorrent file is too large for ordinary GitHub uploads, so this folder includes a .gitattributes rule for Git LFS. Install Git LFS if necessary (https://git-lfs.com/), then run from the repository root:

```bash
git lfs install
git add datasets
git lfs ls-files
git commit -m "Add lab datasets"
git push
```

Confirm ghtorrent-logs.txt.gz appears in git lfs ls-files before committing. Git LFS storage and transfer allowances may apply. If LFS is unavailable, keep the GHTorrent log outside GitHub and upload it directly to Colab instead.

For Colab, upload the relevant data files from the appropriate folder to /content. The original weekly folders in the repository already contain the Week 4, 5, 6 and 8 data, so this collection duplicates those files for convenience.

Check course data sharing permissions before publishing publicly.
