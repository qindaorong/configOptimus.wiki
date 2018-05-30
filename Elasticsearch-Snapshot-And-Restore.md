## Snapshot And Restore

### Configuration

  update `elasticsearch.yml`, add:
  ``` yml
  path.repo: ["your-backup-path"]
  ```

  restart `Elasticsearch`

### Create Snapshot

  Create repository firstly
  ```
  POST _snapshot/my_backup?pretty
  {
    "type": "fs",
    "settings": {
        "location": "/opt/app/elasticsearch-6.2.4/backup",
        "compress": true
    }
  }
  ```

  Create Snapshot for all indices
  ```
  PUT _snapshot/my_backup/snapshot_1
  ```
  
  or you can create snapshot for specific index.
  ```
  PUT _snapshot/my_backup/snapshot_1?wait_for_completion=true
  {"indices":"test"}
  ```

  view created snapshot
  ```
  GET _snapshot/my_backup/snapshot_1
  ```

## Restore
  ```
  POST /_snapshot/my_backup/snapshot_1/_restore
  ```

## Reference
  - [Snapshot And Restore](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-snapshots.html)
