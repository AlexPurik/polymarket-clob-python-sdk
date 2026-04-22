# LiveActivityMarket

Minimal market information for live activity widgets (e.g., iOS Live Activities, Android widgets)


## Fields

| Field                                            | Type                                             | Required                                         | Description                                      |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `condition_id`                                   | *Optional[str]*                                  | :heavy_minus_sign:                               | Unique identifier for the market condition       |
| `id`                                             | *Optional[int]*                                  | :heavy_minus_sign:                               | Internal market ID                               |
| `question`                                       | *Optional[str]*                                  | :heavy_minus_sign:                               | The market question being asked                  |
| `market_slug`                                    | *Optional[str]*                                  | :heavy_minus_sign:                               | URL-friendly slug for the market                 |
| `event_slug`                                     | *Optional[str]*                                  | :heavy_minus_sign:                               | URL-friendly slug for the parent event           |
| `series_slug`                                    | *Optional[str]*                                  | :heavy_minus_sign:                               | URL-friendly slug for the series (if applicable) |
| `icon`                                           | *Optional[str]*                                  | :heavy_minus_sign:                               | URL to the market icon image                     |
| `image`                                          | *Optional[str]*                                  | :heavy_minus_sign:                               | URL to the market image                          |
| `tags`                                           | List[*str*]                                      | :heavy_minus_sign:                               | List of tag slugs associated with this market    |