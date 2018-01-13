https://steemdata.com

# Credentials

| Field | Value |
| - | - |
|Host|mongo1.steemdata.com|
|Port|27017|
|Database|SteemData|
|Username|steemit|
|Password|steemit|

# Converters

## java

 * http://www.jsonschema2pojo.org

## nodejs

 * https://jsonschema.net
 * https://www.npmjs.com/package/json-schema-to-mongoose
 * https://github.com/nijikokun/generate-schema

# Data

## AccountOperations

`db.getCollection('AccountOperations').distinct("type")`
```{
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
}
```

# Account

`db.getCollection('Accounts').find({"name" : "marcelmaatkamp"})`
```
{
    "_id" : ObjectId("591c21db0f44d6e209b2f0cb"),
    "id" : 9133,
    "name" : "a-1",
    "owner" : {
        "weight_threshold" : 1,
        "account_auths" : [],
        "key_auths" : [ 
            [ 
                "STM6Kbgpbk6JCDJmHPVvn3RAmyS5SQK47spdnF3PyWnpHHfm3jLYR", 
                1
            ]
        ]
    },
    "active" : {
        "weight_threshold" : 1,
        "account_auths" : [],
        "key_auths" : [ 
            [ 
                "STM5d715L6mNpbM6Ztyqc8h9topyuKoNVRT7oVgnC2bPejm2heEPF", 
                1
            ]
        ]
    },
    "posting" : {
        "weight_threshold" : 1,
        "account_auths" : [],
        "key_auths" : [ 
            [ 
                "STM8abVFkEX3wSh852HVF7qnJDMtjcEJ1UeLfvuKjapiiZPub6qoz", 
                1
            ]
        ]
    },
    "memo_key" : "STM5hUBsL3XntwhcH6fyqDJ8Gfjirqzo1JP9XYkAjbMBEtit3eyVB",
    "json_metadata" : "",
    "proxy" : "",
    "last_owner_update" : ISODate("1970-01-01T00:00:00.000Z"),
    "last_account_update" : ISODate("1970-01-01T00:00:00.000Z"),
    "created" : ISODate("2016-05-19T18:02:48.000Z"),
    "mined" : false,
    "owner_challenged" : false,
    "active_challenged" : false,
    "last_owner_proved" : ISODate("1970-01-01T00:00:00.000Z"),
    "last_active_proved" : ISODate("1970-01-01T00:00:00.000Z"),
    "recovery_account" : "steem",
    "last_account_recovery" : ISODate("1970-01-01T00:00:00.000Z"),
    "reset_account" : "null",
    "comment_count" : 0,
    "lifetime_vote_count" : 0,
    "post_count" : 0,
    "can_vote" : true,
    "voting_power" : 10000,
    "last_vote_time" : ISODate("2016-05-19T18:02:48.000Z"),
    "balance" : {
        "amount" : 0.0,
        "asset" : "STEEM"
    },
    "savings_balance" : {
        "amount" : 0.0,
        "asset" : "STEEM"
    },
    "sbd_balance" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "sbd_seconds" : "0",
    "sbd_seconds_last_update" : ISODate("1970-01-01T00:00:00.000Z"),
    "sbd_last_interest_payment" : ISODate("1970-01-01T00:00:00.000Z"),
    "savings_sbd_balance" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "savings_sbd_seconds" : "0",
    "savings_sbd_seconds_last_update" : ISODate("1970-01-01T00:00:00.000Z"),
    "savings_sbd_last_interest_payment" : ISODate("1970-01-01T00:00:00.000Z"),
    "savings_withdraw_requests" : 0,
    "reward_sbd_balance" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "reward_steem_balance" : {
        "amount" : 0.0,
        "asset" : "STEEM"
    },
    "reward_vesting_balance" : {
        "amount" : 0.0,
        "asset" : "VESTS"
    },
    "reward_vesting_steem" : {
        "amount" : 0.0,
        "asset" : "STEEM"
    },
    "vesting_shares" : {
        "amount" : 92666.095503,
        "asset" : "VESTS"
    },
    "delegated_vesting_shares" : {
        "amount" : 0.0,
        "asset" : "VESTS"
    },
    "received_vesting_shares" : {
        "amount" : 0.0,
        "asset" : "VESTS"
    },
    "vesting_withdraw_rate" : {
        "amount" : 0.0,
        "asset" : "VESTS"
    },
    "next_vesting_withdrawal" : ISODate("1969-12-31T23:59:59.000Z"),
    "withdrawn" : 0,
    "to_withdraw" : 0,
    "withdraw_routes" : 0,
    "curation_rewards" : 0,
    "posting_rewards" : 0,
    "proxied_vsf_votes" : [ 
        0, 
        0, 
        0, 
        0
    ],
    "witnesses_voted_for" : 0,
    "average_bandwidth" : 0,
    "lifetime_bandwidth" : 0,
    "last_bandwidth_update" : ISODate("1970-01-01T00:00:00.000Z"),
    "average_market_bandwidth" : 0,
    "lifetime_market_bandwidth" : 0,
    "last_market_bandwidth_update" : ISODate("1970-01-01T00:00:00.000Z"),
    "last_post" : ISODate("1970-01-01T00:00:00.000Z"),
    "last_root_post" : ISODate("1970-01-01T00:00:00.000Z"),
    "vesting_balance" : {
        "amount" : 0.0,
        "asset" : "STEEM"
    },
    "reputation" : 0,
    "transfer_history" : [],
    "market_history" : [],
    "post_history" : [],
    "vote_history" : [],
    "other_history" : [],
    "witness_votes" : [],
    "tags_usage" : [],
    "guest_bloggers" : [],
    "followers" : [ 
        "a-3", 
        "a-7", 
        "a-a-a", 
        "a-a-a-a", 
        "anniemohler", 
        "arifulsms", 
        "arrowqueen", 
        "askarif", 
        "bago", 
        "benwow26", 
        "cama73ven", 
        "donjovinyc", 
        "drtobi18", 
        "egtech", 
        "fogel", 
        "free.sbd.bot", 
        "freemind-i", 
        "hakeemshah96", 
        "homeosta", 
        "imagediet", 
        "katouna", 
        "lautenglye", 
        "level.seven", 
        "lrb007", 
        "lupo", 
        "maxer27", 
        "minnow.helper", 
        "mm7", 
        "more.please.more", 
        "myintoo", 
        "nazmul.islam", 
        "nightboy", 
        "nightgirl", 
        "nytimes.com", 
        "pink.tornado", 
        "platinum.elite", 
        "sarcasm1", 
        "sevenyear7", 
        "simplemoney", 
        "soly", 
        "songsina", 
        "steemfiles", 
        "steemitjesus", 
        "tawhidabhi", 
        "thecypher", 
        "themotorlife", 
        "thoughtchain", 
        "thura", 
        "traderdad", 
        "yassine1234", 
        "youmab", 
        "zinminaye"
    ],
    "followers_count" : 52,
    "following" : [],
    "following_count" : 0,
    "curation_stats" : {
        "24hr" : 0.0,
        "7d" : 0.0,
        "avg" : 0.0
    },
    "withdrawal_routes" : [],
    "conversion_requests" : [],
    "profile" : {},
    "sp" : 45.19,
    "rep" : 25,
    "balances" : {
        "available" : {
            "STEEM" : 0.0,
            "SBD" : 0.0,
            "VESTS" : 92666.095503
        },
        "savings" : {
            "STEEM" : 0.0,
            "SBD" : 0.0
        },
        "rewards" : {
            "STEEM" : 0.0,
            "SBD" : 0.0,
            "VESTS" : 0.0
        },
        "total" : {
            "STEEM" : 0.0,
            "SBD" : 0.0,
            "VESTS" : 92666.096
        }
    },
    "account" : "a-1",
    "updatedAt" : ISODate("2017-12-18T03:12:35.863Z")
}
```

## Comments

`db.getCollection('Comments').find({})`
```
{
    "_id" : ObjectId("591c30af0f44d6e209e02107"),
    "patched" : false,
    "category" : "meta",
    "root_identifier" : "@steemit/firstpost",
    "identifier" : "@admin/firstpost",
    "id" : 1,
    "author" : "admin",
    "permlink" : "firstpost",
    "parent_author" : "steemit",
    "parent_permlink" : "firstpost",
    "title" : "",
    "body" : "First Reply! Let's get this **party** started",
    "json_metadata" : {},
    "last_update" : ISODate("2016-03-30T19:52:30.000Z"),
    "created" : ISODate("2016-03-30T19:52:30.000Z"),
    "active" : ISODate("2017-11-07T16:43:48.000Z"),
    "last_payout" : ISODate("2016-08-24T19:59:42.000Z"),
    "depth" : 1,
    "children" : 4,
    "net_rshares" : NumberLong(-226592300084),
    "abs_rshares" : 0,
    "vote_rshares" : 0,
    "children_abs_rshares" : 0,
    "cashout_time" : ISODate("1969-12-31T23:59:59.000Z"),
    "max_cashout_time" : ISODate("1969-12-31T23:59:59.000Z"),
    "total_vote_weight" : 0,
    "reward_weight" : 10000,
    "total_payout_value" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "curator_payout_value" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "author_rewards" : 0,
    "net_votes" : 8,
    "root_comment" : 0,
    "max_accepted_payout" : {
        "amount" : 1000000.0,
        "asset" : "SBD"
    },
    "percent_steem_dollars" : 10000,
    "allow_replies" : true,
    "allow_votes" : true,
    "allow_curation_rewards" : true,
    "beneficiaries" : [],
    "url" : "/meta/@steemit/firstpost#@admin/firstpost",
    "root_title" : "Welcome to Steem!",
    "pending_payout_value" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "total_pending_payout_value" : {
        "amount" : 0.0,
        "asset" : "STEEM"
    },
    "active_votes" : [ 
        {
            "voter" : "dantheman",
            "weight" : 0,
            "rshares" : -375241,
            "percent" : -100,
            "reputation" : "243825402725089",
            "time" : "2016-04-08T20:09:33"
        }, 
        {
            "voter" : "steemit46",
            "weight" : "5100000000",
            "rshares" : 5100,
            "percent" : 10000,
            "reputation" : 0,
            "time" : "2016-03-30T20:21:45"
        }, 
        {
            "voter" : "roadscape",
            "weight" : NumberLong(2507175368),
            "rshares" : 81125,
            "percent" : 10000,
            "reputation" : "14027037892333",
            "time" : "2016-04-12T04:45:27"
        }, 
        {
            "voter" : "gekko",
            "weight" : 0,
            "rshares" : 425903066,
            "percent" : 10000,
            "reputation" : "1185517433922",
            "time" : "2016-07-21T22:39:51"
        }, 
        {
            "voter" : "acidyo",
            "weight" : 376,
            "rshares" : 431616594,
            "percent" : 10000,
            "reputation" : "235303497326384",
            "time" : "2016-05-24T00:46:54"
        }, 
        {
            "voter" : "patrick-g",
            "weight" : 0,
            "rshares" : 742566481,
            "percent" : 10000,
            "reputation" : "1013326481658",
            "time" : "2016-07-22T19:57:15"
        }, 
        {
            "voter" : "business",
            "weight" : 0,
            "rshares" : "58854897335",
            "percent" : 10000,
            "reputation" : "9984415947900",
            "time" : "2016-07-13T08:39:18"
        }, 
        {
            "voter" : "kingtylervvs",
            "weight" : 0,
            "rshares" : 108855472,
            "percent" : 10000,
            "reputation" : "353432699790",
            "time" : "2016-07-17T19:37:48"
        }, 
        {
            "voter" : "kewpiedoll",
            "weight" : 0,
            "rshares" : 244129227,
            "percent" : 10000,
            "reputation" : "1258492769141",
            "time" : "2016-07-21T05:28:45"
        }, 
        {
            "voter" : "naturalista",
            "weight" : 0,
            "rshares" : 1615731741,
            "percent" : 10000,
            "reputation" : NumberLong(-5799998019082),
            "time" : "2016-08-01T02:17:39"
        }
    ],
    "replies" : [],
    "author_reputation" : 975371654,
    "promoted" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "body_length" : 0,
    "reblogged_by" : [],
    "tags" : [],
    "community" : ""
}
```

## Comments

## Operations

`db.getCollection('Operations').distinct("type")`
```
[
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
    "decline_voting_rights",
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
    "limit_order_create2",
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
]
```

### Operations.type = 'account_create
### Operations.type = 'account_create_with_delegation
### Operations.type = 'account_update
### Operations.type = 'account_witness_proxy
### Operations.type = 'account_witness_vote
### Operations.type = 'author_reward'
### Operations.type = 'cancel_transfer_from_savings'
### Operations.type = 'change_recovery_account'
### Operations.type = 'claim_reward_balance'
### Operations.type = 'comment'
### Operations.type = 'comment_benefactor_reward'
### Operations.type = 'comment_options'
### Operations.type = 'convert'
### Operations.type = 'curation_reward'
### Operations.type = 'custom'
### Operations.type = 'custom_json'
### Operations.type = 'decline_voting_rights'
### Operations.type = 'delegate_vesting_shares'
### Operations.type = 'delete_comment'
### Operations.type = 'escrow_approve'
### Operations.type = 'escrow_dispute'
### Operations.type = 'escrow_release'
### Operations.type = 'escrow_transfer'
### Operations.type = 'feed_publish'
### Operations.type = 'fill_convert_request'
### Operations.type = 'fill_order'
### Operations.type = 'fill_transfer_from_savings'
### Operations.type = 'fill_vesting_withdraw'
### Operations.type = 'interest'
### Operations.type = 'limit_order_cancel'
### Operations.type = 'limit_order_create'
### Operations.type = 'limit_order_create2'
### Operations.type = 'liquidity_reward'
### Operations.type = 'pow'
### Operations.type = 'pow2'
### Operations.type = 'producer_reward'
### Operations.type = 'recover_account'
### Operations.type = 'request_account_recovery'
### Operations.type = 'return_vesting_delegation'
### Operations.type = 'set_withdraw_vesting_route'
### Operations.type = 'shutdown_witness'
### Operations.type = 'transfer'
### Operations.type = 'transfer_from_savings'
### Operations.type = 'transfer_to_savings'
### Operations.type = 'transfer_to_vesting'
### Operations.type = 'vote'
#### Query
```
db.getCollection('Operations').find({type: "vote", _id: "6752671b1a3459f1c220400bc7f219179ef7db75"})
```
#### Mongoose
```
{
  "_id": {
    "type": "String"
  },
  "voter": {
    "type": "String"
  },
  "author": {
    "type": "String"
  },
  "permlink": {
    "type": "String"
  },
  "weight": {
    "type": "Number"
  },
  "type": {
    "type": "String"
  },
  "timestamp": {
    "type": "Date"
  },
  "block_num": {
    "type": "Number"
  },
  "trx_id": {
    "type": "String"
  }
}
```
#### Example
```
{
    "_id" : "6752671b1a3459f1c220400bc7f219179ef7db75",
    "voter" : "steemit78",
    "author" : "steemit",
    "permlink" : "firstpost",
    "weight" : 10000,
    "type" : "vote",
    "timestamp" : ISODate("2016-03-30T20:13:00.000Z"),
    "block_num" : 176493,
    "trx_id" : "766e4e99679833f6a0e2020973ef5ca3048cfa70"
}
```
### Operations.type = 'withdraw_vesting'
### Operations.type = 'witness_update'

## Posts

`db.getCollection('Posts').find({})`
```

    "_id" : ObjectId("591c479e0f44d6e209f1e730"),
    "id" : 61,
    "percent_steem_dollars" : 10000,
    "parent_permlink" : "n/a",
    "patched" : false,
    "body" : "n/a",
    "net_rshares" : 0,
    "last_payout" : ISODate("2016-08-26T03:00:03.000Z"),
    "depth" : 0,
    "category" : "n/a",
    "cashout_time" : ISODate("1969-12-31T23:59:59.000Z"),
    "max_cashout_time" : ISODate("1969-12-31T23:59:59.000Z"),
    "root_title" : "n/a",
    "permlink" : "1314",
    "reblogged_by" : [],
    "allow_replies" : true,
    "max_accepted_payout" : {
        "amount" : 1000000.0,
        "asset" : "SBD"
    },
    "net_votes" : 1,
    "root_identifier" : "",
    "identifier" : "@bue-witness/1314",
    "author" : "bue-witness",
    "reward_weight" : 10000,
    "root_comment" : 61,
    "children_abs_rshares" : 0,
    "parent_author" : "",
    "community" : "",
    "beneficiaries" : [],
    "abs_rshares" : 0,
    "body_length" : 0,
    "promoted" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "tags" : [ 
        "n/a"
    ],
    "vote_rshares" : 0,
    "total_vote_weight" : 0,
    "title" : "n/a",
    "replies" : [],
    "last_update" : ISODate("2016-04-10T20:05:54.000Z"),
    "author_reputation" : "4712949449",
    "curator_payout_value" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "json_metadata" : {},
    "active" : ISODate("2016-04-10T20:05:54.000Z"),
    "children" : 0,
    "allow_curation_rewards" : true,
    "url" : "/n/a/@bue-witness/1314",
    "author_rewards" : 0,
    "pending_payout_value" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "created" : ISODate("2016-04-10T20:05:54.000Z"),
    "total_pending_payout_value" : {
        "amount" : 0.0,
        "asset" : "STEEM"
    },
    "allow_votes" : true,
    "total_payout_value" : {
        "amount" : 0.0,
        "asset" : "SBD"
    },
    "active_votes" : [ 
        {
            "rshares" : 0,
            "time" : "2017-01-11T18:19:45",
            "reputation" : "5426532254766",
            "weight" : 0,
            "percent" : 10000,
            "voter" : "tskeene"
        }, 
        {
            "rshares" : 63324756,
            "time" : "2016-08-14T13:09:15",
            "reputation" : "104621697539",
            "weight" : 0,
            "percent" : 10000,
            "voter" : "llawen"
        }, 
        {
            "rshares" : 0,
            "time" : "2017-07-06T22:31:15",
            "reputation" : "167554428618",
            "weight" : 0,
            "percent" : 43,
            "voter" : "duckmast3r"
        }
    ]
}
```

## PriceHistory 
`db.getCollection('PriceHistory').find({})`
```
{
    "_id" : ObjectId("591c24442fc3d60001cb16f0"),
    "sbd_btc" : 0.00091572,
    "timestamp" : ISODate("2017-05-17T10:21:55.026Z"),
    "sbd_usd_implied" : 1.668289,
    "steem_sbd_implied" : 0.473241,
    "steem_usd_implied" : 0.789503,
    "steem_btc" : 0.00043336,
    "btc_usd" : 1821.82787251
}
```
## 