---
sidebar_position: 2
title: Models
---

# Models

AgentCode models are standard ActiveRecord models enhanced with declarative DSL methods and concerns that control how REST API endpoints are generated and behave. By configuring these methods directly on your model, AgentCode automatically builds fully-featured API endpoints with filtering, sorting, searching, pagination, validation, and authorization — all without writing controllers or routes.

## AgentCodeModel Base Class

The recommended way to create AgentCode models is to extend `AgentCode::AgentCodeModel` — a convenience base class that pre-includes all the core concerns you need:

```ruby title="app/models/post.rb"
class Post < AgentCode::AgentCodeModel
  agentcode_filters :status, :user_id
  agentcode_sorts :created_at, :title
  agentcode_search :title, :content

  validates :title, length: { maximum: 255 }, allow_nil: true
  validates :status, inclusion: { in: %w[draft published] }, allow_nil: true

  # Field permissions are controlled by the policy.
end
```

`AgentCode::AgentCodeModel` extends `ApplicationRecord` and includes these concerns automatically:

| Concern | Purpose |
|---|---|
| `AgentCode::HasAgentCode` | Query builder DSL (filters, sorts, includes, etc.) |
| `AgentCode::HasValidation` | Role-based field allowlisting and validation |
| `AgentCode::HidableColumns` | Dynamic column hiding from API responses |
| `AgentCode::HasAutoScope` | Auto-discovery of `Scopes::{Model}Scope` classes (with `AgentCode::ResourceScope` base) |

You no longer need to manually `include` these concerns on every model.

### Optional Concerns

These concerns are **not** included in `AgentCode::AgentCodeModel` because they require additional database columns, gems, or relationships. Add them manually when needed:

```ruby title="app/models/post.rb"
class Post < AgentCode::AgentCodeModel
  include AgentCode::HasAuditTrail
  include AgentCode::BelongsToOrganization
  include Discard::Model  # Soft deletes via discard gem
  # ...
end
```

| Concern | Purpose |
|---|---|
| `AgentCode::HasAuditTrail` | Automatic change logging to `audit_logs` table |
| `AgentCode::HasUuid` | Auto-generated UUID on creation |
| `AgentCode::BelongsToOrganization` | Multi-tenant organization scoping |
| `AgentCode::HasPermissions` | Permission checking (User model only) |
| `Discard::Model` | Soft deletes via the Discard gem |

### Customizing AgentCodeModel

You can publish and customize the base class for your application:

```bash title="terminal"
rails agentcode:install --publish-model
```

This creates `app/models/agentcode_model.rb` in your project, which extends the gem's base class. Add your own concerns or configuration that should apply to all AgentCode models:

```ruby title="app/models/agentcode_model.rb"
class AgentCodeModel < AgentCode::AgentCodeModel
  include AgentCode::HasAuditTrail  # Now all models get audit trail
end
```

:::tip
You can still extend `ApplicationRecord` directly and include concerns manually if you prefer full control. `AgentCode::AgentCodeModel` is a convenience, not a requirement.
:::

## Model Configuration DSL

Below is a complete model example demonstrating **all** available DSL methods that AgentCode recognizes:

```ruby title="app/models/post.rb"
class Post < AgentCode::AgentCodeModel
  include AgentCode::HasAuditTrail
  include AgentCode::BelongsToOrganization
  include Discard::Model  # Soft deletes via discard gem

  # ── Query Builder ────────────────────────────────────────────
  agentcode_filters   :status, :user_id, :category_id
  agentcode_sorts     :created_at, :title, :updated_at
  agentcode_default_sort '-created_at'
  agentcode_fields    :id, :title, :content, :status
  agentcode_includes  :user, :comments, :tags
  agentcode_search    :title, :content

  # ── Pagination ───────────────────────────────────────────────
  agentcode_pagination_enabled true
  agentcode_per_page 25

  # ── Middleware ────────────────────────────────────────────────
  agentcode_middleware 'throttle:60,1'
  agentcode_middleware_actions(
    store:   ['verified'],
    destroy: ['admin']
  )

  # ── Route Exclusion ──────────────────────────────────────────
  agentcode_except_actions :destroy  # skip DELETE endpoint

  # ── Relationships ────────────────────────────────────────────
  belongs_to :user
  belongs_to :blog
  has_many :comments
  has_many :tags
end
```

### DSL Reference

| DSL Method | Type | Description |
|---|---|---|
| `agentcode_filters` | `*symbols` | Fields available for query-string filtering via `?filter[field]=value`. Only the fields listed here can be filtered on. |
| `agentcode_sorts` | `*symbols` | Fields available for sorting via `?sort=field`. Prefix with `-` for descending order (e.g., `?sort=-created_at`). |
| `agentcode_default_sort` | `string` | The sort applied when no `?sort` parameter is provided. Use the `-` prefix for descending (e.g., `'-created_at'`). |
| `agentcode_fields` | `*symbols` | Fields that can be selected via sparse fieldsets (`?fields[model]=field1,field2`). Limits which columns are returned. |
| `agentcode_includes` | `*symbols` | Relationships that can be eager-loaded via `?include=relation`. Must correspond to defined ActiveRecord associations on the model. |
| `agentcode_search` | `*symbols/strings` | Fields searched when `?search=term` is used. AgentCode performs a case-insensitive `LIKE` search across all listed fields. Supports dot-notation for relationships (e.g., `'user.name'`). |
| `agentcode_pagination_enabled` | `bool` | Enables or disables pagination for the index endpoint. Defaults to `false`. |
| `agentcode_per_page` | `integer` | Number of records per page when pagination is enabled. Defaults to `25`. |
| `agentcode_middleware` | `*strings` | Middleware applied to **all** routes for this model. |
| `agentcode_middleware_actions` | `hash` | Middleware applied to **specific** actions only. Keys are action names (`:index`, `:show`, `:store`, `:update`, `:destroy`). |
| `agentcode_except_actions` | `*symbols` | List of CRUD actions to exclude from route generation. Valid values: `:index`, `:show`, `:store`, `:update`, `:destroy`. |

:::tip
You only need to declare DSL methods that differ from their defaults. For example, if you do not need filtering, simply omit `agentcode_filters` entirely.
:::

## Available Concerns

AgentCode provides a collection of concerns that add specific behaviors to your models. When using `AgentCode::AgentCodeModel`, the core concerns (HasAgentCode, HasValidation, HidableColumns, HasAutoScope) are already included. The concerns documented below can be added individually when needed.

### HasAgentCode

The core concern that provides all query-related DSL methods. It sets up class attributes for filters, sorts, includes, fields, search, pagination, middleware, and more.

**Included in AgentCodeModel** — no need to add manually.

```ruby title="app/models/post.rb"
class Post < AgentCode::AgentCodeModel
  # HasAgentCode is already included
end
```

**Also provides:**
- `uses_soft_deletes?` — Detects if the model has a `discarded_at` or `deleted_at` column

---

### HasValidation

Adds format validation to your model. AgentCode calls `validate_for_action()` automatically during `store` and `update` actions.

Format constraints are defined using standard ActiveModel `validates` declarations. Field permissions (which fields each role can set) are defined on the policy.

```ruby title="app/models/post.rb"
class Post < AgentCode::AgentCodeModel
  validates :title, length: { maximum: 255 }, allow_nil: true
  validates :status, inclusion: { in: %w[draft published archived] }, allow_nil: true
end
```

:::info
For a complete breakdown of validation behavior, see the [Validation](./validation) page.
:::

---

### HasPermissions

Adds role-based permission checking to the **User** model. AgentCode uses this concern to authorize API actions automatically when policies are in place.

**Methods:**

| Method | Description |
|---|---|
| `has_permission?(permission, organization = nil)` | Returns `true` if the user has the given permission within the specified organization. |
| `role_slug_for_validation(organization = nil)` | Returns the user's role slug within an organization, used for role-based validation rules. |

**Permission format:** `{resource_slug}.{action}`

Permissions follow the pattern of the resource slug (the key in your `AgentCode.configure` models block) combined with the CRUD action:

- `posts.index` — can list posts
- `posts.store` — can create posts
- `blogs.update` — can update blogs
- `posts.destroy` — can delete posts

**Wildcard support:**

- `*` — grants access to everything across all resources
- `posts.*` — grants access to all actions on posts

```ruby title="app/models/user.rb"
class User < AgentCode::AgentCodeModel
  include AgentCode::HasPermissions

  has_many :user_roles
end

# Check if a user can create posts within an organization
if user.has_permission?('posts.store', organization)
  # User can create posts
end

# Check for full access
if user.has_permission?('*', organization)
  # User has unrestricted access to everything
end

# Check for all post actions
if user.has_permission?('posts.*', organization)
  # User can index, show, store, update, and destroy posts
end
```

---

### HasAuditTrail

Automatically records changes to your model in an audit log. AgentCode tracks creation, updates, deletion, force-deletion, and restoration events and stores the old and new values for each change.

**Tracked events:** `created`, `updated`, `deleted`, `force_deleted`, `restored`

**DSL Methods:**

| Method | Type | Default | Description |
|---|---|---|---|
| `agentcode_audit_exclude` | `*symbols/strings` | `['password', 'remember_token']` | Fields excluded from audit log entries. Use this to prevent sensitive data from being recorded. |

```ruby title="app/models/user.rb"
class User < AgentCode::AgentCodeModel
  include AgentCode::HasAuditTrail

  # Exclude sensitive fields from audit logs
  agentcode_audit_exclude :password, :remember_token, :api_token
end

# Query the audit trail for any model instance
logs = post.audit_logs.order(created_at: :desc)

# Each log entry contains:
# - action (created, updated, deleted, etc.)
# - old_values (previous state)
# - new_values (current state)
# - user_id (who made the change)
# - timestamps
```

The `audit_logs` method is a polymorphic association, so it works identically on any model that uses the concern.

:::info
For full details on querying and managing audit logs, see the [Audit Trail](./audit-trail) page.
:::

---

### HasUuid

Automatically generates a UUID for the model when it is created. The concern hooks into ActiveRecord's `before_create` callback and fills the `uuid` column if it is empty.

```ruby title="app/models/invoice.rb"
class Invoice < AgentCode::AgentCodeModel
  include AgentCode::HasUuid

  # No additional configuration needed.
  # A UUID is generated and assigned to the `uuid` column on creation.
end
```

:::warning
Your database table must have a `uuid` column. Add it in your migration:

```ruby title="db/migrate/create_invoices.rb"
t.uuid :uuid, null: true
add_index :invoices, :uuid, unique: true
```
:::

---

### BelongsToOrganization

Provides multi-tenant organization scoping. This concern automatically filters all queries to the current organization and sets the `organization_id` when creating new records.

**Adds:**

| Member | Type | Description |
|---|---|---|
| `organization` | BelongsTo association | Links the model to its owning organization. |
| `for_organization(org)` | Class method | Returns an unscoped query filtered to a specific organization. |
| Default scope | Automatic | All queries are automatically filtered by `organization_id`. |
| Auto-set on create | Automatic | `organization_id` is filled from the current request context on creation. |

```ruby title="app/models/post.rb"
class Post < AgentCode::AgentCodeModel
  include AgentCode::BelongsToOrganization

  # All queries are now scoped to the current organization automatically.
  # GET /api/acme-corp/posts -> only returns posts where organization_id matches acme-corp
end
```

**Nested ownership:**

Not every model has a direct `organization_id` column. For nested models, AgentCode auto-detects the path to the organization by walking `belongs_to` relationships.

```ruby title="app/models/comment.rb"
class Comment < AgentCode::AgentCodeModel
  include AgentCode::BelongsToOrganization

  # Comment → post → blog → organization is auto-detected
  belongs_to :post
end
```

In this example, AgentCode traverses `Comment -> post -> blog` to find the organization. The chain can be as deep as needed.

:::info
For a full explanation of multi-tenancy and organization scoping, see the [Multi-Tenancy](./multi-tenancy) page.
:::

---

### HidableColumns

Controls which columns are hidden from API responses. This concern provides multiple layers of column visibility control: base defaults, model-level configuration, and policy-based per-user hiding.

**Layers of hidden columns (applied in order):**

1. **Base hidden columns** (always hidden): `password`, `password_digest`, `remember_token`, `created_at`, `updated_at`, `deleted_at`, `discarded_at`, `email_verified_at`
2. **Model-level hidden columns** via `agentcode_additional_hidden`: additional fields to always hide for this model
3. **Policy-level visibility** via `hidden_attributes_for_show()` / `permitted_attributes_for_show()` methods on the policy: per-user dynamic hiding

```ruby title="app/models/user.rb"
class User < AgentCode::AgentCodeModel
  # Always hide these columns from API responses (in addition to base defaults)
  agentcode_additional_hidden :api_token, :stripe_id
end
```

:::tip
Hidden columns are resolved per request based on the current user. The policy's `hidden_attributes_for_show` and `permitted_attributes_for_show` methods let you return different lists for different users.
:::

:::info
For policy-based column hiding (showing different fields to different users), see the [Policies](./policies) page.
:::

#### Computed Attributes with `agentcode_computed_attributes`

Override `agentcode_computed_attributes` in your model to add virtual (computed) attributes to API responses. These attributes are not database columns — they are calculated at runtime and merged into the serialized output.

```ruby title="app/models/contract.rb"
class Contract < AgentCode::AgentCodeModel
  def days_until_expiry
    return nil unless expiry_date
    (expiry_date - Date.current).to_i
  end

  def risk_score
    calculate_risk
  end

  def agentcode_computed_attributes
    {
      'days_until_expiry' => days_until_expiry,
      'risk_score' => risk_score
    }
  end
end
```

The returned hash is merged into the JSON response **before** policy filtering is applied. This means computed attributes are always subject to policy-level blacklist and whitelist — just like database columns. The controller calls `as_agentcode_json` automatically when rendering responses.

:::warning
Do **not** override `as_agentcode_json` directly. Use `agentcode_computed_attributes` instead. Overriding `as_agentcode_json` with `super.merge(...)` would add attributes **after** policy filtering, bypassing `hidden_attributes_for_show` and `permitted_attributes_for_show` — a security risk.
:::

Computed attributes can be controlled per-role via policy:

```ruby title="app/policies/contract_policy.rb"
class ContractPolicy < AgentCode::ResourcePolicy
  def hidden_attributes_for_show(user)
    return [] if has_role?(user, 'admin')
    ['risk_score'] # Only admins see the risk score
  end
end
```

You can also use `permitted_attributes_for_show` to whitelist which attributes (including computed ones) each role can see.

---

### HasAutoScope

Automatically applies a global scope to the model based on a naming convention. When this concern is used, AgentCode looks for a scope class at `Scopes::{ModelName}Scope` (or `ModelScopes::{ModelName}Scope` as fallback) and applies it if found. No manual registration is needed.

```ruby title="app/models/post.rb"
class Post < AgentCode::AgentCodeModel
  # HasAutoScope is already included — automatically loads Scopes::PostScope (if it exists)
end
```

#### ResourceScope Base Class (Recommended)

Extend `AgentCode::ResourceScope` to get access to the current `user`, `organization`, and `role` inside your scope. This enables role-based or user-specific query filtering:

```ruby title="app/models/scopes/post_scope.rb"
module Scopes
  class PostScope < AgentCode::ResourceScope
    def apply(relation)
      if role == "viewer"
        relation.where(published: true)
      else
        relation
      end
    end
  end
end
```

Available methods inside `apply`:
- **`user`** — the current authenticated user (or `nil`)
- **`organization`** — the current organization (or `nil`)
- **`role`** — shortcut for the user's role slug in the current org (or `nil`)

#### Legacy Class-Method Scopes

You can also use a plain class with `self.apply` as a class method. This approach doesn't provide access to user/org context:

```ruby title="app/models/scopes/post_scope.rb"
module Scopes
  class PostScope
    def self.apply(scope)
      scope.where(is_visible: true)
    end
  end
end
```

With either approach, every query for `Post` automatically includes the scope filter. This is useful for soft-visibility flags, status filtering, role-based access, or any default constraint you want applied globally.

:::tip
The scope is only applied if the class exists. You can safely add the `HasAutoScope` concern to any model without creating the scope class until you need it.
:::

---

## Complete Model Example

Below is a full real-world model that combines multiple AgentCode concerns into a feature-rich API resource:

```ruby title="app/models/blog_post.rb"
class BlogPost < AgentCode::AgentCodeModel
  include AgentCode::HasAuditTrail
  include AgentCode::HasUuid
  include AgentCode::BelongsToOrganization
  include Discard::Model  # Soft deletes via discard gem

  # ── Validation ───────────────────────────────────────────────
  validates :title, length: { maximum: 255 }, allow_nil: true
  validates :slug, length: { maximum: 255 }, allow_nil: true
  validates :content, length: { maximum: 50_000 }, allow_nil: true
  validates :excerpt, length: { maximum: 500 }, allow_nil: true
  validates :status, inclusion: { in: %w[draft published archived] }, allow_nil: true

  # Field permissions are controlled by the policy.

  # ── Audit Trail ──────────────────────────────────────────────
  # No extra exclusions beyond the defaults (password, remember_token)

  # ── Query Configuration ──────────────────────────────────────
  agentcode_filters   :status, :user_id, :category_id
  agentcode_sorts     :created_at, :title, :published_at
  agentcode_default_sort '-published_at'
  agentcode_includes  :user, :category, :comments, :tags
  agentcode_search    :title, :content, :excerpt
  agentcode_fields    :id, :title, :slug, :excerpt, :status, :published_at

  # ── Pagination ───────────────────────────────────────────────
  agentcode_pagination_enabled true
  agentcode_per_page 20

  # ── Relationships ────────────────────────────────────────────
  belongs_to :user
  belongs_to :category
  has_many :comments
  has_and_belongs_to_many :tags
end
```

This single model definition gives you:

- **REST endpoints** for listing, showing, creating, updating, and soft-deleting blog posts
- **Filtering** by status, user, and category (`?filter[status]=published`)
- **Sorting** by creation date, title, or publish date (`?sort=-published_at`)
- **Full-text search** across title, content, and excerpt (`?search=rails`)
- **Eager loading** of user, category, comments, and tags (`?include=user,comments`)
- **Sparse fieldsets** to reduce payload size (`?fields[blog_posts]=id,title,excerpt`)
- **Pagination** at 20 records per page
- **Format validation** with ActiveModel validators
- **Audit logging** of every change with before/after values
- **UUID generation** for external-facing identifiers
- **Organization scoping** for multi-tenant data isolation
- **Column hiding** to keep sensitive fields out of API responses

## Registration

Models are registered in `config/initializers/agentcode.rb`. The key becomes the URL slug and the permission prefix:

```ruby title="config/initializers/agentcode.rb"
AgentCode.configure do |c|
  c.model :'blog-posts', 'BlogPost'
  c.model :comments, 'Comment'
  c.model :categories, 'Category'
  c.model :tags, 'Tag'
end
```

With this configuration, AgentCode generates routes such as:

```
GET    /api/{organization}/blog-posts
GET    /api/{organization}/blog-posts/{id}
POST   /api/{organization}/blog-posts
PUT    /api/{organization}/blog-posts/{id}
DELETE /api/{organization}/blog-posts/{id}
```

:::warning
The model key (e.g., `blog-posts`) is used as the permission prefix. Make sure it matches what you use in your role permission definitions (e.g., `blog-posts.store`, `blog-posts.index`).
:::
