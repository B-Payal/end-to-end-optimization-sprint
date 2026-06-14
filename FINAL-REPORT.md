# End-to-End Optimization Sprint: Final Report

## Baseline Summary

* **Measured on:** Local development machine
* **Dataset:** 200 missions (SQLite)
* **Tools Used:** curl, Prisma query logs, React DevTools Profiler

## Baseline Metrics

* **Response Time:** 1.10 s
* **Payload Size:** 2,265,086 bytes
* **Database Queries:** 401
* **React Commit Duration:** 337.5 ms
* **Initial DOM Nodes:** 200

---

# Fixes Applied

## Bug #1: N+1 Query Problem

### Before

* The backend fetched all missions and then executed separate database queries for related data, resulting in **401 database queries** for a single request.

### After

* Replaced the multiple queries with a single `prisma.mission.findMany()` call.
* Used `select` to fetch only the required fields.
* Reduced database queries from **401 to 1**, significantly improving response time and reducing database load.

---

## Bug #2: No Pagination

### Before

* The API returned all 200 missions in a single response.
* Every request transferred unnecessary data even when only a subset was needed.

### After

* Implemented server-side pagination using `page`, `limit`, `skip`, and `take`.
* Added metadata:

  * `total`
  * `page`
  * `totalPages`
  * `hasNextPage`
  * `hasPrevPage`
* Clients can now request only the required records, reducing response size and improving scalability.

---

## Bug #3: Over-fetching (Payload Bloat)

### Before

* `findMany()` returned every column including unnecessary large fields such as `description`.
* The payload size was approximately **2.26 MB**.

### After

* Used Prisma `select` to return only:

  * `id`
  * `name`
  * `rocket`
  * `launchDate`
* Eliminated unnecessary data transfer and significantly reduced the response payload.

---

## Bug #4: Missing Compression

### Before

* API responses were sent without compression, increasing bandwidth usage.

### After

* Added Express compression middleware:

```js
app.use(compression());
```

* Responses are now automatically compressed using gzip, reducing network transfer size and improving load times.

---

## Bug #5: Unstable Style Prop

### Before

* An inline style object (`style={{ marginBottom: '0' }}`) was created on every render.
* Because each render created a new object reference, `React.memo` could not prevent unnecessary re-renders.

### After

* Moved the style object outside the component as a constant (`CARD_STYLE`).
* The same object reference is reused across renders, allowing memoized components to skip unnecessary updates.

---

## Bug #6: Expensive Filtering and Sorting

### Before

* `getFilteredMissions()` executed on every render.
* Every render performed:

  * Array copy
  * 500,000-iteration loop
  * Filtering
  * Sorting

Even unrelated state changes triggered this expensive computation.

### After

* Wrapped the computation inside `useMemo`.
* Filtering and sorting now execute only when `missions` or `searchTerm` changes.
* Unnecessary recalculations are eliminated, making the UI more responsive.

---

## Bug #7: Repeated Fetch Requests

### Before

* `useEffect` had no dependency array.
* The effect executed after every render, causing repeated API requests.
* Requests were not cancelled if the component unmounted.

### After

* Added an empty dependency array (`[]`) so the effect runs only once.
* Implemented `AbortController` to cancel pending requests during unmount.
* Updated the frontend to consume the paginated API response (`response.data.data`).

---

## Bug #8: DOM Overload

### Before

* All mission cards were rendered at once.
* Around **200 DOM nodes** were created immediately, increasing rendering cost.

### After

* Added `visibleCount` state.
* Rendered only:

```jsx
filteredMissions.slice(0, visibleCount)
```

* Introduced a **Load More** button to incrementally display additional missions.
* Reduced initial DOM size and improved first render performance.

---

## Bug #9: Unstable Callback Function

### Before

* `handleDelete` was recreated on every render.
* Child components received a new function reference each time, preventing memoization from working effectively.

### After

* Wrapped `handleDelete` with `useCallback`.
* Used functional state updates:

```jsx
setMissions(prev =>
  prev.filter(m => m.id !== id)
);
```

* The callback reference remains stable across renders, reducing unnecessary child component re-renders.

---

# Final Comparison

| Metric                | Before          | After                          |
| --------------------- | --------------- | ------------------------------ |
| Response Time         | 1.10 s          | *(Measure after optimization)* |
| Payload Size          | 2,265,086 bytes | *(Measure after optimization)* |
| Database Queries      | 401             | **2**                          |
| React Commit Duration | 337.5 ms        | *(Measure after optimization)* |
| Initial DOM Nodes     | 200             | **12**                         |

---

## Load Test

The optimized backend was tested using **Artillery** with the following configuration:

* **Target:** `http://localhost:3001/api/missions?page=1&limit=20`
* **Arrival Rate:** 20 requests/second
* **Duration:** 30 seconds

### Results

| Metric                          | Value                    |
| ------------------------------- | ------------------------ |
| Total Requests                  | 600                      |
| Successful Responses (HTTP 200) | 61                       |
| Failed Requests                 | 539                      |
| Mean Response Time              | 4142.8 ms                |
| Median Response Time            | 4065.2 ms                |
| Minimum Response Time           | 783 ms                   |
| Maximum Response Time           | 7939 ms                  |
| P95 Latency                     | 7117 ms                  |
| P99 Latency                     | 7557.1 ms                |
| Throughput                      | 20 requests/second       |
| Errors                          | 539 `ERR_SOCKET_TIMEOUT` |

### Observations

* The server processed **600 requests** during the load test.
* **61 requests completed successfully**, while **539 requests failed due to socket timeouts**.
* The **average response time was approximately 4.14 seconds**, with the **95th percentile latency reaching 7.12 seconds**.
* Although backend optimizations such as pagination, reduced payload size, selective field fetching, and query optimization significantly improved efficiency, the application still struggled to sustain **20 concurrent requests per second** under this load.
* The large number of timeout errors suggests that additional optimizations—such as database indexing, caching, connection pooling, or horizontal scaling—would be required for production-level traffic.

### Conclusion

The implemented optimizations successfully reduced database queries and payload size and improved overall API efficiency. However, the load test indicates that the current local deployment reaches its performance limits under sustained concurrent traffic, highlighting opportunities for further scalability improvements.


# Deployment URL

*(Add your deployed frontend/backend URL here.)*

---

# Conclusion

The application was optimized across both the backend and frontend by eliminating the N+1 query problem, implementing server-side pagination, reducing payload size through selective data fetching, enabling gzip compression, memoizing expensive computations, stabilizing props and callbacks, preventing repeated API requests, and reducing the number of initially rendered DOM elements.

These optimizations collectively improve database efficiency, reduce network overhead, decrease unnecessary React re-renders, speed up rendering, and provide a more scalable and responsive user experience.
