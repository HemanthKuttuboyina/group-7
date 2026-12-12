# TP 3 — Student Team Report: TDD Relay & CampusPay

**Course:** Engineering Tools — Session 3 (CM3)  
**Institution:** EPITA — School of Engineering and Computer Science  
**Instructor:** Ismail Lachheb  

---

## 👥 Team Information

| Role | Student Full Name | EPITA Login | GitHub Username | Assigned Lead Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **Student A** | HEMANTH KUTTUBOYINA | hemanth.kuttuboyina@epita.fr | @HemanthKuttuboyina | Cycle 1 Tests (RED) & Cycle 3 Logic (GREEN) |
| **Student B** | SAI LIKITH | sai-likith.chirukoti@epita.fr | @chirukotisailikith | Cycle 2 Tests (RED) & Cycle 1 Logic (GREEN) |
| **Student C** | SATHIRAJU GOLLAPALLI | sathi-raju.gollapalli@epita.fr | @sathirajugollapalli980 | Cycle 3 Tests (RED) & Cycle 2 Logic (GREEN) |

- **Team / Group ID:** DSA GROUP 7
- **Team GitHub Repository:** https://github.com/HemanthKuttuboyina/group-7.git.

---

## Part 1: Scaffolding, PyTest Setup & Fixture Architecture

### 1. PyTest Fixture Lifecycle (`yield` vs `return`)
*Explain why your `empty_repo` fixture in `conftest.py` uses `yield` instead of a plain `return`. Describe what happens before the `yield`, during test execution, and after the `yield`:*

> **Answer:**
> `empty_repo` creates a new repository before each test and yields it to that test. The test can then use the repository, and after the test finishes PyTest resumes the fixture and calls `repo.clear()` to remove any wallets. Because cleanup is after `yield`, it still runs when a test fails, helping keep later tests isolated. A plain `return` would provide the repository but would not give the fixture a teardown step.

### 2. State Isolation & Flaky Tests
*Why is state isolation between tests critical? What would happen if `empty_repo` were scoped as `scope="session"` and tests mutated the same dictionary without cleanup?*

> **Answer:**
> Isolation makes each test independent: its result should not depend on which tests ran before it. With `scope="session"`, every test would share one repository instance. A test that adds or changes a wallet could leave that state behind, causing duplicate-account errors, unexpected balances, or failures that depend on test order. A fresh function-scoped repository, cleared during teardown, avoids that shared-state problem.

---

## Part 2: TDD Cycle 1 — Models, Validation & Parametrization

**Tests Lead (RED):** Student A  
**Logic Implementer (GREEN):** Student B  

### 1. Inventory of Tests Designed for Cycle 1

| Test Function Name | Targeted Function / Class | Assertion Type / Expected Behavior |
| :--- | :--- | :--- |
| `test_wallet_creation_valid` | `Wallet` | Valid attributes initialization |
| `test_wallet_creation_negative_balance_raises` | `Wallet` | `NegativeBalanceError` on negative balance |
| `test_wallet_creation_invalid_profile_raises` | `Wallet` | `InvalidProfileError` on an unknown profile |
| `test_calculate_discount_valid` | `calculate_discount` | Parametrized discount calculations |
| `test_calculate_discount_negative_amount_raises` | `calculate_discount` | `ValueError` on a negative amount |
| `test_calculate_discount_invalid_profile_raises` | `calculate_discount` | `InvalidProfileError` on unrecognized profile |

### 2. Parametrized Discount Matrix
*Paste the code snippet of your `@pytest.mark.parametrize` test:*

```python
@pytest.mark.parametrize(
    "amount_cents, profile, expected_discount",
    [
        (1000, "boursier", 200),
        (1555, "boursier", 311),
        (1000, "standard", 0),
        (0, "boursier", 0),
        (0, "standard", 0),
    ],
)
def test_calculate_discount_valid(amount_cents, profile, expected_discount):
    result = calculate_discount(amount_cents, profile)
    assert result == expected_discount
```

### 3. Git TDD Evidence
- **Tests (RED):** `63586f68345afd2894c7100c84b75572006aaaa9` — *Commit message: `student A`*
- **Logic (GREEN):** `1afe8478d96b08931246973662a394af912b5d1c` — *Commit message: `student b`*
- The local history shows the completed Cycle 1 tests in the first commit and their implementation in the later commit; it does not use the requested `test(cycle1): ...` / `feat(cycle1): ...` message format.

---

## Part 3: TDD Cycle 2 — In-Memory Store & Atomic Transfers

**Tests Lead (RED):** Student B  
**Logic Implementer (GREEN):** Student C  

### 1. Inventory of Tests Designed for Cycle 2

| Test Function Name | Targeted Requirement | Expected Behavior |
| :--- | :--- | :--- |
| `test_add_and_get_wallet` | Storage & Retrieval | Store and retrieve wallet by ID |
| `test_add_duplicate_wallet_raises` | Deduplication | `DuplicateAccountError` on existing ID |
| `test_get_nonexistent_wallet_raises` | Missing account | `AccountNotFoundError` for an unknown ID |
| `test_transfer_success` | Transfer logic | Funds moved accurately between accounts |
| `test_transfer_insufficient_funds_leaves_balances_untouched` | Atomicity guarantee | State unchanged on transfer failure |
| `test_transfer_negative_amount_raises` | Transfer validation | `ValueError` for a non-positive amount |
| `test_transfer_to_self_raises` | Transfer validation | `ValueError` when sender and receiver match |
| `test_transfer_unknown_account_raises` | Missing account | `AccountNotFoundError` if either account is unknown |

### 2. Atomic Transfer Verification
*Paste the code of your test proving that no funds were deducted when a transfer failed:*

```python
def test_transfer_insufficient_funds_leaves_balances_untouched(funded_repo):
    with pytest.raises(InsufficientFundsError):
        funded_repo.transfer("bob.epita", "alice.epita", 9999)

    assert funded_repo.get_wallet("bob.epita").balance_cents == 2000
    assert funded_repo.get_wallet("alice.epita").balance_cents == 5000
```

### 3. Git TDD Evidence
- **Tests (RED):** `1afe8478d96b08931246973662a394af912b5d1c` — *Commit message: `student b`*
- **Logic (GREEN):** `fc1cfd530d71270837063978bf0fb26fd62c2f94` — *Commit message: `student c work`*
- The repository implementation appears in history before the completed Cycle 2 test assertions. These SHAs identify the relevant changes, but the available history does not demonstrate a RED-then-GREEN sequence or use the requested commit-message conventions.

---

## Part 4: TDD Cycle 3 — External Isolation & Mocking with `monkeypatch`

**Tests Lead (RED):** Student C  
**Logic Implementer (GREEN):** Student A  

### 1. Inventory of Tests Designed for Cycle 3

| Test Function Name | Mock Target | Simulating Scenario |
| :--- | :--- | :--- |
| `test_notification_missing_api_key_raises` | `monkeypatch.delenv` | Missing `CAMPUSPAY_API_KEY` |
| `test_notification_success_mocked` | `monkeypatch.setattr` | Fake HTTP 200 without network |
| `test_notification_network_failure_handled` | `monkeypatch.setattr` | `requests.exceptions.ConnectionError` |
| `test_notification_http_500_raises` | `monkeypatch.setattr` | HTTP 500 response |
| `test_pay_with_discount_success` | Mocked post + funded repo | End-to-end payment with discount |
| `test_pay_with_discount_insufficient_funds_raises` | Funded repo | Failure leaves wallet balance unchanged |

### 2. Network Isolation Proof
*Explain how your test proves that no real network packets were transmitted during test runs:*

> **Answer:**
> The tests replace `requests.post` with a local fake using `monkeypatch.setattr`. The fake returns a test response or raises a simulated connection error; it never opens a socket or calls the real HTTP client. The API key is also set or removed with `monkeypatch`, which restores the original environment after each test. This keeps the notification tests self-contained and prevents real network requests.

### 3. Git TDD Evidence
- **Tests (RED):** `fc1cfd530d71270837063978bf0fb26fd62c2f94` — *Commit message: `student c work`*
- **Logic (GREEN):** `63586f68345afd2894c7100c84b75572006aaaa9` — *Commit message: `student A`*
- The service implementation appears in history before the completed Cycle 3 tests. These SHAs identify the relevant changes, but the available history does not demonstrate a RED-then-GREEN sequence or use the requested commit-message conventions.

---

## Part 5: Quality Gate & Coverage Report

Paste the terminal output of:
```bash
uv run pytest --cov=src --cov-branch --cov-report=term-missing
```

```text
============================= test session starts =============================
platform win32 -- Python 3.14.8, pytest-9.2.0, pluggy-1.7.0 -- C:\Users\khemu\OneDrive\Documents\camp\campuspay-starter\campuspay-starter\.venv\Scripts\python.exe
cachedir: .pytest_cache
rootdir: C:\Users\khemu\OneDrive\Documents\camp\campuspay-starter\campuspay-starter
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.1.0
collecting ... collected 24 items

tests/test_repository.py::test_add_and_get_wallet PASSED                 [  4%]
tests/test_repository.py::test_add_duplicate_wallet_raises PASSED        [  8%]
tests/test_repository.py::test_get_nonexistent_wallet_raises PASSED      [ 12%]
tests/test_repository.py::test_transfer_success PASSED                   [ 16%]
tests/test_repository.py::test_transfer_insufficient_funds_leaves_balances_untouched PASSED [ 20%]
tests/test_repository.py::test_transfer_negative_amount_raises PASSED    [ 25%]
tests/test_repository.py::test_transfer_to_self_raises PASSED            [ 29%]
tests/test_repository.py::test_transfer_unknown_account_raises PASSED    [ 33%]
tests/test_service.py::test_notification_missing_api_key_raises PASSED   [ 37%]
tests/test_service.py::test_notification_success_mocked PASSED           [ 41%]
tests/test_service.py::test_notification_network_failure_handled PASSED  [ 45%]
tests/test_service.py::test_notification_http_500_raises PASSED          [ 50%]
tests/test_service.py::test_pay_with_discount_success PASSED             [ 54%]
tests/test_service.py::test_pay_with_discount_insufficient_funds_raises PASSED [ 58%]
tests/test_wallet.py::test_wallet_creation_valid PASSED                  [ 62%]
tests/test_wallet.py::test_wallet_creation_negative_balance_raises PASSED [ 66%]
tests/test_wallet.py::test_wallet_creation_invalid_profile_raises PASSED [ 70%]
tests/test_wallet.py::test_calculate_discount_valid[1000-boursier-200] PASSED [ 75%]
tests/test_wallet.py::test_calculate_discount_valid[1555-boursier-311] PASSED [ 79%]
tests/test_wallet.py::test_calculate_discount_valid[1000-standard-0] PASSED [ 83%]
tests/test_wallet.py::test_calculate_discount_valid[0-boursier-0] PASSED [ 87%]
tests/test_wallet.py::test_calculate_discount_valid[0-standard-0] PASSED [ 91%]
tests/test_wallet.py::test_calculate_discount_negative_amount_raises PASSED [ 95%]
tests/test_wallet.py::test_calculate_discount_invalid_profile_raises PASSED [100%]

=============================== tests coverage ================================
_______________ coverage: platform win32, python 3.14.8-final-0 _______________
Name                          Stmts   Miss Branch BrPart  Cover   Missing
-------------------------------------------------------------------------
src\campuspay\__init__.py         5      0      0      0   100%
src\campuspay\exceptions.py      16      0      0      0   100%
src\campuspay\repository.py      29      0     10      0   100%
src\campuspay\service.py         30      0      6      0   100%
src\campuspay\wallet.py          20      0     10      0   100%
-------------------------------------------------------------------------
TOTAL                           100      0     26      0   100%
Required test coverage of 85.0% reached. Total coverage: 100.00%
============================= 24 passed in 0.29s =============================
```

- **Final Branch Coverage Percentage:** `100%`
