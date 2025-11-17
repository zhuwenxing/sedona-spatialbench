# SpatialBench 基准测试详细分析

<!---
  Licensed to the Apache Software Foundation (ASF) under one
  or more contributor license agreements.  See the NOTICE file
  distributed with this work for additional information
  regarding copyright ownership.  The ASF licenses this file
  to you under the Apache License, Version 2.0 (the
  "License"); you may not use this file except in compliance
  with the License.  You may obtain a copy of the License at
    http://www.apache.org/licenses/LICENSE-2.0
  Unless required by applicable law or agreed to in writing,
  software distributed under the License is distributed on an
  "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
  KIND, either express or implied.  See the License for the
  specific language governing permissions and limitations
  under the License.
-->

## 概述

SpatialBench 是一个开源的空间数据库性能基准测试套件，专门用于评估不同数据库引擎在地理空间分析查询方面的性能表现。本文档提供了该基准测试系统的详细技术分析。

## 目录

1. [项目架构](#项目架构)
2. [数据生成系统](#数据生成系统)
3. [基准查询详解](#基准查询详解)
4. [多引擎支持](#多引擎支持)
5. [运行指南](#运行指南)
6. [性能评估方法](#性能评估方法)

---

## 项目架构

### 核心组件

SpatialBench 项目由以下核心组件构成：

#### 1. 数据生成工具 (`spatialbench-cli/`)

基于 Rust 开发的命令行工具，用于生成符合真实场景的合成空间数据。

**关键文件：**
- `spatialbench-cli/src/main.rs` - CLI 入口和参数解析
- `spatialbench-cli/tests/cli_integration.rs` - 集成测试
- `spatialbench-config.yml` - 数据生成配置文件

#### 2. 查询定义模块

**`print_queries.py`** (453行)
- 包含所有 SQL 查询的定义
- 使用面向对象设计，支持多个数据库 dialect
- 基类：`SpatialBenchBenchmark`
- 子类：`DatabricksSpatialBenchBenchmark`、`DuckDBSpatialBenchBenchmark`、`SedonaDBSpatialBenchBenchmark`

**`geopandas.py`** (625行)
- GeoPandas 引擎的 Python 原生实现
- 包含 12 个查询函数 (q1-q12)
- 使用 Shapely 和 GeoPandas 进行地理空间计算

#### 3. 文档系统 (`docs/`)

- `queries.md` / `queries.ipynb` - 查询说明和可执行示例
- `overview-methodology.md` - 方法论和最佳实践
- `single-node-benchmarks.md` - 单节点性能测试结果
- `quickstart.md` - 快速入门指南

### 数据模型

SpatialBench 使用交通运输场景的数据模型，包含 6 张表：

| 表名 | 主键 | 几何类型 | 描述 |
|------|------|----------|------|
| `trip` | t_tripkey | Point (pickup/dropoff) | 行程记录，包含上下车地点、时间、费用等 |
| `building` | b_buildingkey | Polygon | 建筑物边界多边形 |
| `zone` | z_zonekey | Polygon | 区域边界（如县、城市区域） |
| `customer` | c_custkey | - | 客户信息（非空间） |
| `driver` | d_driverkey | - | 司机信息（非空间） |
| `vehicle` | v_vehiclekey | - | 车辆信息（非空间） |

---

## 数据生成系统

### 配置文件解析 (`spatialbench-config.yml`)

数据生成基于 **Hierarchical Thomas 点过程**，这是一个统计学上的空间点分布模型，能够生成具有真实聚类特性的地理数据。

#### Trip 表配置

```yaml
trip:
  dist_type: HierarchicalThomas
  geom_type: point
  dim: 2
  seed: 56789
  params:
    cities: 60000           # 城市聚类中心数量
    sub_mean: 15           # 每个城市的子聚类平均数
    sub_sd: 12             # 子聚类数量标准差
    sub_min: 2             # 最小子聚类数
    sub_max: 80            # 最大子聚类数
    sigma_city: 0.006      # 城市级别的空间分散程度
    sigma_sub: 0.003       # 子聚类的空间分散程度
    pareto_alpha_city: 0.80  # Pareto 分布参数（控制城市权重）
    pareto_xm_city: 1.0
    pareto_alpha_sub: 1.00   # Pareto 分布参数（控制子聚类权重）
    pareto_xm_sub: 1.0
```

**设计原理：**
- **Hierarchical Thomas 过程** 模拟真实世界的聚类现象（如城市中的热门区域）
- **两级聚类**：城市级别 → 子区域级别，反映真实的城市结构
- **Pareto 分布** 用于权重分配，少数区域有大量行程（符合真实场景）

#### Building 表配置

```yaml
building:
  dist_type: HierarchicalThomas
  geom_type: polygon
  maxseg: 7              # 多边形最大边数
  polysize: 0.000039     # 多边形大小（度）
  params:
    cities: 10000        # 建筑聚类数量
    sub_mean: 5
    sigma_city: 0.1
    sigma_sub: 0.01
```

### CLI 工具使用

#### 安装

```bash
# 使用 Cargo 安装
cargo install --path ./spatialbench-cli

# 或使用 pip (如果发布到 PyPI)
pip install spatialbench-cli
```

#### 基本用法

```bash
# 生成 Scale Factor 1 的所有表
spatialbench-cli --scale-factor 1 --format parquet

# 指定输出目录
spatialbench-cli -s 1 --output-dir data/sf1

# 生成特定表
spatialbench-cli -s 1 --tables trip,building,zone

# 生成多个分区（用于分布式系统）
spatialbench-cli -s 10 --parts 4

# 控制每个文件的大小
spatialbench-cli -s 10 --mb-per-file 256

# 同时控制分区数和文件大小
spatialbench-cli -s 10 --parts 8 --mb-per-file 128
```

#### Scale Factor 说明

- **SF=1**: 约 600 万行程记录，适合单机测试
- **SF=10**: 约 6000 万行程记录，适合中等规模测试
- **SF=100**: 约 6 亿行程记录，适合分布式系统测试

---

## 基准查询详解

SpatialBench 包含 12 个精心设计的查询，覆盖主要的空间操作类型。

### Q1: 城市中心附近的行程查询

**业务场景：** 查找 Sedona 市中心 50km 半径内的所有行程，按距离排序

**测试的空间特性：**
- 距离过滤 (`ST_DWithin`)
- 点到点的距离计算 (`ST_Distance`)
- 坐标提取 (`ST_X`, `ST_Y`)
- 空间索引性能

**SQL 查询 (SedonaSpark):**

```sql
SELECT
    t.t_tripkey,
    ST_X(ST_GeomFromWKB(t.t_pickuploc)) AS pickup_lon,
    ST_Y(ST_GeomFromWKB(t.t_pickuploc)) AS pickup_lat,
    t.t_pickuptime,
    ST_Distance(ST_GeomFromWKB(t.t_pickuploc),
                ST_GeomFromText('POINT (-111.7610 34.8697)')) AS distance_to_center
FROM trip t
WHERE ST_DWithin(ST_GeomFromWKB(t.t_pickuploc),
                 ST_GeomFromText('POINT (-111.7610 34.8697)'),
                 0.45)  -- 50km 半径
ORDER BY distance_to_center ASC, t.t_tripkey ASC
```

**性能考量：**
- 空间索引（如 R-tree）对此查询至关重要
- `ST_DWithin` 应使用空间索引快速过滤
- 排序操作可能需要物化结果

---

### Q2: 区域内行程统计

**业务场景：** 统计 Coconino County 区域内开始的行程数量

**测试的空间特性：**
- 点在多边形内判断 (`ST_Intersects`)
- 子查询优化
- 空间连接性能

**SQL 查询:**

```sql
SELECT COUNT(*) AS trip_count_in_coconino_county
FROM trip t
WHERE ST_Intersects(ST_GeomFromWKB(t.t_pickuploc),
                    (SELECT ST_GeomFromWKB(z.z_boundary)
                     FROM zone z
                     WHERE z.z_name = 'Coconino County'
                     LIMIT 1))
```

**性能考量：**
- 子查询是否被优化（物化或内联）
- 空间索引对点在多边形内查询的加速效果

---

### Q3: 时空聚合分析

**业务场景：** 分析 Sedona 市中心 15km 半径内的月度行程统计

**测试的空间特性：**
- 带缓冲区的距离过滤 (`ST_DWithin` 与多边形)
- 时间聚合 (`DATE_TRUNC`)
- 多列聚合 (COUNT, AVG)

**SQL 查询:**

```sql
SELECT
    DATE_TRUNC('month', t.t_pickuptime) AS pickup_month,
    COUNT(t.t_tripkey) AS total_trips,
    AVG(t.t_distance) AS avg_distance,
    AVG(t.t_dropofftime - t.t_pickuptime) AS avg_duration,
    AVG(t.t_fare) AS avg_fare
FROM trip t
WHERE ST_DWithin(
    ST_GeomFromWKB(t.t_pickuploc),
    ST_GeomFromText('POLYGON((-111.9060 34.7347, ...))'),
    0.045  -- 5km 缓冲区
)
GROUP BY pickup_month
ORDER BY pickup_month
```

**性能考量：**
- 空间过滤与时间聚合的执行顺序
- 分组聚合的内存消耗

---

### Q4: 空间连接与排序

**业务场景：** 分析小费最高的 1000 次行程的区域分布

**测试的空间特性：**
- Top-K 查询优化
- 空间连接 (`ST_Within`)
- JOIN 后的聚合

**SQL 查询:**

```sql
SELECT z.z_zonekey, z.z_name, COUNT(*) AS trip_count
FROM zone z
JOIN (
    SELECT t.t_pickuploc
    FROM trip t
    ORDER BY t.t_tip DESC, t.t_tripkey ASC
    LIMIT 1000
) top_trips ON ST_Within(ST_GeomFromWKB(top_trips.t_pickuploc),
                         ST_GeomFromWKB(z.z_boundary))
GROUP BY z.z_zonekey, z.z_name
ORDER BY trip_count DESC, z.z_zonekey ASC
```

**性能考量：**
- 子查询的 Top-K 优化（堆排序 vs 全排序）
- 空间连接算法（Nested Loop vs Spatial Join）

---

### Q5: 凸包计算

**业务场景：** 计算重复客户的月度活动范围（下车点的凸包面积）

**测试的空间特性：**
- 几何聚合 (`ST_Collect`, `ARRAY_AGG`)
- 凸包计算 (`ST_ConvexHull`)
- 面积计算 (`ST_Area`)

**SQL 查询 (SedonaSpark):**

```sql
SELECT
    c.c_custkey,
    c.c_name AS customer_name,
    DATE_TRUNC('month', t.t_pickuptime) AS pickup_month,
    ST_Area(ST_ConvexHull(ST_Collect(ARRAY_AGG(ST_GeomFromWKB(t.t_dropoffloc)))))
        AS monthly_travel_hull_area,
    COUNT(*) as dropoff_count
FROM trip t
JOIN customer c ON t.t_custkey = c.c_custkey
GROUP BY c.c_custkey, c.c_name, pickup_month
HAVING dropoff_count > 5
ORDER BY dropoff_count DESC, c.c_custkey ASC
```

**Dialect 差异：**

| 引擎 | `ST_Collect` 实现 |
|------|------------------|
| SedonaSpark | `ST_Collect(ARRAY_AGG(...))` |
| SedonaDB | `ST_Collect(...)` (直接聚合) |
| Databricks | `ST_Union_Agg(...)` (替代方案) |

**性能考量：**
- 大量点的凸包计算复杂度（O(n log n)）
- 聚合函数的内存消耗

---

### Q6: 多条件空间过滤

**业务场景：** 统计 50km 边界框内各区域的行程指标

**测试的空间特性：**
- 笛卡尔积 + 空间过滤
- `ST_Contains` (区域在边界框内)
- `ST_Within` (行程在区域内)

**SQL 查询:**

```sql
SELECT
    z.z_zonekey,
    z.z_name,
    COUNT(t.t_tripkey) AS total_pickups,
    AVG(t.t_totalamount) AS avg_distance,
    AVG(t.t_dropofftime - t.t_pickuptime) AS avg_duration
FROM trip t, zone z
WHERE ST_Contains(
        ST_GeomFromText('POLYGON((-112.2110 34.4197, ...))'),
        ST_GeomFromWKB(z.z_boundary)
    )
    AND ST_Within(ST_GeomFromWKB(t.t_pickuploc), ST_GeomFromWKB(z.z_boundary))
GROUP BY z.z_zonekey, z.z_name
ORDER BY total_pickups DESC, z.z_zonekey ASC
```

**性能考量：**
- 两次空间过滤的执行顺序
- 是否使用空间索引

---

### Q7: 几何计算与绕行检测

**业务场景：** 通过比较报告距离与直线距离检测绕行行程

**测试的空间特性：**
- 线段构建 (`ST_MakeLine`)
- 线长度计算 (`ST_Length`)
- CTE (Common Table Expression) 优化

**SQL 查询 (SedonaSpark):**

```sql
WITH trip_lengths AS (
    SELECT
        t.t_tripkey,
        t.t_distance AS reported_distance_m,
        ST_Length(ST_MakeLine(
            ST_GeomFromWKB(t.t_pickuploc),
            ST_GeomFromWKB(t.t_dropoffloc)
        )) / 0.000009 AS line_distance_m
    FROM trip t
)
SELECT
    t.t_tripkey,
    t.reported_distance_m,
    t.line_distance_m,
    t.reported_distance_m / NULLIF(t.line_distance_m, 0) AS detour_ratio
FROM trip_lengths t
ORDER BY detour_ratio DESC NULLS LAST, reported_distance_m DESC, t_tripkey ASC
```

**Dialect 差异：**
- **SedonaSpark/DuckDB/SedonaDB**: `ST_MakeLine(point1, point2)`
- **Databricks**: `ST_MakeLine(Array(point1, point2))` (需要数组参数)

---

### Q8: 距离连接

**业务场景：** 统计每栋建筑 500m 内的接客点数量

**测试的空间特性：**
- 距离连接 (`ST_DWithin` 在 JOIN 条件中)
- 大表 JOIN 性能

**SQL 查询:**

```sql
SELECT b.b_buildingkey, b.b_name, COUNT(*) AS nearby_pickup_count
FROM trip t
JOIN building b
    ON ST_DWithin(ST_GeomFromWKB(t.t_pickuploc),
                  ST_GeomFromWKB(b.b_boundary),
                  0.0045)  -- 约 500m
GROUP BY b.b_buildingkey, b.b_name
ORDER BY nearby_pickup_count DESC, b.b_buildingkey ASC
```

**性能考量：**
- 空间连接算法（Spatial Hash Join, R-tree Join）
- 数据倾斜问题（热门建筑周围行程数量多）

---

### Q9: 建筑合并检测 (IoU)

**业务场景：** 通过 IoU (Intersection over Union) 检测重复或重叠的建筑物

**测试的空间特性：**
- 空间自连接
- 交集计算 (`ST_Intersection`)
- 面积计算 (`ST_Area`)
- 复杂的几何运算

**SQL 查询:**

```sql
WITH b1 AS (
    SELECT b_buildingkey AS id, ST_GeomFromWKB(b_boundary) AS geom
    FROM building
),
b2 AS (
    SELECT b_buildingkey AS id, ST_GeomFromWKB(b_boundary) AS geom
    FROM building
),
pairs AS (
    SELECT
        b1.id AS building_1,
        b2.id AS building_2,
        ST_Area(b1.geom) AS area1,
        ST_Area(b2.geom) AS area2,
        ST_Area(ST_Intersection(b1.geom, b2.geom)) AS overlap_area
    FROM b1
    JOIN b2 ON b1.id < b2.id AND ST_Intersects(b1.geom, b2.geom)
)
SELECT
    building_1,
    building_2,
    area1,
    area2,
    overlap_area,
    CASE
        WHEN overlap_area = 0 THEN 0.0
        WHEN (area1 + area2 - overlap_area) = 0 THEN 1.0
        ELSE overlap_area / (area1 + area2 - overlap_area)
    END AS iou
FROM pairs
ORDER BY iou DESC, building_1 ASC, building_2 ASC
```

**性能考量：**
- 自连接的复杂度 O(n²)，需要空间索引优化
- `ST_Intersection` 是计算密集型操作
- 确定性排序保证结果可重现

---

### Q10: 左连接空间查询

**业务场景：** 每个区域的行程统计（包括无行程的区域）

**测试的空间特性：**
- LEFT JOIN 语义
- 处理 NULL 值
- 外连接后的聚合

**SQL 查询:**

```sql
SELECT
    z.z_zonekey,
    z.z_name AS pickup_zone,
    AVG(t.t_dropofftime - t.t_pickuptime) AS avg_duration,
    AVG(t.t_distance) AS avg_distance,
    COUNT(t.t_tripkey) AS num_trips
FROM zone z
LEFT JOIN trip t
    ON ST_Within(ST_GeomFromWKB(t.t_pickuploc), ST_GeomFromWKB(z.z_boundary))
GROUP BY z.z_zonekey, z.z_name
ORDER BY avg_duration DESC NULLS LAST, z.z_zonekey ASC
```

**性能考量：**
- LEFT JOIN 比 INNER JOIN 更难优化
- NULL 处理的开销

---

### Q11: 跨区域行程统计

**业务场景：** 统计上下车在不同区域的行程数量

**测试的空间特性：**
- 多次空间连接（pickup zone + dropoff zone）
- 复杂的 JOIN 条件

**SQL 查询:**

```sql
SELECT COUNT(*) AS cross_zone_trip_count
FROM trip t
JOIN zone pickup_zone
    ON ST_Within(ST_GeomFromWKB(t.t_pickuploc),
                 ST_GeomFromWKB(pickup_zone.z_boundary))
JOIN zone dropoff_zone
    ON ST_Within(ST_GeomFromWKB(t.t_dropoffloc),
                 ST_GeomFromWKB(dropoff_zone.z_boundary))
WHERE pickup_zone.z_zonekey != dropoff_zone.z_zonekey
```

**性能考量：**
- 两次空间连接的执行顺序
- WHERE 条件的下推优化

---

### Q12: K 近邻连接 (KNN)

**业务场景：** 为每个行程上车点查找最近的 5 栋建筑物

**测试的空间特性：**
- KNN 查询
- 专用的 KNN 算法实现
- 大规模的最近邻查询

**SQL 查询 (SedonaDB):**

```sql
WITH trip_with_geom AS (
    SELECT t_tripkey, t_pickuploc, ST_GeomFromWKB(t_pickuploc) as pickup_geom
    FROM trip
),
building_with_geom AS (
    SELECT b_buildingkey, b_name, b_boundary, ST_GeomFromWKB(b_boundary) as boundary_geom
    FROM building
)
SELECT
    t.t_tripkey,
    t.t_pickuploc,
    b.b_buildingkey,
    b.b_name AS building_name,
    ST_Distance(t.pickup_geom, b.boundary_geom) AS distance_to_building
FROM trip_with_geom t
JOIN building_with_geom b
    ON ST_KNN(t.pickup_geom, b.boundary_geom, 5, FALSE)
ORDER BY distance_to_building ASC, b.b_buildingkey ASC
```

**Dialect 差异：**

| 引擎 | KNN 实现方式 |
|------|-------------|
| SedonaDB | `ST_KNN(geom1, geom2, k, use_spheroid)` 函数 |
| DuckDB | `CROSS JOIN LATERAL` + 子查询排序 |
| Databricks | `ROW_NUMBER()` 窗口函数 + 交叉连接 |
| GeoPandas | 嵌套循环 + `lexsort` |

**性能考量：**
- 真正的 KNN 算法 (如 SedonaDB) vs 暴力方法
- 对于大数据集，KNN 索引（如 KD-tree）至关重要

---

## 多引擎支持

SpatialBench 通过面向对象设计支持多个空间数据库引擎，主要差异在 SQL dialect 和函数签名。

### 架构设计

```python
class SpatialBenchBenchmark:
    """基类，包含 SedonaSpark dialect 的所有查询"""

    def queries(self) -> dict[str, str]:
        """自动收集所有 q1-q12 方法"""
        # 通过反射机制查找所有 q\d+ 方法

    def dialect(self) -> str:
        return "SedonaSpark"

    @staticmethod
    def q1() -> str:
        # 查询实现

class DatabricksSpatialBenchBenchmark(SpatialBenchBenchmark):
    """Databricks 特定实现，只覆盖不同的查询"""

    def dialect(self) -> str:
        return "Databricks"

    @staticmethod
    def q5() -> str:
        # Databricks 使用 ST_Union_Agg 而非 ST_Collect

    @staticmethod
    def q7() -> str:
        # Databricks 的 ST_MakeLine 需要数组参数
```

### 引擎对比

| 特性 | SedonaDB | DuckDB | Databricks | GeoPandas |
|------|----------|--------|------------|-----------|
| **查询语言** | SQL | SQL | SQL | Python |
| **空间索引** | 是 | 是 | 是 | 部分 |
| **KNN 原生支持** | 是 (ST_KNN) | 否 | 否 | 否 |
| **ST_Collect** | 聚合函数 | 需 ARRAY_AGG | 使用 ST_Union_Agg | 使用 MultiPoint |
| **ST_MakeLine** | 可变参数 | 可变参数 | 需要数组 | LineString([...]) |
| **并行计算** | 是 | 是 | 是 | 否（单线程） |
| **查询优化器** | 是 | 是 | 是 | 否 |

### 关键差异点

#### 1. ST_Collect 函数

**SedonaSpark:**
```sql
ST_Collect(ARRAY_AGG(ST_GeomFromWKB(t.t_dropoffloc)))
```

**SedonaDB:**
```sql
ST_Collect(ST_GeomFromWKB(t.t_dropoffloc))
-- ST_Collect 本身就是聚合函数
```

**Databricks:**
```sql
ST_Union_Agg(ST_GeomFromWKB(t.t_dropoffloc))
-- 使用 Union 替代 Collect，语义相同但性能可能不同
```

#### 2. KNN 查询

**SedonaDB (原生 KNN):**
```sql
FROM trip t JOIN building b
ON ST_KNN(t.pickup_geom, b.boundary_geom, 5, FALSE)
```

**DuckDB (CROSS JOIN LATERAL):**
```sql
FROM trip t
CROSS JOIN LATERAL (
    SELECT b.b_buildingkey, ...
    FROM building b
    ORDER BY ST_Distance(ST_GeomFromWKB(t.t_pickuploc),
                         ST_GeomFromWKB(b.b_boundary))
    LIMIT 5
) AS nb
```

**Databricks (窗口函数):**
```sql
SELECT * FROM (
    SELECT
        t.t_tripkey,
        b.b_buildingkey,
        ST_Distance(...) AS dist,
        ROW_NUMBER() OVER (
            PARTITION BY t.t_tripkey
            ORDER BY ST_Distance(...) ASC
        ) AS rn
    FROM trip t JOIN building b
) WHERE rn <= 5
```

---

## 运行指南

### 完整工作流程

#### 步骤 1: 环境准备

```bash
# 克隆项目
git clone https://github.com/apache/sedona-spatialbench.git
cd sedona-spatialbench

# 安装依赖（Python）
pip install -r docs/requirements.txt

# 安装数据生成工具
cargo install --path ./spatialbench-cli
```

#### 步骤 2: 生成测试数据

```bash
# 生成 SF1 数据集（约 600 万行程）
spatialbench-cli --scale-factor 1 --format parquet --output-dir sf1-parquet

# 或者生成 SF10 数据集（约 6000 万行程）
spatialbench-cli -s 10 --format parquet --output-dir sf10-parquet --parts 4
```

#### 步骤 3: 运行查询

##### A. 使用 SedonaDB

```python
import sedona.db

# 连接数据库
sd = sedona.db.connect()

# 加载数据
sd.read_parquet("sf1-parquet/trip.parquet").to_view("trip")
sd.read_parquet("sf1-parquet/building.parquet").to_view("building")
sd.read_parquet("sf1-parquet/zone.parquet").to_view("zone")
sd.read_parquet("sf1-parquet/customer.parquet").to_view("customer")
sd.read_parquet("sf1-parquet/driver.parquet").to_view("driver")
sd.read_parquet("sf1-parquet/vehicle.parquet").to_view("vehicle")

# 运行查询（例如 Q1）
result = sd.sql("""
    SELECT
        t.t_tripkey,
        ST_X(ST_GeomFromWKB(t.t_pickuploc)) AS pickup_lon,
        ST_Y(ST_GeomFromWKB(t.t_pickuploc)) AS pickup_lat,
        t.t_pickuptime,
        ST_Distance(ST_GeomFromWKB(t.t_pickuploc),
                    ST_GeomFromText('POINT (-111.7610 34.8697)')) AS distance_to_center
    FROM trip t
    WHERE ST_DWithin(ST_GeomFromWKB(t.t_pickuploc),
                     ST_GeomFromText('POINT (-111.7610 34.8697)'),
                     0.45)
    ORDER BY distance_to_center ASC, t.t_tripkey ASC
""")

# 显示结果
result.show()

# 或获取执行时间
import time
start = time.time()
result = sd.sql("...")
elapsed = time.time() - start
print(f"Query time: {elapsed:.2f}s")
```

##### B. 使用 DuckDB

```python
import duckdb

# 创建连接并安装空间扩展
con = duckdb.connect()
con.execute("INSTALL spatial")
con.execute("LOAD spatial")

# 创建表
con.execute("""
    CREATE TABLE trip AS
    SELECT * FROM read_parquet('sf1-parquet/trip.parquet')
""")
# ... 创建其他表

# 运行查询
result = con.execute("""
    -- DuckDB 查询（使用 print_queries.py 生成）
    SELECT ...
""").fetchall()
```

##### C. 使用 GeoPandas

```python
from geopandas import q1, q2, q3  # 导入查询函数

# 配置数据路径
data_paths = {
    "trip": "sf1-parquet/trip.parquet",
    "building": "sf1-parquet/building.parquet",
    "zone": "sf1-parquet/zone.parquet",
    "customer": "sf1-parquet/customer.parquet",
    "driver": "sf1-parquet/driver.parquet",
    "vehicle": "sf1-parquet/vehicle.parquet"
}

# 运行查询
import time

start = time.time()
result = q1(data_paths)
elapsed = time.time() - start

print(f"Query time: {elapsed:.2f}s")
print(result.head())
```

#### 步骤 4: 打印特定 Dialect 的查询

```bash
# 打印 SedonaDB 查询
./print_queries.py SedonaDB

# 打印 DuckDB 查询
./print_queries.py DuckDB

# 打印 Databricks 查询
./print_queries.py Databricks
```

### 性能测试最佳实践

#### 1. 预热 (Warm-up)

```python
# 首次运行可能包含数据加载时间，应预热
for _ in range(3):
    sd.sql("SELECT COUNT(*) FROM trip").fetchall()

# 然后进行实际测量
times = []
for i in range(5):
    start = time.time()
    result = sd.sql("...")
    times.append(time.time() - start)

avg_time = sum(times) / len(times)
```

#### 2. 内存配置

```python
# DuckDB 内存限制
con = duckdb.connect()
con.execute("SET memory_limit='16GB'")
con.execute("SET threads=8")
```

#### 3. 结果验证

```python
# 比较不同引擎的结果
result_sedonadb = run_query_sedonadb(q1)
result_duckdb = run_query_duckdb(q1)

# 验证行数一致
assert len(result_sedonadb) == len(result_duckdb)

# 验证关键列的值（考虑浮点数精度）
import numpy as np
np.testing.assert_allclose(
    result_sedonadb['distance_to_center'],
    result_duckdb['distance_to_center'],
    rtol=1e-5
)
```

---

## 性能评估方法

### 评估维度

SpatialBench 性能评估应包含以下维度：

#### 1. 查询执行时间

```
执行时间 = 数据加载时间 + 查询执行时间 + 结果物化时间
```

**应报告的指标：**
- **冷启动时间** (Cold Run): 首次执行，包含缓存预热
- **热启动时间** (Warm Run): 多次执行的平均值
- **中位数** (Median): 减少离群值影响
- **第 95 百分位** (95th Percentile): 评估尾延迟

#### 2. 资源消耗

- **CPU 使用率**
- **内存峰值**
- **磁盘 I/O**
- **网络流量**（分布式系统）

#### 3. 可扩展性

- **Scale Factor 扩展性**: SF1 vs SF10 vs SF100 的性能变化
- **并行度扩展性**: 单核 vs 多核的性能提升

### 硬件规格要求

根据 `docs/overview-methodology.md`，基准测试应明确报告：

```yaml
硬件:
  云平台: AWS / Azure / GCP / 本地
  实例类型: 例如 AWS m7i.2xlarge
  CPU: 8 vCPUs (Intel Xeon)
  内存: 32 GB
  存储: SSD, 500 GB
  网络: 10 Gbps

软件:
  操作系统: Ubuntu 22.04
  数据库版本: SedonaDB 0.1.0 / DuckDB 1.4.0
  Python: 3.11
  GeoPandas: 1.1.1

配置:
  SedonaDB: 默认配置 / 已调优（详细说明）
  DuckDB: memory_limit=16GB, threads=8
```

### 公平性原则

1. **默认配置优先**: 首先报告默认配置的性能
2. **调优透明化**: 如果进行调优，完整披露所有配置变更
3. **相同硬件**: 比较不同引擎时使用相同硬件
4. **可重现性**: 提供完整的复现步骤和代码

### 示例报告

```markdown
## 单节点性能测试结果 (SF1)

**硬件:** AWS m7i.2xlarge (8 vCPUs, 32GB RAM)

**引擎版本:**
- SedonaDB: 0.1.0
- DuckDB: 1.4.0
- GeoPandas: 1.1.1

**结果 (秒, 中位数, 5次运行):**

| Query | SedonaDB | DuckDB | GeoPandas |
|-------|----------|--------|-----------|
| Q1    | 0.23     | 0.18   | 2.45      |
| Q2    | 0.15     | 0.12   | 1.87      |
| Q3    | 0.34     | 0.29   | 3.21      |
| ...   | ...      | ...    | ...       |
| Q12   | 1.45     | 8.32   | 125.67    |

**关键发现:**
- SedonaDB 在 KNN 查询 (Q12) 上显著优于其他引擎
- DuckDB 在简单空间过滤 (Q1, Q2) 上表现最佳
- GeoPandas 受限于单线程，性能较弱
```

---

## 数据流图

```
┌─────────────────────────────────────────────────────────────┐
│  spatialbench-config.yml                                    │
│  (数据生成配置)                                              │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│  spatialbench-cli                                           │
│  (Rust CLI 工具)                                            │
│  - 读取配置                                                 │
│  - 生成 Hierarchical Thomas 点分布                          │
│  - 创建几何对象 (Point/Polygon)                             │
│  - 序列化为 Parquet                                         │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│  Parquet 文件                                               │
│  - trip.parquet                                             │
│  - building.parquet                                         │
│  - zone.parquet                                             │
│  - customer.parquet                                         │
│  - driver.parquet                                           │
│  - vehicle.parquet                                          │
└──────────────────┬──────────────────────────────────────────┘
                   │
       ┌───────────┴───────────┬───────────────┬──────────────┐
       │                       │               │              │
       ▼                       ▼               ▼              ▼
┌─────────────┐    ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  SedonaDB   │    │   DuckDB    │  │ Databricks  │  │ GeoPandas   │
├─────────────┤    ├─────────────┤  ├─────────────┤  ├─────────────┤
│ print_      │    │ print_      │  │ print_      │  │ geopandas.  │
│ queries.py  │    │ queries.py  │  │ queries.py  │  │ py          │
│ (SedonaDB)  │    │ (DuckDB)    │  │(Databricks) │  │ (q1-q12)    │
└─────────────┘    └─────────────┘  └─────────────┘  └─────────────┘
       │                       │               │              │
       └───────────┬───────────┴───────────────┴──────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│  性能测试结果                                               │
│  - 执行时间                                                 │
│  - 资源消耗                                                 │
│  - 结果验证                                                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 常见问题 (FAQ)

### Q: 为什么选择 Hierarchical Thomas 点过程？

A: Hierarchical Thomas 点过程能够生成具有真实聚类特性的空间数据，比完全随机分布更接近真实世界场景（如城市中的出租车行程倾向于集中在热门区域）。

### Q: Scale Factor 如何影响数据量？

A: Scale Factor 线性影响数据量。SF=1 约 600 万行程，SF=10 约 6000 万行程。具体公式：

```
行程数 = cities × sub_mean × SF × Pareto 权重
      ≈ 60000 × 15 × SF × (加权因子)
      ≈ 6,000,000 × SF
```

### Q: 为什么 GeoPandas 性能较差？

A: GeoPandas 的主要限制：
1. 单线程执行（无法利用多核）
2. 缺乏查询优化器（无法重排操作）
3. 缺乏空间索引优化（部分操作）
4. Q12 使用嵌套循环，复杂度 O(n×m)

### Q: 如何添加新的数据库引擎？

A: 步骤如下：

1. 在 `print_queries.py` 中创建新的子类：

```python
class NewEngineBenchmark(SpatialBenchBenchmark):
    def dialect(self) -> str:
        return "NewEngine"

    # 只覆盖不同的查询
    @staticmethod
    def q5() -> str:
        # NewEngine 特定的 SQL
```

2. 在 `main()` 函数中注册：

```python
query_classes = {
    # ...
    "NewEngine": NewEngineBenchmark,
}
```

3. 添加文档和测试结果

### Q: 如何验证查询结果的正确性？

A: 参考方法：

1. **确定性排序**: 所有查询都包含确定性排序（如 `ORDER BY xxx ASC, t.t_tripkey ASC`）
2. **跨引擎比对**: 比较不同引擎的结果，行数和关键列应一致
3. **单元测试**: 使用小规模数据集验证查询逻辑

示例代码：

```python
# 比较两个结果
import pandas as pd
import numpy as np

result1 = run_query_engine1(q1)
result2 = run_query_engine2(q1)

# 验证行数
assert len(result1) == len(result2), "行数不一致"

# 验证排序后的 tripkey
assert list(result1['t_tripkey']) == list(result2['t_tripkey']), "tripkey 不一致"

# 验证浮点数列（允许小误差）
np.testing.assert_allclose(
    result1['distance_to_center'],
    result2['distance_to_center'],
    rtol=1e-5,
    atol=1e-8
)
```

---

## 技术总结

### 关键设计决策

1. **合成数据 vs 真实数据**
   - **选择**: 合成数据（Hierarchical Thomas 点过程）
   - **原因**: 确定性、可扩展性、无隐私问题、可控分布特性

2. **查询设计原则**
   - 覆盖主要空间操作类型
   - 包含常见和复杂查询
   - 确定性排序保证可重现性
   - 基于真实业务场景

3. **多引擎支持策略**
   - 面向对象设计，最小化重复代码
   - 只覆盖有差异的查询
   - 透明化 dialect 差异

### 性能优化技术

不同引擎在 SpatialBench 中的优化技术：

| 技术 | SedonaDB | DuckDB | GeoPandas |
|------|----------|--------|-----------|
| 空间索引 | R-tree | R-tree | 部分 (STRtree) |
| 向量化执行 | 是 | 是 | 部分 |
| 查询优化器 | 是 | 是 | 否 |
| 谓词下推 | 是 | 是 | 否 |
| 列式存储 | 是 | 是 | 否 (行式 DataFrame) |
| 并行执行 | 是 | 是 | 否 |
| KNN 优化 | 专用算法 | 无 | 嵌套循环 |

### 未来扩展方向

根据 `docs/overview-methodology.md`，未来可能的扩展包括：

1. **栅格数据支持**
   - 添加栅格数据集
   - 栅格查询（如地形分析）
   - 矢量-栅格混合查询

2. **更多引擎支持**
   - PostGIS
   - Google BigQuery GIS
   - Snowflake 空间功能

3. **分布式基准测试**
   - Spark + Sedona
   - Presto/Trino
   - Flink GIS

4. **更复杂的查询**
   - 时空查询（时间+空间）
   - 轨迹分析
   - 路网分析

---

## 参考资源

### 官方文档
- [SpatialBench GitHub](https://github.com/apache/sedona-spatialbench)
- [Apache Sedona](https://sedona.apache.org/)
- [DuckDB Spatial Extension](https://duckdb.org/docs/extensions/spatial)

### 相关论文
- Hierarchical Thomas Point Process (空间统计学)
- R-tree: A Dynamic Index Structure (空间索引)
- Spatial Join Processing (空间连接优化)

### 社区
- [Apache Sedona Discord](https://discord.gg/9A3k5dEBsY)
- [GitHub Discussions](https://github.com/apache/sedona/discussions)

---

## 附录

### A. 完整数据模式

```sql
-- trip 表
CREATE TABLE trip (
    t_tripkey BIGINT PRIMARY KEY,
    t_pickuploc BLOB,              -- WKB 格式的 Point
    t_dropoffloc BLOB,             -- WKB 格式的 Point
    t_pickuptime TIMESTAMP,
    t_dropofftime TIMESTAMP,
    t_distance DOUBLE,             -- 米
    t_fare DOUBLE,
    t_tip DOUBLE,
    t_totalamount DOUBLE,
    t_custkey BIGINT,
    t_driverkey BIGINT,
    t_vehiclekey BIGINT
);

-- building 表
CREATE TABLE building (
    b_buildingkey BIGINT PRIMARY KEY,
    b_name VARCHAR,
    b_boundary BLOB                -- WKB 格式的 Polygon
);

-- zone 表
CREATE TABLE zone (
    z_zonekey BIGINT PRIMARY KEY,
    z_name VARCHAR,
    z_boundary BLOB                -- WKB 格式的 Polygon
);

-- customer 表
CREATE TABLE customer (
    c_custkey BIGINT PRIMARY KEY,
    c_name VARCHAR,
    c_email VARCHAR,
    c_phone VARCHAR
);

-- driver 表
CREATE TABLE driver (
    d_driverkey BIGINT PRIMARY KEY,
    d_name VARCHAR,
    d_license VARCHAR
);

-- vehicle 表
CREATE TABLE vehicle (
    v_vehiclekey BIGINT PRIMARY KEY,
    v_model VARCHAR,
    v_year INT,
    v_plate VARCHAR
);
```

### B. 空间函数速查表

| 函数 | 描述 | 示例 |
|------|------|------|
| `ST_GeomFromWKB(wkb)` | 从 WKB 二进制创建几何对象 | `ST_GeomFromWKB(t.t_pickuploc)` |
| `ST_GeomFromText(wkt)` | 从 WKT 文本创建几何对象 | `ST_GeomFromText('POINT(-111.76 34.87)')` |
| `ST_X(point)` | 提取点的 X 坐标（经度） | `ST_X(ST_GeomFromWKB(t.t_pickuploc))` |
| `ST_Y(point)` | 提取点的 Y 坐标（纬度） | `ST_Y(ST_GeomFromWKB(t.t_pickuploc))` |
| `ST_Distance(g1, g2)` | 计算两个几何对象的距离 | `ST_Distance(pickup, center)` |
| `ST_DWithin(g1, g2, dist)` | 判断距离是否在阈值内 | `ST_DWithin(pickup, center, 0.45)` |
| `ST_Intersects(g1, g2)` | 判断两个几何对象是否相交 | `ST_Intersects(point, polygon)` |
| `ST_Within(g1, g2)` | 判断 g1 是否在 g2 内部 | `ST_Within(pickup, zone_boundary)` |
| `ST_Contains(g1, g2)` | 判断 g1 是否包含 g2 | `ST_Contains(bbox, zone_boundary)` |
| `ST_Area(geom)` | 计算多边形面积 | `ST_Area(polygon)` |
| `ST_Length(geom)` | 计算线段长度 | `ST_Length(line)` |
| `ST_MakeLine(p1, p2)` | 从两个点创建线段 | `ST_MakeLine(pickup, dropoff)` |
| `ST_ConvexHull(geom)` | 计算凸包 | `ST_ConvexHull(multipoint)` |
| `ST_Intersection(g1, g2)` | 计算交集 | `ST_Intersection(poly1, poly2)` |
| `ST_Collect(geoms)` | 聚合几何对象为集合 | `ST_Collect(points)` |
| `ST_KNN(g1, g2, k, bool)` | K 近邻连接 | `ST_KNN(pickup, building, 5, FALSE)` |

### C. 调试技巧

#### 1. 验证空间数据有效性

```sql
-- 检查是否有无效几何对象
SELECT COUNT(*)
FROM trip
WHERE ST_IsValid(ST_GeomFromWKB(t_pickuploc)) = FALSE;

-- 检查坐标范围
SELECT
    MIN(ST_X(ST_GeomFromWKB(t_pickuploc))) AS min_lon,
    MAX(ST_X(ST_GeomFromWKB(t_pickuploc))) AS max_lon,
    MIN(ST_Y(ST_GeomFromWKB(t_pickuploc))) AS min_lat,
    MAX(ST_Y(ST_GeomFromWKB(t_pickuploc))) AS max_lat
FROM trip;
```

#### 2. 性能分析

```sql
-- DuckDB: 查看查询计划
EXPLAIN SELECT ...;

-- 分析查询性能
PRAGMA enable_profiling;
SELECT ...;
PRAGMA profiling_output='profiling.json';
```

#### 3. 结果采样

```python
# 大数据集时先采样验证
sample = sd.sql("SELECT * FROM trip LIMIT 1000").to_pandas()
print(sample.describe())
```

---

**最后更新**: 2025-11-17
**文档版本**: 1.0
**作者**: SpatialBench 项目团队
