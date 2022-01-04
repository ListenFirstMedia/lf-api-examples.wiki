## Motivation

One motivation for joining datasets includes combining results from different datasets with common fields shared between datasets such as lfm.brand_view.id and lfm.fact.date_str.
Before joining datasets functionality, one would have to make separate requests and manually join them.

## Quick start

In the fetch request object, there is a key available called "joins". joins takes an array of "JoinObjects".
Please see documentation for complete information on JoinObject.

The below is an example of a request which utilizes joins:

```
{
    "dataset_id": "dataset_brand_listenfirst",
    "start_date": "2020-06-18",
    "end_date": "2020-06-24",
    "filters": [
        {
            "field": "lfm.brand.name",
            "operator": "=",
            "values": ["MTV"]
        }
    ],
    "metrics": [
        "lfm.engagement_score.overall",
        {
            "field": "lfm.engagement_score.overall",
            "fn": {
                "name": "change",
                "partition": ["lfm.brand_view.id"],
                "order_by": ["lfm.fact.date_str"]
            }
        },
        "twitter.tweet_insight.engagements",
        {
            "field": "twitter.tweet_insight.engagements",
            "fn": {
                "name": "change",
                "partition": ["lfm.brand_view.id"],
                "order_by": ["lfm.fact.date_str"]
            }
        }
    ],
    "meta_dimensions": [
        "lfm.brand_view.type",
        "lfm.brand_view.name",
        "lfm.fact.date_str"
    ],
    "group_by": ["lfm.brand_view.id", "lfm.fact.date_str"],
    "per_page": 1000,
    "joins": [
        {
            "subrequest": {
                "dataset_id": "dataset_brand_twitter",
                "metrics": [
                    "twitter.tweet_insight.engagements",
                    {
                        "field": "twitter.tweet_insight.engagements",
                        "fn": {
                            "name": "change",
                            "partition": ["lfm.brand_view.id"],
                            "order_by": ["lfm.fact.date_str"]
                        }
                    }
                ],
                "group_by": ["lfm.brand_view.id", "lfm.fact.date_str"]
            },
            "join_keys": ["lfm.brand_view.id", "lfm.fact.date_str"]
        }
    ]
}
```

## Key notes:
- Subrequest is a subset of a fetch request.
- The filters are implicitly pushed down from the base request into the subrequests. At the time of this message, subrequest filters are not supported.
- Any field that is selected in the base request must be either a part of the base data_set or explicitly selected in a subrequest.
  - twitter.tweet_insight.engagements is not available on dataset_brand_listenfirst, but it is available on dataset_brand_twitter which is a subrequest. twitter.tweet_insight.engagements is present on both the subrequest and the base request.
  - Explicit selection is required to minimize ambiguity in the event there are datapoints accessible through multiple datasets.
- The default join type is a left join.
- Typically the join_keys are whatever the group_by is.
- At the time of this message, cross-dataset joins with different dataset analysis types are not supported. Meaning Content datasets cannot be joined with Brand datasets.