https://steemdata.com

# Credentials

| Field | Value |
| - | - |
|Host|mongo1.steemdata.com|
|Port|27017|
|Database|SteemData|
|Username|steemit|
|Password|steemit|


# Data

## AccountOperations

`db.getCollection('AccountOperations').distinct("type")`
```
    "account_create",
    "account_create_with_delegation",
    "account_update",
    "account_witness_proxy",
    "account_witness_vote",
    "author_reward",
    "cancel_transfer_from_savings",
    "change_recovery_account",
    "claim_reward_balance",
    "comment",
    "comment_benefactor_reward",
    "comment_options",
    "convert",
    "curation_reward",
    "custom",
    "custom_json",
    "delegate_vesting_shares",
    "delete_comment",
    "escrow_approve",
    "escrow_dispute",
    "escrow_release",
    "escrow_transfer",
    "feed_publish",
    "fill_convert_request",
    "fill_order",
    "fill_transfer_from_savings",
    "fill_vesting_withdraw",
    "interest",
    "limit_order_cancel",
    "limit_order_create",
    "liquidity_reward",
    "pow",
    "pow2",
    "producer_reward",
    "recover_account",
    "request_account_recovery",
    "return_vesting_delegation",
    "set_withdraw_vesting_route",
    "shutdown_witness",
    "transfer",
    "transfer_from_savings",
    "transfer_to_savings",
    "transfer_to_vesting",
    "vote",
    "withdraw_vesting",
    "witness_update"
```
