# Jest patterns — deep reference

Target: Jest 29, CommonJS transform mode (the overwhelmingly common setup, including
ts-jest/babel-jest). Read this when a SKILL.md rule needs justification or a mock/timer
behavior surprises you.

## 1. Mocking — the complete decision table

| You want | Use |
| --- | --- |
| A standalone fake function | `const f = jest.fn().mockReturnValue(1)` |
| Replace one method, restore later | `jest.spyOn(obj, "method").mockImplementation(...)` |
| Observe a method but keep behavior | `jest.spyOn(obj, "method")` (no mockImplementation) |
| Replace a whole module everywhere | `jest.mock("./mod")` (auto-mock: all exports become jest.fn()) |
| Replace a module with a shape | `jest.mock("./mod", () => ({ getUser: jest.fn() }))` |
| Keep most of a module, stub one export | `jest.mock("./mod", () => ({ ...jest.requireActual("./mod"), heavy: jest.fn() }))` |
| Typed access to a mocked import | `const m = jest.mocked(importedFn)` |
| A getter/setter | `jest.spyOn(obj, "prop", "get")` |
| A class | `jest.mock("./Cls")` then `Cls.mockImplementation(() => ({ run: jest.fn() }))` |

### Hoisting, precisely

`jest.mock("./mod", factory)` calls are moved by the transform **above all imports**. The
factory therefore runs before any test-file variable exists:

```js
// WRONG — throws: factory references out-of-scope variable
const fakeUser = { id: 1 };
jest.mock("./api", () => ({ getUser: () => fakeUser }));

// RIGHT — prefix exemption (variables starting with "mock" are allowed,
// but they must be initialized before the module is imported by the code under test)
const mockGetUser = jest.fn();
jest.mock("./api", () => ({ getUser: mockGetUser }));

// RIGHTEST — empty factory/auto-mock at top, configure per test
jest.mock("./api");
import { getUser } from "./api";
beforeEach(() => jest.mocked(getUser).mockResolvedValue({ id: 1 }));
```

The `mock` prefix exemption is a lint-level escape hatch, not magic: the variable is still
in TDZ if the factory executes during hoisted import evaluation — the per-test
configuration style avoids the whole class of bug.

### clear / reset / restore

| Call | mock.calls/results | implementation & return values | spyOn original |
| --- | --- | --- | --- |
| `mockClear` / `clearAllMocks` | wiped | kept | untouched |
| `mockReset` / `resetAllMocks` | wiped | **removed** | untouched |
| `mockRestore` / `restoreAllMocks` | wiped | removed | **restored** |

House config:

```js
// jest.config.js
module.exports = {
  clearMocks: true,      // hygiene between tests
  restoreMocks: true,    // spies go back to originals
};
```

With `restoreMocks`, re-create spies in `beforeEach`, not at module scope.

## 2. Async testing matrix

| Scenario | Canonical form |
| --- | --- |
| Resolves to value | `await expect(p).resolves.toEqual(v)` |
| Rejects with error | `await expect(p).rejects.toThrow(/timeout/)` |
| Sync function throws | `expect(() => f(bad)).toThrow(RangeError)` |
| Assert after awaiting | `const r = await f(); expect(r)...` |
| Callback-style API | wrap in a Promise, or `done` **only** for genuine callbacks — never both async and done |
| Ensure N assertions ran | `expect.assertions(N)` at the test top |

The vacuous-pass family, all of which **look** fine and assert nothing:

```js
it("fails to fail", () => {
  expect(p).resolves.toBe(1);          // not awaited → floats
  fn().then((r) => expect(r).toBe(1)); // test ends before then()
});
```

`eslint-plugin-jest`'s `valid-expect` + `no-conditional-expect` catch these; recommend
enabling them when reviewing a suite with this smell.

## 3. Timers

```js
beforeEach(() => jest.useFakeTimers());
afterEach(() => jest.useRealTimers());

it("debounces", () => {
  const cb = jest.fn();
  const run = debounce(cb, 200);
  run(); run(); run();
  jest.advanceTimersByTime(199);
  expect(cb).not.toHaveBeenCalled();
  jest.advanceTimersByTime(1);
  expect(cb).toHaveBeenCalledTimes(1);
});

it("retries with backoff", async () => {
  const p = retryWithBackoff(flaky);          // schedules timeouts internally
  await jest.advanceTimersByTimeAsync(3000);  // flushes timers AND microtasks
  await expect(p).resolves.toBe("ok");
});
```

- Async variants (`advanceTimersByTimeAsync`, `runAllTimersAsync`) exist because promise
  callbacks queued by a timer need microtask turns between timer ticks.
- `jest.setSystemTime(new Date("2026-01-01"))` for `Date.now()`-dependent code (fake
  timers must be active).
- `doNotFake: ["performance"]` style options when a library needs a real clock.
- Unrestored fake timers are a classic cross-test poison — hence the `afterEach`.

## 4. Matchers by semantics

| Matcher | Meaning | Trap |
| --- | --- | --- |
| `toBe` | `Object.is` identity | fails for equal objects — that's the point |
| `toEqual` | deep equality, ignores `undefined` props | `{a: undefined}` equals `{}` — can hide bugs |
| `toStrictEqual` | deep + undefined props + class identity | house default for objects |
| `toMatchObject` | subset match | great for API payloads; don't use as lazy toEqual |
| `toContainEqual` | deep membership in array | `toContain` is identity-based |
| `toHaveBeenCalledWith` | args deep-equal | combine with `expect.objectContaining` |
| `toBeCloseTo` | float comparison | never `toBe(0.3)` |
| asymmetric: `expect.any(Number)`, `expect.stringMatching`, `expect.objectContaining` | partial precision | compose inside calledWith/toEqual |

## 5. Snapshots, used sparingly

- Inline (`toMatchInlineSnapshot()`) for small serializable outputs — the snapshot lives in
  the test and gets reviewed like code.
- File snapshots only for genuinely stable, human-readable artifacts (CLI help text,
  generated config). If a snapshot churns on every PR, it's asserting noise — replace with
  targeted assertions.
- Never snapshot objects with dates/ids without property matchers:
  `toMatchSnapshot({ createdAt: expect.any(String) })`.

## 6. Setup files and structure

| Config key | Runs | Use for |
| --- | --- | --- |
| `globalSetup`/`globalTeardown` | once per run, separate context | containers, servers |
| `setupFiles` | per test file, before framework | env vars, polyfills |
| `setupFilesAfterEach`-style needs | — | (doesn't exist; use setupFilesAfterEnv hooks) |
| `setupFilesAfterEnv` | per file, after framework | `expect.extend`, global beforeEach, jest-dom |

- `describe` bodies run during *collection* — no side effects there; side effects belong in
  `beforeAll`/`beforeEach`.
- Hook order: outer `beforeEach` → inner `beforeEach` → test → inner `afterEach` → outer.
- One behavior per test; name as a sentence (`it("rejects expired tokens")`).

## 7. ESM caveat

Real ESM (`"type": "module"` without transform) changes the rules: `jest.mock` hoisting
doesn't apply; use `jest.unstable_mockModule` + dynamic `import()` after it, or refactor to
dependency injection. Most projects transpile to CJS for tests — check before porting mock
idioms.

## 8. Review checklist

1. `resolves`/`rejects` without `await` — fix first, they're invisible.
2. Mock factories capturing locals — restructure to per-test configuration.
3. `resetAllMocks` where `clearAllMocks` was meant (vanishing mockReturnValues).
4. `done` callbacks around promise code; `async (done) =>` is always wrong.
5. Fake timers without restoration; real `setTimeout` waits in tests.
6. Mega-snapshots; snapshots of objects with timestamps.
7. Assertions inside `catch` without `expect.assertions`.
8. Tests passing under `--runInBand` only (shared state between files' globals).
