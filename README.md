# W11D3 — Payment gateway

`main` holds the unmodified starter supplied by the instructor (also marked
by the `baseline` tag). All RB-01 work lives on `feature/rb01-expiration`.
To see the change against the untouched starting point, run `git diff baseline`.

## Recreate the activity

### 1. Clone the repository

```sh
git clone https://github.com/AleHdzB/TA_Project.git
cd TA_Project
git checkout feature/rb01-expiration
```

### 2. Configure and build

This machine does not have system Boost headers, so the activity used the
staged Boost headers shown below. Remove `-DCMAKE_CXX_FLAGS=...` when Boost is
installed system-wide.

```sh
cmake -S . -B build-test -DBUILD_TESTING=ON \
  -DCMAKE_CXX_FLAGS=-I/tmp/opencode/boost-pkg/usr/include
cmake --build build-test -j2
```

### 3. Run the tests

```sh
ctest --test-dir build-test --output-on-failure
./build-test/test_rb01_expiration
python3 tests/e2e_rb01_check.py
```

Expected results: CTest reports `100% tests passed`; the unit test reports
`RB-01 tests: 36 checks, 0 failures`; and the end-to-end check reports three
`PASS` lines followed by `E2E checks complete`.

#### What the tests check

The unit tests call the RB-01 expiration rule directly with fixed receipt
years, so the results do not depend on today's date. They check valid cards
before and during the expiration month (including its last day), leap-year
handling, and expired cards in the next month or year. They also check
malformed or missing DE13/DE14 values return format error (`DE39=30`), while
expired cards return `DE39=54`. Further cases verify requests without DE14,
responses, advice and reversal messages are exempt; other request MTIs remain
in scope regardless of processing code; and response MTIs are formed
correctly.

The end-to-end test runs the real gateway with synthetic ISO 8583 messages and
a local test authorizer. It verifies an expired authorization request receives
a local `0110` response with `DE39=54` and is not forwarded, then verifies an
advice message is exempt and still forwarded.

### 4. Run the gateway

Initialize its local database, then start the gateway:

```sh
python3 tools/init_database.py --db gateway.sqlite
ISO8583_DB_PATH="$PWD/gateway.sqlite" \
  ./build-test/gateway 127.0.0.1:8500 127.0.0.1:8501
```

The gateway listens for clients on `127.0.0.1:8500` and forwards applicable
traffic to the authorizer at `127.0.0.1:8501`. Start the classroom authorizer
at that address before testing forwarded transactions. The end-to-end test
checks the local RB-01 rejection without requiring an authorizer.
