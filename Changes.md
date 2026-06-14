# 📝 Change Log & Performance Metrics

This document records all backend and frontend optimizations performed during the End-to-End Optimization Sprint.

---

## 1. Backend: N+1 Query Fix

* **Baseline:** 401 database queries for a single request.
* **Fix:** Replaced multiple database calls with a single `prisma.mission.findMany()` query and a `count()` query executed using `Promise.all()`.
* **Result:** Reduced database queries from **401 to 2**, significantly decreasing database overhead and improving scalability.

---

## 2. Backend: Pagination

* **Baseline:** All 200 missions were returned in every API request.
* **Fix:** Added `page` and `limit` query parameters using Prisma's `skip` and `take`.
* **Result:** Only **20 missions** are returned per request along with pagination metadata (`total`, `page`, `totalPages`, `hasNextPage`, `hasPrevPage`).

---

## 3. Backend: Over-fetching Reduction

* **Baseline:** `findMany()` returned all columns, including unnecessary large fields.
* **Fix:** Used Prisma `select` to fetch only:

  * `id`
  * `name`
  * `rocket`
  * `launchDate`
* **Result:** Payload size reduced from **2,265,086 bytes** to approximately **1,873 bytes**, reducing bandwidth usage by over 99%.

---

## 4. Backend: Response Compression

* **Baseline:** API responses were sent without compression.
* **Fix:** Added Express compression middleware using:

```js
app.use(compression());
```

* **Result:** Responses are eligible for gzip compression, reducing network transfer overhead.

---

## 5. Frontend: Expensive Filtering Optimization

* **Baseline:** Filtering and sorting executed on every render, including an expensive computation loop.
* **Fix:** Wrapped the filtering logic inside `useMemo()` with dependencies on `missions` and `searchTerm`.
* **Result:** Expensive calculations now run only when necessary, improving UI responsiveness.

---

## 6. Frontend: Stable Style Object

* **Baseline:** Inline style objects were recreated on every render, causing unnecessary child re-renders.
* **Fix:** Moved the style object into a constant (`CARD_STYLE`).
* **Result:** Stable object references allow memoized components to avoid unnecessary updates.

---

## 7. Frontend: Incremental Rendering (Load More)

* **Baseline:** All mission cards were rendered initially, creating around 200 DOM nodes.
* **Fix:** Added `visibleCount` state and rendered only:

```jsx
filteredMissions.slice(0, visibleCount)
```

with a **Load More** button to reveal additional missions.

* **Result:** Initial render displays only **12 mission cards**, reducing DOM size and improving rendering performance.

---

## 8. Frontend: Optimized Data Fetching

* **Baseline:** `useEffect` executed after every render, causing repeated API requests.
* **Fix:** Added an empty dependency array (`[]`) and implemented `AbortController` to cancel pending requests.
* **Result:** Data is fetched only once when the component mounts, preventing redundant network requests.

---

## 9. Frontend: Stable Callback Function

* **Baseline:** `handleDelete` was recreated on every render.
* **Fix:** Wrapped `handleDelete` in `useCallback()` and used a functional state update:

```jsx
setMissions(prev => prev.filter(m => m.id !== id));
```

* **Result:** Stable callback references reduce unnecessary re-renders in child components.

---

# 📊 Performance Summary

| Metric             | Before           | After                     |
| ------------------ | ---------------- | ------------------------- |
| Database Queries   | 401              | 2                         |
| Items Returned     | 200              | 20                        |
| Payload Size       | 2,265,086 bytes  | 1,873 bytes               |
| Initial DOM Nodes  | 200              | 12                        |
| Data Fetching      | Every Render     | Once on Mount             |
| Filtering          | Every Render     | Memoized with `useMemo`   |
| Callback Reference | New Every Render | Stable with `useCallback` |
| Style Object       | New Every Render | Reused Constant           |

---

# 🚀 Overall Impact

The optimizations significantly improved both backend and frontend performance by reducing unnecessary database queries, minimizing payload size, implementing server-side pagination, memoizing expensive computations, preventing redundant renders, and reducing the number of DOM elements rendered initially. These changes make the application more efficient, scalable, and responsive while providing a better user experience.
