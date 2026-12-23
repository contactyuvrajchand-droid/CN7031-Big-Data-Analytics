# Hadoop HDFS

Manage HDFS directories, upload, archive and retrieve files, inspect storage metadata and policies.

## Notebook

[CN7031_Week2_HDFS.ipynb](CN7031_Week2_HDFS.ipynb)

## Setup

The notebook first uses an uploaded /content/access_log_NASA; otherwise it downloads and decompresses the public July 1995 NASA log. The course PDF reports a 205,242,368-byte file; the public copy is not verified as identical. Source: https://ita.ee.lbl.gov/html/contrib/NASA-HTTP.html. If download fails, retrieve the gzip from https://github.com/greymd/NASA-HTTP/blob/main/NASA_access_log_Jul95.gz and decompress it to access_log_NASA.

Open in Google Colab, select a CPU runtime, and run the cells in order. Solution code is statically checked, but full runtime execution was not performed. Instructor attribution is retained; AI-assisted study solutions are not original independent coursework.
