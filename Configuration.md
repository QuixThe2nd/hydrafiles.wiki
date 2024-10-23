Default values can be found at `/config.default.json`.

### Usage
If running via startup file, custom config can be set at `/config.json`.

If running via compiled binary, config can be piped like this: `./hydrafiles ./config.json`.

If using as library, config can be piped like this: `new Hydrafiles(config)`.

### Options
```ts
interface Config {
  port: number // HTTP listen port
  hostname: string // HTTP listen hostname
  max_cache: number // Max cache size in bytes, will purge cache when reached (0 = No Cache, -1 = Unlimited)
  perma_files: string[] // Files to keep during cache purge
  burn_rate: number // If `max_cache` isn't -1: Percentage of cache to clear when `max_cache` reached (0 = 0% deleted, 0.5 = 50% deleted, 1 = 100% deleted) (Files will still be deleted even with this option set to 0, this config deletes additional space to make cache purges less frequent)
  metadata_endpoint: string // Endpoint to fetch file metadata from
  bootstrap_nodes: string[] // Root URL (`https://hostname:port`) of nodes to bootstrap network connection off
  public_hostname: string // Root URL (`https://hostname:port`) to announce to other nodes
  prefer_node: 'HIGHEST_HITRATE' | 'FASTEST' | 'LEAST_USED' | 'RANDOM' // Order to check nodes when fetching data from the network
  upload_secret: string // Place random string to authenticate HTTP uploads
  memory_threshold: number // When expected RAM usage + `memory_threshold` is greater than free memory, pause tasks
  memory_threshold_reached_wait: number // How frequently to recheck memory usage if tasks are paused in MS
  timeout: number // How long to wait before timing out a connection with a node in MS
  log_level: 'normal' | 'verbose' // Set to verbose if you need better error reporting
  summary_speed: number // How often to log client state in MS (-1 = Off)
  compare_speed: number // How often to compare file list and node list with other nodes
  backfill: boolean // Whether or not you'd like to donate spare storage (up to `max_cache`)
  compare_nodes: boolean // Whether or not to compare nodes with others (DO NOT TURN OFF)
  compare_files: boolean // Whether or not to compare nodes with others
  database_logs: boolean // Whether or not to log successful queries
  cache_s3: boolean // Whether or not S3 files should be cached
  s3_access_key_id: string
  s3_secret_access_key: string
  s3_endpoint: string
}
```

### S3
If you have configured your client to connect to an S3-compatible bucket, to maintain anonymity, ensure your bucket is not publicly accessible, and only your node can access it.