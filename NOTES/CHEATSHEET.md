
"# Full-Stack Developer — Last-Minute Cheat Sheet
_For TestGorilla assessment based on JD: HTML/CSS/JS, React, Node/Python, REST, SQL, Git, Docker basics_

---

## 1. HTML — Must Know

- **Semantic tags:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` — improve SEO & accessibility.
- **Block vs inline:** `<div>`, `<p>`, `<h1>` = block. `<span>`, `<a>`, `<img>` = inline.
- **Form inputs:** `type=\"email|password|number|date|checkbox|radio|file|hidden\"`.
- **`<label for=\"id\">`** links to `<input id=\"id\">` — critical for accessibility.
- **Attributes to remember:** `alt` (img), `placeholder`, `required`, `disabled`, `readonly`, `autocomplete`.
- **Meta viewport (responsive):** `<meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">`

---

## 2. CSS — Must Know

### Box Model

`content → padding → border → margin`
`box-sizing: border-box;` makes width include padding + border (recommended).

### Specificity (higher wins)

`inline (1000) > ID (100) > class/attr/pseudo (10) > element (1)`
`!important` overrides all — avoid using.

### Position

- `static` (default), `relative` (offset from itself), `absolute` (offset from nearest positioned ancestor), `fixed` (viewport), `sticky` (scroll-based).

### Flexbox (1D)

```css
.parent { display: flex; justify-content: center; align-items: center; gap: 1rem; flex-direction: row|column; flex-wrap: wrap; }
.child  { flex: 1; }  /* grow shrink basis */
```

- `justify-content`: main axis (row = horizontal)
- `align-items`: cross axis

### Grid (2D)

```css
.parent { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; }
```

### Units

- `px` fixed, `%` parent-based, `em` parent font-size, `rem` root font-size, `vh/vw` viewport.

### Media Query

```css
@media (max-width: 768px) { ... }
```

### Pseudo

- `:hover`, `:focus`, `:nth-child(2n)`, `::before`, `::after` (2 colons for pseudo-elements).

---

## 3. JavaScript — Must Know

### var / let / const

|           | Scope    | Reassign                | Hoisted         |
| --------- | -------- | ----------------------- | --------------- |
| `var`   | function | yes                     | yes (undefined) |
| `let`   | block    | yes                     | TDZ (error)     |
| `const` | block    | no (but object mutable) | TDZ             |

### == vs ===

- `==` coerces types (`1 == \"1\"` → true).
- `===` strict, no coercion. **Always prefer `===`.**

### Data Types

Primitives: `string, number, boolean, null, undefined, symbol, bigint`.
Reference: `object, array, function`.

### Truthy / Falsy

Falsy: `false, 0, \"\", null, undefined, NaN`. Everything else is truthy.

### Functions

```js
function f(){}                 // named
const f = function(){}         // expression
const f = () => {}             // arrow (no own `this`, no `arguments`)
```

### Array methods

- `map` → new array (same length)
- `filter` → new array (subset)
- `reduce(cb, initial)` → single value
- `find` → first matching element
- `some` / `every` → boolean
- `forEach` → no return
- `sort((a,b) => a-b)` — mutates original

### Spread / Rest

```js
const a = [1,2]; const b = [...a, 3];        // spread
function sum(...nums){ return nums.reduce((a,b)=>a+b, 0); } // rest
```

### Destructuring

```js
const {name, age} = user;
const [first, ...rest] = arr;
```

### Async — Event Loop Order

1. Synchronous code (call stack)
2. Microtasks (Promises, `queueMicrotask`)
3. Macrotasks (`setTimeout`, `setInterval`, I/O)

```js
console.log(1);
setTimeout(()=>console.log(2), 0);
Promise.resolve().then(()=>console.log(3));
console.log(4);
// Output: 1, 4, 3, 2
```

### Promises / async-await

```js
async function getData() {
  try {
    const res = await fetch(url);
    const data = await res.json();
    return data;
  } catch (err) { console.error(err); }
}
```

### Closure

Function remembers its outer scope even after outer function returns.

```js
function counter(){ let c=0; return () => ++c; }
const inc = counter(); inc(); inc(); // 2
```

### this

- Regular function: depends on caller.
- Arrow function: inherits from enclosing scope.
- `bind/call/apply` sets `this` explicitly.

---

## 4. React — Must Know

### JSX Rules

- Return single parent (use `<>...</>` fragment).
- `className` not `class`, `htmlFor` not `for`.
- Expressions in `{}`.

### Component

```jsx
function Button({ label, onClick }) {
  return <button onClick={onClick}>{label}</button>;
}
```

### Hooks

- **useState** — local state
  ```jsx
  const [count, setCount] = useState(0);
  setCount(c => c + 1);  // functional update (safe with stale state)
  ```
- **useEffect** — side effects
  ```jsx
  useEffect(() => {
    // runs after render
    return () => { /* cleanup */ };
  }, [dep]);   // [] = once on mount, no array = every render
  ```
- **useRef** — mutable value / DOM ref (no re-render on change).
- **useMemo(fn, deps)** — cache value.
- **useCallback(fn, deps)** — cache function.
- **useContext(Ctx)** — consume context.

### Rules of Hooks

- Only at top level (not inside if/loop).
- Only in React functions.

### Keys in Lists

Use stable unique IDs — **never array index** if list can reorder.

### Controlled Input

```jsx
<input value={name} onChange={e => setName(e.target.value)} />
```

### Props vs State

Props = passed in (immutable inside child). State = internal, mutable.

### Virtual DOM

React builds an in-memory tree, diffs it (reconciliation), and updates only changed real DOM nodes.

---

## 5. Node.js / Backend — Must Know

### Node basics

- Single-threaded, event-loop, non-blocking I/O.
- CommonJS: `require` / `module.exports`. ESM: `import` / `export`.

### Express minimal API

```js
const express = require('express');
const app = express();
app.use(express.json());

app.get('/api/users', (req, res) => res.json(users));
app.post('/api/users', (req, res) => { users.push(req.body); res.status(201).json(req.body); });
app.listen(3000);
```

### Middleware

Function `(req, res, next) => { ... next(); }`. Used for auth, logging, parsing.

### Error handling

```js
app.use((err, req, res, next) => res.status(500).json({ error: err.message }));
```

---

## 6. REST API — Must Know

### HTTP Methods

| Method | Use                     | Idempotent   | Safe |
| ------ | ----------------------- | ------------ | ---- |
| GET    | read                    | yes          | yes  |
| POST   | create                  | no           | no   |
| PUT    | replace entire resource | yes          | no   |
| PATCH  | partial update          | no (usually) | no   |
| DELETE | remove                  | yes          | no   |

### Status Codes

- **2xx success:** 200 OK, 201 Created, 204 No Content
- **3xx redirect:** 301 Moved, 304 Not Modified
- **4xx client:** 400 Bad Request, 401 Unauthorized (not logged in), 403 Forbidden (logged in, no permission), 404 Not Found, 409 Conflict, 422 Unprocessable
- **5xx server:** 500 Internal, 502 Bad Gateway, 503 Unavailable, 504 Timeout

### REST Principles

Stateless, client-server, cacheable, uniform interface, layered.

### URL design

- Nouns not verbs: `/api/users/123/orders` ✅ not `/getUserOrders` ❌
- Plural resources: `/users`, `/products`.

### Auth

- **JWT:** header.payload.signature — stateless, sent in `Authorization: Bearer <token>`.
- **Session cookie:** server stores session, browser sends cookie.

---

## 7. SQL — Must Know

### Basic query structure (execution order)

`FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

### JOINs

- **INNER JOIN** — rows in both.
- **LEFT JOIN** — all from left + matches (nulls for missing right).
- **RIGHT JOIN** — all from right.
- **FULL OUTER JOIN** — all rows either side.

### Aggregates

`COUNT(*), SUM(col), AVG(col), MIN(col), MAX(col)` — used with `GROUP BY`.

### WHERE vs HAVING

- `WHERE` filters rows before aggregation.
- `HAVING` filters groups after aggregation.

### Common patterns

**Top N per group (2nd highest salary per dept):**

```sql
SELECT department, salary FROM (
  SELECT department, salary,
         DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) rk
  FROM employees
) t WHERE rk = 2;
```

**Duplicate detection:**

```sql
SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;
```

**Self join (employee-manager):**

```sql
SELECT e.name, m.name AS manager
FROM employees e LEFT JOIN employees m ON e.manager_id = m.id;
```

### Index

Speeds SELECT, slows INSERT/UPDATE. Put on frequently searched/joined columns.

### Constraints

`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`.

### ACID

- **A**tomicity — all or nothing
- **C**onsistency — valid state → valid state
- **I**solation — concurrent txns don't interfere
- **D**urability — committed = permanent

---

## 8. MongoDB — Must Know

- Document (JSON-like) database. Collections → Documents.
- No schema enforced by default (schemaless).
- **Basic ops:**
  ```js
  db.users.find({ age: { $gt: 18 } });
  db.users.insertOne({ name: \"A\" });
  db.users.updateOne({ _id: 1 }, { $set: { age: 20 } });
  db.users.deleteOne({ _id: 1 });
  ```
- **Operators:** `$gt, $lt, $gte, $lte, $ne, $in, $nin, $and, $or, $set, $push, $pull, $inc`.
- **Aggregation:** `$match → $group → $sort → $project`.

---

## 9. Git — Must Know

```bash
git init
git clone <url>
git status
git add . / git add file
git commit -m \"msg\"
git push origin main
git pull
git branch feature-x
git checkout -b feature-x
git merge feature-x
git log --oneline
git stash / git stash pop
git reset --hard HEAD~1   # discard last commit (danger)
git revert <commit>       # safe undo (new commit)
```

### Merge vs Rebase

- **Merge** — creates merge commit, keeps history.
- **Rebase** — replays commits on top, linear history (don't rebase shared branches).

### Conflict

Edit files → `git add` → `git commit`.

---

## 10. Networking / Docker / K8s (Basic)

### Networking

- **HTTP** — port 80, **HTTPS** — port 443.
- **TCP** reliable (handshake), **UDP** fast, no guarantee.
- **DNS** — resolves domain → IP.
- **CORS** — server allows cross-origin requests via `Access-Control-Allow-Origin`.

### Docker

```bash
docker build -t myapp .
docker run -p 3000:3000 myapp
docker ps
docker exec -it <container> bash
docker-compose up
```

**Dockerfile essentials:** `FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `CMD`.

### Kubernetes

- **Pod** — smallest unit (1+ containers).
- **Deployment** — manages replicas.
- **Service** — stable network endpoint.
- **Ingress** — HTTP routing.
- **ConfigMap / Secret** — config / sensitive data.

---

## 11. Security Basics

- **SQL Injection** — use parameterized queries.
- **XSS** — sanitize user input, escape HTML.
- **CSRF** — CSRF tokens, SameSite cookies.
- **HTTPS** — always. Never send passwords over HTTP.
- **Password hashing** — bcrypt / argon2, never plaintext or MD5/SHA1.
- **JWT** — never store secrets in localStorage if XSS risk; use httpOnly cookies.

---

## 12. Common Coding Patterns (JS)

### Reverse string

```js
str.split(\"\").reverse().join(\"\");
```

### Palindrome

```js
s === s.split(\"\").reverse().join(\"\");
```

### FizzBuzz

```js
for (let i = 1; i <= 100; i++) {
  if (i % 15 === 0) console.log(\"FizzBuzz\");
  else if (i % 3 === 0) console.log(\"Fizz\");
  else if (i % 5 === 0) console.log(\"Buzz\");
  else console.log(i);
}
```

### Remove duplicates

```js
[...new Set(arr)];
```

### Count occurrences

```js
arr.reduce((acc, x) => (acc[x] = (acc[x]||0)+1, acc), {});
```

### Two-sum (hashmap)

```js
function twoSum(nums, target) {
  const map = {};
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (need in map) return [map[need], i];
    map[nums[i]] = i;
  }
}
```

### Debounce

```js
function debounce(fn, ms) {
  let t;
  return (...args) => { clearTimeout(t); t = setTimeout(() => fn(...args), ms); };
}
```

---

## 13. Big-O (know these)

| Structure/Op       | Time       |
| ------------------ | ---------- |
| Array access       | O(1)       |
| Array search       | O(n)       |
| Hashmap get/set    | O(1) avg   |
| Binary search      | O(log n)   |
| Sort (JS built-in) | O(n log n) |
| Nested loop        | O(n²)     |

---

## 14. HR / Behavioral — STAR Template

**S**ituation → **T**ask → **A**ction → **R**esult

**Prepare 4 stories:**

1. A technical challenge you solved
2. A time you worked in a team / handled conflict
3. A time you failed and what you learned
4. A time you learned a new tech quickly

**Common questions:**

- Tell me about yourself (60–90 sec: present → past → future)
- Why this company / role?
- Strengths / weaknesses (weakness = real + improvement action)
- Where do you see yourself in 5 years?
- Any questions for us? (**Always ask 2** — team structure, growth path, tech stack decisions)

---

## 15. Last 30 Minutes Before the Test

- [ ] Close ALL browser extensions (ad blockers, Grammarly, etc.)
- [ ] Close all other tabs / apps (Slack, Discord, WhatsApp)
- [ ] Stable internet + charged laptop
- [ ] Quiet room, good lighting
- [ ] Water bottle, no phone on desk
- [ ] Deep breath. You've prepared. Trust it.

---
