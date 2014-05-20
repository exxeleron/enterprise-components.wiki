1. Publishing and distribution of High Frequency data (`tickHF`):
    - tuned for handling large volumes of data
    - ensures minimal latency publishing
    - maintains subscription lists
    - provides data recovery facility (all records stored in binary journal) 
    - performs journal rollover at end-of-day
1. Distribution of Low Frequency data (`tickLF`):
    - designed for reference data handling 
    - handles inserts, upserts, updates and deletes
    - allows data validation (e.g. model consistency check)
    - allows data enrichment via user defined plugins (e.g. adding time column, adjustments of data
      content, etc.)
    - provides data recovery facility (all records stored in binary journal)
    - performs journal rollover at end of day
    - maintains subscription lists
    - provides ability for using custom plugins

Custom plugins are helpful tools when there is a need for data or model manipulation. For example,
if received data does not contain a time column which is required in the data model, the user can
use a custom plugin to dynamically add this missing column to the output table.
