## Schema

Collection Name: `chart_of_accounts`

| Field | Type | Description |
| --- | --- | --- |
| `_id` | ObjectID | Unique identifier for the account. |
| `parent_id` | ObjectID | Reference to `chart_of_accounts._id` for parent-child account grouping. |
| `ancestors` | ObjectID[] | Ordered list of ancestor chart_of_accounts._id references from root down to parent (empty array [] for root accounts). |
| `code` | Integer | Unique account code, stored as a whole number without dots or other separators (for example, `10101` for Cash or `50123` for Rent Expense). |
| `name` | String | Unique Name of the account (for example, `Cash on Hand` or `Sales Revenue`). |
| `account_role` | String | Optional classification field that defines an account's role without hardcoding account codes, names, or IDs in application code. |
| `subledger` | String | Optional classification field that identifies the type of subsidiary ledger associated with an account, such as customer, supplier, inventory, or fixed asset. |
| `normal_balance` | String | Default balance side (`debit` or `credit`). |
| `is_group` | Boolean | Shows whether journal entries can post directly to this account (`true` for detail accounts, `false` for group accounts). |
| `notes` | String | Extra notes describing the account purpose. |
| `is_archived` | Boolean | Shows whether the account is archived to hide it from new entries while keeping history safe. |
| `created_by_id` | ObjectID | Reference to `users._id` who created the account. |
| `updated_by_id` | ObjectID | Reference to `users._id` who last updated the account. |
| `created_at` | Date | Date and time when the account was created. |
| `updated_at` | Date | Date and time when the account was last updated. |

## Relationships

| Field | Reference | Description |
| --- | --- | --- |
| `parent_id` | `chart_of_accounts._id` | Establishes hierarchical parent-child account levels (or `null` for top-level root accounts). |
| `created_by_id` | `users._id` | Records which user created the chart of account record. |
| `updated_by_id` | `users._id` | Records which user last updated the chart of account record. |

## How ancestors works

* **Root account (`parent_id: null`):** `ancestors: []`
* **Child account (`parent_id: A`):** `ancestors: [A]`
* **Grandchild account (`parent_id: B`, where `B` has `parent_id: A`):** `ancestors: [A, B]`