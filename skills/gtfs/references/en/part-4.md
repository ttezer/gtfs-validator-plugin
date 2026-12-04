## FIN — Feed Info

| Rule | Title | Severity | Class |
|---|---|---|---|
| FIN_001 | feed_publisher_name missing | CRITICAL | Spec |
| FIN_002 | feed_publisher_url missing or invalid | CRITICAL | Spec |
| FIN_003 | feed_lang missing | CRITICAL | Spec |
| FIN_004 | default_lang invalid | MEDIUM | Spec |
| FIN_005 | feed_start_date invalid | MEDIUM | Spec |
| FIN_006 | feed_end_date invalid or past | HIGH | Spec |
| FIN_007 | feed_version missing | LOW | Quality |
| FIN_008 | feed_contact_email invalid | LOW | Spec |
| FIN_009 | feed_contact_url invalid | LOW | Spec |
| FIN_010 | Feed validity expired | HIGH | Analytics |
| FIN_012 | feed_start_date is after feed_end_date | LOW | Spec |
| FIN_013 | fare_attributes.agency_id recommended but missing | INFO | Quality |
| FIN_014 | Feed validity dates (feed_start_date/feed_end_date) missing | LOW | Quality |
| FIN_015 | Multiple feed_info records | MEDIUM | Quality |
| FIN_016 | feed_start_date in the future (feed not yet active) | LOW | Quality |
| FIN_017 | Feed expires in the very distant future | INFO | Quality |
| FIN_018 | Both feed_contact_email and feed_contact_url missing | LOW | Quality |
| FIN_019 | Feed validity expires within 7 days | LOW | Quality |
| FIN_020 | Feed validity window shorter than 7 days | INFO | Quality |

## TRN — Translations

| Rule | Title | Severity | Class |
|---|---|---|---|
| TRN_001 | table_name invalid value | CRITICAL | Spec |
| TRN_002 | field_name invalid for this table | CRITICAL | Spec |
| TRN_003 | language invalid | MEDIUM | Spec |
| TRN_004 | record_id not found | HIGH | Spec |
| TRN_005 | Duplicate translation | CRITICAL | Spec |
| TRN_006 | Translation record conflicting | CRITICAL | Spec |
| TRN_007 | Translation in same language as feed_lang | LOW | Quality |
| TRN_008 | translation value is empty | CRITICAL | Spec |
| TRN_009 | record_id and field_value cannot be used together | HIGH | Spec |
| TRN_010 | record_sub_id invalid | HIGH | Spec |
| TRN_011 | field_name is not translatable | HIGH | Spec |
| TRN_013 | Identity field cannot be used in feed_info translation | HIGH | Spec |
| TRN_014 | record_sub_id only valid for stop_times | HIGH | Spec |
| TRN_017 | stop_times translation missing record_sub_id — the row is ambiguous | MEDIUM | Spec |
| TRN_015 | record_id and field_value are both empty | HIGH | Spec |
| TRN_016 | field_value matches no record — the translation is never applied | MEDIUM | Spec |

## LIC — Licensing

| Rule | Title | Severity | Class |
|---|---|---|---|
| LIC_001 | License value missing | CRITICAL | Spec |
| LIC_002 | Two license values supplied | CRITICAL | Spec |
| LIC_003 | Unknown licensed table | MEDIUM | Interop |
| LIC_004 | Duplicate licensed table | CRITICAL | Spec |
| LIC_005 | Licensed table absent | INFO | Quality |
| LIC_006 | Feed license missing | INFO | Quality |
| LIC_007 | SPDX license identifier not listed | INFO | Quality |
| LIC_008 | Licensed table spelling conflicts | CRITICAL | Interop |
| LIC_009 | Custom license URL invalid | CRITICAL | Spec |

## ATR — Attributions

| Rule | Title | Severity | Class |
|---|---|---|---|
| ATR_001 | attribution_id missing | HIGH | Quality |
| ATR_002 | organization_name missing | CRITICAL | Spec |
| ATR_003 | Attribution role not defined | HIGH | Spec |
| ATR_004 | is_producer invalid | CRITICAL | Spec |
| ATR_005 | is_operator invalid | CRITICAL | Spec |
| ATR_006 | is_authority invalid | CRITICAL | Spec |
| ATR_007 | attribution_url invalid | CRITICAL | Spec |
| ATR_008 | attribution_email invalid | LOW | Spec |
| ATR_009 | multiple attribution reference fields set | HIGH | Spec |
| ATR_010 | agency_id not found | LOW | Spec |
| ATR_011 | route_id not found | LOW | Spec |
| ATR_012 | trip_id not found | LOW | Spec |

## XFL — Cross-File / Semantic

| Rule | Title | Severity | Class |
|---|---|---|---|
| XFL_002 | Trip has no stop_times records | HIGH | Interop |
| XFL_006 | service_id contains only cancellation exceptions (no active days) | MEDIUM | Analytics |
| XFL_012 | Route with no operational trips | HIGH | Quality |
| XFL_013 | shape_id used in multiple directions | HIGH | Quality |
| XFL_014 | Invalid translation reference (source record not found) | MEDIUM | Quality |
| XFL_015 | Invalid reference in attribution | CRITICAL | Spec |
| XFL_016 | Translation references feed_info but feed_info.txt is missing | HIGH | Spec |
| XFL_019 | Network defined in two separate files (routes.network_id + networks.txt or route_networks.txt) | MEDIUM | Spec |
| XFL_020 | Invalid (from_trip_id/to_trip_id, route_id) pair in transfers | CRITICAL | Spec |
| XFL_021 | Invalid (from_trip_id/to_trip_id, stop_id) pair in transfers | HIGH | Interop |
| XFL_022 | location_group_id not found | CRITICAL | Spec |
| XFL_023 | stop_id not found (location_group_stops) | CRITICAL | Spec |
| XFL_024 | location_group_id not found (stop_times) | CRITICAL | Spec |
| XFL_025 | location_id not found (locations.geojson) | CRITICAL | Spec |
| XFL_031 | ID clash: stop_id, locations.geojson id and location_group_id share one namespace | CRITICAL | Spec |
| XFL_032 | location_groups.txt has an empty location_group_id | CRITICAL | Spec |
| XFL_033 | location_group_stops has an empty location_group_id | CRITICAL | Spec |
| XFL_034 | location_group_stops has an empty stop_id | CRITICAL | Spec |
| XFL_027 | route cemv=2 but applicable contactless product | INFO | Interop |
| XFL_028 | agency cemv=1 but no contactless media | INFO | Quality |
| XFL_029 | route cemv=1 but no contactless media | INFO | Quality |
| XFL_030 | contactless media but no cemv=1 | INFO | Quality |

## OPR — Operational Consistency

| Rule | Title | Severity | Class |
|---|---|---|---|
| OPR_001 | Route headway too long | MEDIUM | Analytics |
| OPR_003 | Trip bunching (minimum headway too small) | LOW | Analytics |
| OPR_004 | No weekend service | INFO | Analytics |
| OPR_005 | Unusual service frequency | INFO | Analytics |
| OPR_006 | Trip has too few stops (not functional) | HIGH | Analytics |
| OPR_007 | Repeated stop pattern within trip | INFO | Analytics |
| OPR_008 | Excessive speed in multiple segments | INFO | Analytics |
| OPR_009 | Night trip start time too late | INFO | Analytics |
| OPR_010 | Route accessibility or bicycle policy conflicts | MEDIUM | Analytics |
| OPR_011 | Service has no active days | HIGH | Analytics |
| OPR_012 | Service gap | MEDIUM | Analytics |
| OPR_013 | Route operates in one direction only (no return direction) | INFO | Analytics |
| OPR_014 | Average transfer time too long | MEDIUM | Analytics |
| OPR_015 | Route operates with a single shape only | INFO | Analytics |
| OPR_016 | No active service across the entire feed | INFO | Analytics |
| OPR_017 | Trip distance too short | MEDIUM | Analytics |
| OPR_019 | Route calendar overlap (multiple services on same day) | INFO | Analytics |
| OPR_020 | Route exception day overlap | LOW | Analytics |
| OPR_021 | Calendar override conflict: override and base simultaneously active | HIGH | Analytics |
| OPR_022 | Calendar override not applied: base service running on override day | HIGH | Analytics |
| OPR_023 | Calendar override gap: no service active within window | MEDIUM | Analytics |
| OPR_024 | Route has an extreme trip count | INFO | Analytics |
| OPR_025 | Feed average trip duration under 60 seconds | HIGH | Analytics |

## GEO — Geographic / Spatial

| Rule | Title | Severity | Class |
|---|---|---|---|
| GEO_002 | Stop too far from feed median | HIGH | Analytics |
| GEO_006 | Large jump in shape | HIGH | Analytics |
| GEO_007 | Critical jump in shape (3× threshold) | HIGH | Analytics |
| GEO_009 | Stop too far from shape route | HIGH | Quality |
| GEO_012 | Stop cluster (stops too close together) | MEDIUM | Analytics |
| GEO_013 | Feed geographic coverage summary | INFO | Analytics |
| GEO_014 | Feed geographic coverage too wide | INFO | Analytics |
| GEO_015 | Stop coordinates outside Japan bounds (feed_lang: ja) | MEDIUM | Quality |
| GEO_016 | Stop at or near Null Island (\|lat\|<0.1 and \|lon\|<0.1) | HIGH | Quality |
| GEO_017 | Shape point at or near Null Island | HIGH | Quality |
| GEO_018 | All feed stops within 200m radius (possible test data) | HIGH | Analytics |
| GEO_019 | Stop has integer (zero-precision) coordinates | MEDIUM | Quality |
| GEO_020 | Shape is degenerate — all points at the same location | HIGH | Quality |
| GEO_021 | More than 30% of stops share coordinates (systematic issue) | HIGH | Analytics |
| GEO_022 | Stop latitude near a pole (\|lat\| > 89) | HIGH | Quality |

## DQ — Data Quality / User Experience

| Rule | Title | Severity | Class |
|---|---|---|---|
| DQ_003 | Route description missing | INFO | Quality |
| DQ_004 | Route URL missing | INFO | Quality |
| DQ_005 | No valid service period | HIGH | Quality |
| DQ_005b | No trip has stop times | HIGH | Quality |
| DQ_005c | High proportion of stops without coordinates | HIGH | Quality |
| DQ_006 | High proportion of trips without shapes | HIGH | Quality |
| DQ_009 | No stop times in trips | INFO | Quality |
| DQ_010 | Agency not used by any route | INFO | Quality |
| DQ_011 | Only one stop exists | LOW | Quality |
| DQ_012 | Too many agencies, agency_id not used | LOW | Quality |
| DQ_013 | Too few trips | INFO | Analytics |
| DQ_016 | Extra whitespace in field value | MEDIUM | Quality |
| DQ_017 | Suspicious coordinate value | INFO | Quality |
| DQ_018 | All-caps value in recommended field | MEDIUM | Quality |
| DQ_019 | All-lowercase value in recommended field | MEDIUM | Quality |
| DQ_020 | Recommended field missing or empty | LOW | Quality |
| DQ_021 | Primary key duplicate (duplicate_key) | HIGH | Spec |
| DQ_022 | More than 80% of stops share the same stop_name | HIGH | Quality |

## VAT — Entity Analytics Detection

| Rule | Title | Severity | Class |
|---|---|---|---|
| VAT_001 | Route shape similarity (likely duplicate route) | MEDIUM | Analytics |
| VAT_002 | Transfer hub undefined — many routes pass but no transfers defined | INFO | Analytics |
| VAT_003 | Trip duration statistical outlier | LOW | Analytics |
| VAT_005 | Isolated stop cluster — stops disconnected from main network component | MEDIUM | Analytics |
| VAT_006 | Service density imbalance — single route accounts for large proportion of feed trips | INFO | Analytics |
| VAT_007 | Terminal transfer missing — another route serves the terminus but no transfer defined | INFO | Analytics |
| VAT_008 | Same shape used by more than 30% of routes | INFO | Analytics |
