# DIGRC Performance Optimisation
## 🎯 Priority Action Plan

**Critical Fixes**

1. ✅ Fix N+1 queries (batch the 93 queries into 2-3 queries)
2. ✅ Add essential indexes
3. ✅ Test query performance with EXPLAIN

**Infrastructure** 4. ✅ Deploy Redis for caching 5. ✅ Optimize MySQL configuration 6. ✅ Switch to fast SSD storage class

**Application Layer** 7. ✅ Implement caching in PHP 8. ✅ Add pagination to APIs 9. ✅ Optimize Vue.js frontend


## 🎯 Immediate Fixes for N+1 Queries

### 1. **Batch the Count Queries**

The first pattern shows 41 separate count queries. Replace this:

```php
// BAD: N+1 pattern
foreach ($projects as $project) {
    $count = DB::query("SELECT count(*) FROM grc_task_inventory 
                        WHERE company_id = ? AND project_id = ?", 
                        [$companyId, $project->id]);
}
```

With this:

```php
// GOOD: Single query with GROUP BY
$projectIds = array_column($projects, 'id');
$counts = DB::query("
    SELECT project_id, COUNT(*) as count 
    FROM grc_task_inventory 
    WHERE company_id = ? AND project_id IN (" . implode(',', array_fill(0, count($projectIds), '?')) . ")
    GROUP BY project_id
", array_merge([$companyId], $projectIds));

// Index the results
$countMap = array_column($counts, 'count', 'project_id');
```

### 2. **Batch the Complex JOIN Queries**

Similarly for Pattern #2:

```php
// GOOD: Single query fetching all tasks
$allTasks = DB::query("
    SELECT 
        task.*,
        account.identity AS user_identity,
        account.name AS user_name,
        account.email AS user_email,
        account.mobile AS user_mobile,
        account_assigner.identity AS assigner_identity,
        account_assigner.name AS assigner_name,
        account_assigner.email AS assigner_email,
        account_assigner.mobile AS assigner_mobile,
        control.title AS control_title,
        control.slug AS control_slug,
        domain.title AS domain_title,
        domain.slug AS domain_slug,
        framework.title AS framework_title,
        framework.slug AS framework_slug
    FROM grc_task_inventory AS task
    LEFT JOIN user_account AS account ON task.user_id = account.id
    LEFT JOIN user_account AS account_assigner ON task.assigner_id = account_assigner.id
    LEFT JOIN grc_nexus_control AS control ON task.control_id = control.id
    LEFT JOIN grc_nexus_domain AS domain ON task.domain_id = domain.id
    LEFT JOIN grc_nexus_framework AS framework ON task.framework_id = framework.id
    WHERE task.company_id = ? 
    AND task.project_id IN (" . implode(',', array_fill(0, count($projectIds), '?')) . ")
    ORDER BY task.project_id, task.id DESC
", array_merge([$companyId], $projectIds));

// Group by project_id in PHP
$tasksByProject = [];
foreach ($allTasks as $task) {
    $tasksByProject[$task['project_id']][] = $task;
}
```

## 🗄️ Database Optimizations

### 3. **Essential Indexes**

```sql
-- For the count query pattern
CREATE INDEX idx_task_company_project 
ON grc_task_inventory(company_id, project_id);

-- For the complex query with JOINs
CREATE INDEX idx_task_user ON grc_task_inventory(user_id);
CREATE INDEX idx_task_assigner ON grc_task_inventory(assigner_id);
CREATE INDEX idx_task_control ON grc_task_inventory(control_id);
CREATE INDEX idx_task_domain ON grc_task_inventory(domain_id);
CREATE INDEX idx_task_framework ON grc_task_inventory(framework_id);

-- Composite index for main query
CREATE INDEX idx_task_company_project_id 
ON grc_task_inventory(company_id, project_id, id DESC);

-- Indexes on lookup tables
CREATE INDEX idx_user_account_id ON user_account(id);
CREATE INDEX idx_control_id ON grc_nexus_control(id);
CREATE INDEX idx_domain_id ON grc_nexus_domain(id);
CREATE INDEX idx_framework_id ON grc_nexus_framework(id);
```

### 4. **Query Analysis**

Run these to verify index usage:

```sql
EXPLAIN SELECT count(*) AS count 
FROM grc_task_inventory 
WHERE company_id = 2 AND project_id = 881;

EXPLAIN SELECT task.* 
FROM grc_task_inventory AS task
LEFT JOIN user_account AS account ON task.user_id = account.id
WHERE task.company_id = 2 AND task.project_id = 881;
```

Look for `type: ALL` (bad) vs `type: ref` or `type: range` (good).

## 🚀 Kubernetes & Storage Optimizations

### 5. **MySQL Configuration for K8s**

Create a ConfigMap for MySQL tuning:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-config
data:
  my.cnf: |
    [mysqld]
    # InnoDB Buffer Pool (set to 70-80% of available RAM)
    innodb_buffer_pool_size = 2G
    innodb_buffer_pool_instances = 4
    
    # Query Cache
    query_cache_type = 1
    query_cache_size = 256M
    query_cache_limit = 2M
    
    # Connection Settings
    max_connections = 200
    thread_cache_size = 50
    
    # InnoDB Performance
    innodb_flush_log_at_trx_commit = 2
    innodb_log_file_size = 512M
    innodb_log_buffer_size = 16M
    innodb_flush_method = O_DIRECT
    
    # Read Performance
    read_buffer_size = 2M
    read_rnd_buffer_size = 4M
    sort_buffer_size = 2M
    join_buffer_size = 2M
    
    # Temporary Tables
    tmp_table_size = 64M
    max_heap_table_size = 64M
    
    # Slow Query Log (for monitoring)
    slow_query_log = 1
    slow_query_log_file = /var/log/mysql/slow-query.log
    long_query_time = 1
```

### 6. **Storage Class for Better I/O**

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs  # or your cloud provider
parameters:
  type: gp3  # or io2 for even better performance
  iops: "3000"
  throughput: "125"
  fsType: ext4
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

### 7. **MySQL StatefulSet with Optimized Storage**

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        resources:
          requests:
            memory: "3Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        volumeMounts:
        - name: mysql-data
          mountPath: /var/lib/mysql
        - name: mysql-config
          mountPath: /etc/mysql/conf.d
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: password
  volumeClaimTemplates:
  - metadata:
      name: mysql-data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 100Gi
```

## 📦 Caching Layer

### 8. **Add Redis for Query Caching**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        command:
        - redis-server
        - --maxmemory 768mb
        - --maxmemory-policy allkeys-lru
        ports:
        - containerPort: 6379
```

### 9. **PHP Redis Caching Implementation**

```php
class TaskRepository {
    private $redis;
    
    public function __construct($redis) {
        $this->redis = $redis;
    }
    
    public function getTaskCountsByProjects($companyId, $projectIds) {
        $cacheKey = "task_counts:{$companyId}:" . implode(',', $projectIds);
        
        // Try cache first
        $cached = $this->redis->get($cacheKey);
        if ($cached) {
            return json_decode($cached, true);
        }
        
        // Query database
        $counts = DB::query("
            SELECT project_id, COUNT(*) as count 
            FROM grc_task_inventory 
            WHERE company_id = ? AND project_id IN (?)
            GROUP BY project_id
        ", [$companyId, $projectIds]);
        
        // Cache for 5 minutes
        $this->redis->setex($cacheKey, 300, json_encode($counts));
        
        return $counts;
    }
    
    public function invalidateTaskCache($companyId, $projectId) {
        // Invalidate when tasks are created/updated/deleted
        $pattern = "task_counts:{$companyId}:*{$projectId}*";
        $keys = $this->redis->keys($pattern);
        if ($keys) {
            $this->redis->del($keys);
        }
    }
}
```

## 🎨 Frontend Optimizations (Vue.js)

### 10. **Implement Pagination & Virtual Scrolling**

```vue
<template>
  <div>
    <!-- Use virtual scrolling for large lists -->
    <RecycleScroller
      :items="tasks"
      :item-size="80"
      key-field="id"
      v-slot="{ item }"
    >
      <TaskItem :task="item" />
    </RecycleScroller>
    
    <!-- Or pagination -->
    <Pagination 
      :total="totalTasks"
      :page-size="50"
      @change="loadPage"
    />
  </div>
</template>

<script>
export default {
  data() {
    return {
      tasks: [],
      currentPage: 1,
      pageSize: 50
    }
  },
  methods: {
    async loadPage(page) {
      // Only load what's needed
      const response = await api.get('/tasks', {
        params: {
          page,
          limit: this.pageSize,
          company_id: this.companyId,
          project_id: this.projectId
        }
      });
      this.tasks = response.data.tasks;
    }
  }
}
</script>
```

### 11. **API Response Optimization**

```php
// Add pagination to API
function getTasks($companyId, $projectId, $page = 1, $limit = 50) {
    $offset = ($page - 1) * $limit;
    
    $tasks = DB::query("
        SELECT 
            task.*,
            account.name AS user_name,
            control.title AS control_title,
            domain.title AS domain_title,
            framework.title AS framework_title
        FROM grc_task_inventory AS task
        LEFT JOIN user_account AS account ON task.user_id = account.id
        LEFT JOIN grc_nexus_control AS control ON task.control_id = control.id
        LEFT JOIN grc_nexus_domain AS domain ON task.domain_id = domain.id
        LEFT JOIN grc_nexus_framework AS framework ON task.framework_id = framework.id
        WHERE task.company_id = ? AND task.project_id = ?
        ORDER BY task.id DESC
        LIMIT ? OFFSET ?
    ", [$companyId, $projectId, $limit, $offset]);
    
    // Get total count (cached)
    $total = $this->getTaskCount($companyId, $projectId);
    
    return [
        'tasks' => $tasks,
        'total' => $total,
        'page' => $page,
        'pages' => ceil($total / $limit)
    ];
}
```




