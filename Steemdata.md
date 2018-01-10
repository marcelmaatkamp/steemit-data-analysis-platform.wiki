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
```{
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
}```
