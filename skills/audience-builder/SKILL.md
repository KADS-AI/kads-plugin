---
name: audience-builder
description: Use when someone wants to create or manage an audience, such as uploading a customer list, building a website visitor or engagement audience, making a lookalike, adding or removing people in a list, or renaming or deleting an audience. Checks what the network allows, validates the audience and prepares it for review.
---

# Build and manage audiences

## Before building

1. `account` for the account, then `get_accounts_accountId_audiences` to see what exists, with type, status, approximate size and whether KADS can change it. Don't build a duplicate.
2. `get_networks_network_audience_features` for the network: which types it lets you create (customer list, website, engagement, lookalike), the identifiers it takes, retention limits, and the lookalike countries and sizes.

## Create

3. Write one audience spec: a customer list, website visitors from a pixel, people who engaged, or a lookalike of an existing audience.
4. `post_accounts_accountId_audiences_validate` checks it against the network's rules and shows the steps. Fix every error.
5. `post_accounts_accountId_audiences` prepares it for review. Nothing is created on the network until the operation is executed.

## Customer lists

- `post_accounts_accountId_audiences_audienceId_members` adds or removes people. `operation` is add or remove, and `members` holds a `schema` naming the columns (email, phone, device ID) and `rows` with one row per person.
- KADS normalises and hashes the values on the server with the network's rules and keeps nothing raw. When creating a list from values that are already hashed, set `hashed` to true in the spec.
- Send the rows the person gives you and nothing else. Never invent, enrich or look up contact details.
- Ask the person to confirm they may use the list for advertising before preparing it.

## Change or remove

- `patch_accounts_accountId_audiences_audienceId` prepares a new name or description, where the network allows it.
- `delete_accounts_accountId_audiences_audienceId` prepares deleting it, or archiving on networks without delete. Check first whether a running ad group uses it.

## Then

Every one of these prepares an operation. Show what it will create or change and call `execute` only after the person approves it. A new list takes time to match on the network; its size shows later in `get_accounts_accountId_audiences`. To use the audience in an ad group, follow the edit-campaigns skill.
