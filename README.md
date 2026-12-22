# Tech Dataset
[![CI](https://github.com/kleinnconrad/dataset.technology/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/kleinnconrad/dataset.technology/actions/workflows/ci.yml)

A long-term dataset of the technology world for trend analysis and prediction over 15 to 20 years. It covers AI and machine learning, software development, data, IT infrastructure, networking, security, hardware and emerging technologies. A pipeline in GitHub Actions runs twice a week (Tuesdays and Fridays) for at most 45 minutes. It collects attention, developer activity, adoption, prices, capabilities, vulnerabilities, standards, internet infrastructure and labor market data from public APIs and open data files, and stores everything as partitioned JSON files in this repository.

The repository [kleinnconrad/dataset.monitoring](https://github.com/kleinnconrad/dataset.monitoring) monitors this dataset together with the other dataset repositories. Its [site](https://kleinnconrad.github.io/dataset.monitoring/), rebuilt once a week, shows whether each pipeline is healthy and up to date, lists the tables with their columns, and runs SQL queries in the browser on the records of the last 14 days; the tables of this dataset are in the schema `technology`.

## Table of Contents
- [Variable Overview](#variable-overview)
- [Dataset Overview](#dataset-overview)
- [Datasets](#datasets)
- [Technology Registry](#technology-registry)
- [Data Model](#data-model)
- [Example Records](#example-records)
- [Sources and Fetch Rules](#sources-and-fetch-rules)
- [Pipeline](#pipeline)
- [Data Files](#data-files)
- [Workflows](#workflows)
- [Configuration](#configuration)
- [Running Locally](#running-locally)
- [Continuous Integration](#continuous-integration)
- [Setup](#setup)
- [License](#license)

## Variable Overview

The table lists the variables that carry content and the dataset (table) that stores them. The datasets `wikipedia_pageviews`, `hackernews_mentions`, `stackoverflow_questions`, `github_repositories`, `package_downloads`, `docker_image_pulls` and `release_cycles` hold values of a technology of the [registry](#technology-registry), linked by `technology_id`. Maps are shown with one or two entries of one record. Not listed are the fields that every record has, ids that link the datasets, the identifiers of the technologies and items at the sources (Wikidata ids, Stack Overflow tags, repositories, packages, images, Hacker News terms, product slugs, story ids, DOIs), codes of the providers, URLs, coverage dates, quality flags and the bookkeeping of revisions and listings; all fields are in the [Data Model](#data-model).

| Variable | Table | Description | Example |
|---|---|---|---|
| `name` | `technologies` | Name of the technology | `Kubernetes` |
| `domain` | `technologies` | Domain of the category, e.g. `ai_ml` or `security` | `it_infrastructure` |
| `category` | `technologies` | Category of the technology within its domain | `container_platform` |
| `daily_views` | `wikipedia_pageviews` | Views by people per day of the English Wikipedia article of a technology | `{"2026-10-23": 1148, "2026-10-24": 719}` |
| `created_at` | `hackernews_stories` | Time the story was posted (UTC) | `2026-10-20T13:18:07Z` |
| `title` | `hackernews_stories` | Title of the story | `Tsrs: A Port of TypeScript to Rust` |
| `domain` | `hackernews_stories` | Host of the linked URL | `blog.cloudflare.com` |
| `story_type` | `hackernews_stories` | Type of the post: story, ask_hn, show_hn or launch_hn | `story` |
| `points` | `hackernews_stories` | Points at observation, at least two days after posting | `432` |
| `comments` | `hackernews_stories` | Number of comments at observation | `213` |
| `technology_ids` | `hackernews_stories` | Technologies of the registry named in the title | `["rust", "typescript"]` |
| `weekly_stories` | `hackernews_mentions` | Stories per week with a term of a technology in the title | `{"2026-10-05": 83, "2026-10-12": 78}` |
| `weekly_comments` | `hackernews_mentions` | Comments per week that contain a term of a technology | `{"2026-10-05": 113, "2026-10-12": 165}` |
| `weekly_questions` | `stackoverflow_questions` | New questions per week with a tag of a technology | `{"2026-10-05": 1, "2026-10-12": 0}` |
| `total_questions` | `stackoverflow_questions` | Questions with the tag at observation | `23809` |
| `stars` | `github_repositories` | Stars of a repository of a technology | `128620` |
| `forks` | `github_repositories` | Number of forks | `46766` |
| `open_issues` | `github_repositories` | Open issues and pull requests | `3223` |
| `watchers` | `github_repositories` | Users watching the repository | `3243` |
| `size_kb` | `github_repositories` | Size of the repository in KB | `1537306` |
| `primary_language` | `github_repositories` | Main language of the repository | `Go` |
| `repo_license` | `github_repositories` | License of the repository (SPDX id) | `Apache-2.0` |
| `topics` | `github_repositories` | Topics of the repository | `["cncf", "containers", "go", "kubernetes"]` |
| `created_at` | `github_repositories` | Creation time of the repository (UTC) | `2014-06-06T22:56:04Z` |
| `pushed_at` | `github_repositories` | Time of the latest push (UTC) | `2026-10-24T15:00:02Z` |
| `archived` | `github_repositories` | Repository is archived (read-only) | `false` |
| `contributors` | `github_repositories` | Contributors including anonymous ones | `5968` |
| `commits_last_4_weeks` | `github_repositories` | Commits to the default branch in the last 4 weeks | `834` |
| `commits_last_52_weeks` | `github_repositories` | Commits to the default branch in the last 52 weeks | `8765` |
| `latest_release_tag` | `github_repositories` | Tag of the latest release | `v1.37.1` |
| `latest_release_at` | `github_repositories` | Publication time of the latest release (UTC) | `2026-09-23T19:13:17Z` |
| `ecosystem` | `package_downloads` | Package registry: npm, pypi or crates | `pypi` |
| `daily_downloads` | `package_downloads` | Downloads per day of a package of a technology | `{"2026-10-22": 2070007, "2026-10-23": 2720014}` |
| `pull_count` | `docker_image_pulls` | Pulls of a container image of a technology since its creation | `12031349706` |
| `star_count` | `docker_image_pulls` | Stars of the image | `15039` |
| `last_updated` | `docker_image_pulls` | Time of the latest push to the image (UTC) | `2026-10-23T07:08:42.186040Z` |
| `cycle` | `release_cycles` | Release cycle of a product, e.g. 3.13 or 22.04 | `24.04` |
| `codename` | `release_cycles` | Codename of the cycle | `Noble Numbat` |
| `release_date` | `release_cycles` | Release date of the cycle | `2024-04-25` |
| `is_lts` | `release_cycles` | Cycle has long-term support | `true` |
| `lts_from` | `release_cycles` | Start of long-term support | `2024-10-29` |
| `active_support_until` | `release_cycles` | End of active support (bug fixes) | `2029-05-31` |
| `eol_date` | `release_cycles` | End of life (end of security support) | `2029-05-31` |
| `is_eol` | `release_cycles` | End of life reached at observation | `false` |
| `extended_support_until` | `release_cycles` | End of paid extended support | `2034-04-25` |
| `is_maintained` | `release_cycles` | Cycle maintained at observation | `true` |
| `latest_version` | `release_cycles` | Latest release of the cycle at observation | `24.04.5` |
| `latest_release_date` | `release_cycles` | Release date of the latest release | `2026-09-10` |
| `model_key` | `llm_prices` | Offering (a model at a provider) in the LiteLLM price list | `azure/gpt-5.5` |
| `provider` | `llm_prices` | Provider or platform that sells the offering | `azure` |
| `mode` | `llm_prices` | Kind of offering: chat, completion, responses or embedding | `chat` |
| `input_price_usd_per_mtok` | `llm_prices` | USD per million input tokens | `5.0` |
| `output_price_usd_per_mtok` | `llm_prices` | USD per million output tokens | `30.0` |
| `cached_input_price_usd_per_mtok` | `llm_prices` | USD per million cached input tokens (cache read) | `0.5` |
| `batch_input_price_usd_per_mtok` | `llm_prices` | USD per million input tokens in batch processing | `2.5` |
| `batch_output_price_usd_per_mtok` | `llm_prices` | USD per million output tokens in batch processing | `15.0` |
| `max_input_tokens` | `llm_prices` | Maximum input tokens (context window) | `922000` |
| `max_output_tokens` | `llm_prices` | Maximum output tokens per request | `128000` |
| `supports_function_calling` | `llm_prices` | Supports function (tool) calling | `true` |
| `supports_vision` | `llm_prices` | Accepts image input | `true` |
| `supports_reasoning` | `llm_prices` | Supports a reasoning mode | `true` |
| `supports_prompt_caching` | `llm_prices` | Supports prompt caching | `true` |
| `supports_web_search` | `llm_prices` | Supports built-in web search | `true` |
| `deprecation_date` | `llm_prices` | Announced deprecation date of the offering | `2027-10-26` |
| `model_name` | `ai_models` | Name of the AI model at Epoch AI | `Llama 3.1-405B` |
| `organization` | `ai_models` | Developing organizations as written by Epoch AI | `Meta AI` |
| `organization_categories` | `ai_models` | Categories of the developers, e.g. Industry or Academia | `["Industry"]` |
| `countries` | `ai_models` | Countries of the developing organizations | `["United States of America"]` |
| `publication_date` | `ai_models` | Publication or release date | `2024-07-23` |
| `domains` | `ai_models` | Domains of the model, e.g. Language or Vision | `["Language"]` |
| `tasks` | `ai_models` | Tasks of the model | `["Language modeling/generation", "Question answering"]` |
| `notability_criteria` | `ai_models` | Criteria for which Epoch AI counts the model as notable | `["SOTA improvement", "Training cost"]` |
| `frontier_model` | `ai_models` | Frontier model according to Epoch AI; null otherwise | `true` |
| `parameters` | `ai_models` | Number of parameters | `405000000000.0` |
| `training_compute_flop` | `ai_models` | Training compute in FLOP | `3.8e+25` |
| `training_dataset_size` | `ai_models` | Size of the training data (tokens or data points) | `15600000000000.0` |
| `training_time_hours` | `ai_models` | Training time in hours | `2142.0` |
| `training_hardware` | `ai_models` | Hardware used for training | `["NVIDIA H100 SXM5 80GB"]` |
| `hardware_quantity` | `ai_models` | Number of hardware units used for training | `16384.0` |
| `training_compute_cost_usd_2023` | `ai_models` | Estimated cost of the training compute in 2023 USD | `52885433.95402246` |
| `training_power_draw_watts` | `ai_models` | Estimated power draw of the training hardware in watts | `22622532.159299146` |
| `finetune_compute_flop` | `ai_models` | Fine-tuning compute in FLOP | `7.04e+21` |
| `post_training_compute_flop` | `ai_models` | Post-training compute in FLOP | `9.4e+22` |
| `compute_estimation_method` | `ai_models` | How the training compute was determined | `Reported,Operation counting` |
| `confidence` | `ai_models` | Confidence of Epoch AI in the estimates | `Confident` |
| `model_accessibility` | `ai_models` | Access to the model, e.g. API access or open weights | `Open weights (restricted use)` |
| `open_weights` | `ai_models` | Model weights are published | `true` |
| `training_code_accessibility` | `ai_models` | Access to the training code | `Open (restricted use)` |
| `base_model` | `ai_models` | Model that this model was fine-tuned from | `EXAONE 3.5 32B` |
| `hardware_name` | `ml_hardware` | Name of the accelerator at Epoch AI | `NVIDIA H100 SXM5 80GB` |
| `manufacturer` | `ml_hardware` | Manufacturer | `NVIDIA` |
| `hardware_type` | `ml_hardware` | Type, e.g. GPU or TPU | `GPU` |
| `release_date` | `ml_hardware` | Release date | `2022-09-20` |
| `release_price_usd` | `ml_hardware` | Price at release in USD | `33600.0` |
| `fp64_flops` | `ml_hardware` | Double precision (FP64) performance in FLOP/s | `33450000000000.0` |
| `fp32_flops` | `ml_hardware` | Single precision (FP32) performance in FLOP/s | `66910000000000.0` |
| `tf32_flops` | `ml_hardware` | TensorFloat-32 performance in FLOP/s | `494700000000000.0` |
| `fp16_flops` | `ml_hardware` | Half precision (FP16) performance in FLOP/s | `133800000000000.0` |
| `tensor_fp16_bf16_flops` | `ml_hardware` | Tensor core FP16/BF16 performance in FLOP/s | `989500000000000.0` |
| `fp8_flops` | `ml_hardware` | FP8 performance in FLOP/s | `1979000000000000.0` |
| `fp4_flops` | `ml_hardware` | FP4 performance in FLOP/s | `1.5e+16` |
| `int8_ops` | `ml_hardware` | INT8 performance in OP/s | `1979000000000000.0` |
| `int4_ops` | `ml_hardware` | INT4 performance in OP/s | `1.5e+16` |
| `memory_bytes` | `ml_hardware` | Memory capacity in bytes | `80000000000.0` |
| `memory_bandwidth_bytes_per_s` | `ml_hardware` | Memory bandwidth in bytes per second | `3350000000000.0` |
| `intranode_bandwidth_bytes_per_s` | `ml_hardware` | Bandwidth between the accelerators of a node in bytes per second | `900000000000.0` |
| `internode_bandwidth_bits_per_s` | `ml_hardware` | Bandwidth between nodes in bits per second | `400000000000.0` |
| `tdp_watts` | `ml_hardware` | Thermal design power in watts | `700.0` |
| `foundry` | `ml_hardware` | Chip manufacturer (foundry) | `TSMC` |
| `process_size_nm` | `ml_hardware` | Process size in nanometers | `5.0` |
| `transistors_millions` | `ml_hardware` | Number of transistors in millions | `80000.0` |
| `die_size_mm2` | `ml_hardware` | Die size in square millimeters | `814.0` |
| `ml_models` | `ml_hardware` | Models in the Epoch AI database trained on the hardware | `["GPT-5.5", "Inkling", "Inkling-Small"]` |
| `display_name` | `ai_capability_scores` | Display name of the model | `Llama 3.1-405B` |
| `eci` | `ai_capability_scores` | Epoch Capabilities Index score | `128.77` |
| `eci_ci_low` | `ai_capability_scores` | Lower bound of the confidence interval of the score | `124.44` |
| `eci_ci_high` | `ai_capability_scores` | Upper bound of the confidence interval of the score | `130.61` |
| `model_date` | `ai_capability_scores` | Release date of the model as used by Epoch AI | `2024-07-23` |
| `organization` | `ai_capability_scores` | Developing organization | `Meta AI` |
| `country` | `ai_capability_scores` | Country of the developing organization | `United States of America` |
| `model_accessibility` | `ai_capability_scores` | Access to the model, e.g. API access or open weights | `Open weights (restricted use)` |
| `accessibility_group` | `ai_capability_scores` | Open weights, closed weights or other | `Open weights` |
| `repo_type` | `huggingface_repos` | Type of the repository: model or dataset | `model` |
| `repo_id` | `huggingface_repos` | Repository on the Hugging Face Hub (organization/name) | `Qwen/Qwen3-4B` |
| `organization` | `huggingface_repos` | Organization that owns the repository | `Qwen` |
| `created_at` | `huggingface_repos` | Creation time of the repository (UTC) | `2025-04-27T03:41:29Z` |
| `pipeline_tag` | `huggingface_repos` | Task of a model | `text-generation` |
| `library_name` | `huggingface_repos` | Library of a model | `transformers` |
| `repo_license` | `huggingface_repos` | License tag of the repository | `apache-2.0` |
| `base_models` | `huggingface_repos` | Base models of a fine-tuned, quantized, adapted or merged model | `["Qwen/Qwen3-4B-Base"]` |
| `base_model_relation` | `huggingface_repos` | Relation to the base models, e.g. finetune or quantized | `finetune` |
| `parameters` | `huggingface_repos` | Parameters of a model from its safetensors files | `4022468096` |
| `gated` | `huggingface_repos` | Access gating: false, auto or manual | `false` |
| `rank` | `huggingface_repo_stats` | Rank by 30-day downloads among all public repositories of the type | `22` |
| `downloads_30d` | `huggingface_repo_stats` | Downloads in the last 30 days | `11268043` |
| `downloads_all_time` | `huggingface_repo_stats` | Downloads since the creation of the repository | `92966698` |
| `likes` | `huggingface_repo_stats` | Number of likes | `771` |
| `trending_score` | `huggingface_repo_stats` | Trending score of the Hub | `4.0` |
| `models` | `huggingface_hub_totals` | Public models on the Hub | `3185648` |
| `datasets` | `huggingface_hub_totals` | Public datasets on the Hub | `1105148` |
| `spaces` | `huggingface_hub_totals` | Public Spaces on the Hub | `1509059` |
| `user_repos_in_top_models` | `huggingface_hub_totals` | Repositories of users (not organizations) among the tracked top models | `106` |
| `user_repos_in_top_datasets` | `huggingface_hub_totals` | Repositories of users (not organizations) among the tracked top datasets | `89` |
| `category_name` | `arxiv_submissions` | Subject category of arXiv | `Machine Learning` |
| `weekly_submissions` | `arxiv_submissions` | New submissions per week, including cross-lists | `{"2026-09-28": 2345, "2026-10-05": 1785}` |
| `published_date` | `cve_daily_counts` | Day on which the NVD published the CVE records | `2026-10-22` |
| `cves` | `cve_daily_counts` | CVE records published that day, including rejected ones | `494` |
| `rejected` | `cve_daily_counts` | Records with the status Rejected | `2` |
| `by_status` | `cve_daily_counts` | Records per NVD analysis status | `{"Awaiting Analysis": 170, "Deferred": 201}` |
| `by_cvss_v3_severity` | `cve_daily_counts` | Records per CVSS v3.x base severity | `{"CRITICAL": 57, "HIGH": 141}` |
| `by_cvss_v4_severity` | `cve_daily_counts` | Records per CVSS v4.0 base severity | `{"CRITICAL": 21, "HIGH": 90}` |
| `unscored` | `cve_daily_counts` | Records without a CVSS v3.x or v4.0 score | `15` |
| `nvd_scored` | `cve_daily_counts` | Records with a CVSS score from the NVD itself | `0` |
| `by_cwe` | `cve_daily_counts` | Records per weakness (CWE id) | `{"CWE-79": 44, "CWE-862": 38}` |
| `by_vendor` | `cve_daily_counts` | Records per vendor of the affected products | `{"drupal": 72, "mongodb": 13}` |
| `with_exploit_reference` | `cve_daily_counts` | Records with a reference tagged Exploit | `0` |
| `kev_listed` | `cve_daily_counts` | Records already in the CISA Known Exploited Vulnerabilities catalog | `1` |
| `cve_id` | `known_exploited_vulnerabilities` | CVE id of the vulnerability | `CVE-2021-44228` |
| `vendor_project` | `known_exploited_vulnerabilities` | Vendor or project as written by CISA | `Apache` |
| `product` | `known_exploited_vulnerabilities` | Product as written by CISA | `Log4j2` |
| `vulnerability_name` | `known_exploited_vulnerabilities` | Short name of the vulnerability given by CISA | `Apache Log4j2 Remote Code Execution Vulnerability` |
| `date_added` | `known_exploited_vulnerabilities` | Day on which CISA added the vulnerability to the catalog | `2021-12-10` |
| `due_date` | `known_exploited_vulnerabilities` | Remediation deadline for US federal agencies | `2021-12-24` |
| `known_ransomware_use` | `known_exploited_vulnerabilities` | Known use in ransomware campaigns; false if unknown | `true` |
| `cwe_ids` | `known_exploited_vulnerabilities` | Weaknesses (CWE ids) named by CISA | `["CWE-20", "CWE-400", "CWE-502"]` |
| `cve_published_at` | `known_exploited_vulnerabilities` | Publication time of the CVE record in the NVD (UTC) | `2021-12-10T10:15:09Z` |
| `cvss_base_score` | `known_exploited_vulnerabilities` | CVSS base score (v3.x, else v4.0) at the first observation | `10.0` |
| `cvss_version` | `known_exploited_vulnerabilities` | CVSS version of the score | `3.1` |
| `cvss_source` | `known_exploited_vulnerabilities` | Source of the score: nvd or other | `nvd` |
| `rfc_number` | `rfcs` | Number of the RFC | `8446` |
| `title` | `rfcs` | Title of the RFC | `The Transport Layer Security (TLS) Protocol Version 1.3` |
| `publication_year` | `rfcs` | Year of publication | `2018` |
| `publication_month` | `rfcs` | Month of publication (1 to 12) | `8` |
| `page_count` | `rfcs` | Number of pages | `160` |
| `author_count` | `rfcs` | Number of authors (names are not stored) | `1` |
| `current_status` | `rfcs` | Current status, e.g. PROPOSED STANDARD or HISTORIC | `PROPOSED STANDARD` |
| `publication_status` | `rfcs` | Status at publication | `PROPOSED STANDARD` |
| `stream` | `rfcs` | Stream: IETF, IRTF, IAB, INDEPENDENT, Editorial or Legacy | `IETF` |
| `area` | `rfcs` | Current IETF area of the working group | `sec` |
| `working_group` | `rfcs` | Acronym of the working group | `tls` |
| `keywords` | `rfcs` | Keywords of the RFC | `["FTP"]` |
| `obsoletes` | `rfcs` | Documents that this RFC obsoletes | `["RFC5077", "RFC5246", "RFC6961"]` |
| `obsoleted_by` | `rfcs` | Documents that obsolete this RFC | `["RFC9846"]` |
| `updates` | `rfcs` | Documents that this RFC updates | `["RFC5705", "RFC6066"]` |
| `updated_by` | `rfcs` | Documents that update this RFC | `["RFC8996"]` |
| `is_also` | `rfcs` | Series memberships, e.g. BCP14 or STD7 | `["STD97"]` |
| `draft` | `rfcs` | Internet-Draft from which the RFC was published | `draft-ietf-tls-tls13-28` |
| `has_errata` | `rfcs` | Errata are reported for the RFC | `true` |
| `scope` | `ietf_draft_activity` | Drafts counted: all, by group type or by IETF area | `group_type:wg` |
| `weekly_new_drafts` | `ietf_draft_activity` | First versions (revision 00) submitted per week | `{"2026-10-05": 4, "2026-10-12": 4}` |
| `weekly_revisions` | `ietf_draft_activity` | Draft versions of any revision submitted per week | `{"2026-10-05": 69, "2026-10-12": 116}` |
| `registry` | `ip_address_delegations` | Regional internet registry | `ripencc` |
| `country` | `ip_address_delegations` | Country of the resource holders (ISO 3166-1 alpha-2); ZZ if not delegated | `DE` |
| `status` | `ip_address_delegations` | Status of the resources: assigned, available or reserved | `assigned` |
| `ipv4_addresses` | `ip_address_delegations` | Number of IPv4 addresses | `126279808` |
| `ipv4_ranges` | `ip_address_delegations` | Number of IPv4 ranges | `10815` |
| `ipv6_slash32_equivalents` | `ip_address_delegations` | IPv6 address space in units of /32 prefixes | `24386.0128326416` |
| `ipv6_prefixes` | `ip_address_delegations` | Number of IPv6 prefixes | `3106` |
| `asns` | `ip_address_delegations` | Number of AS numbers | `3252` |
| `asn_ranges` | `ip_address_delegations` | Number of AS number ranges | `3252` |
| `ip_version` | `bgp_routing_table` | IP version of the routing table: 4 or 6 | `6` |
| `daily_prefixes` | `bgp_routing_table` | Announced prefixes in the global routing table per day | `{"2026-10-23": 259660, "2026-10-24": 259597}` |
| `daily_ases` | `bgp_routing_table` | Origin autonomous systems per day | `{"2026-10-23": 37861, "2026-10-24": 37864}` |
| `economy` | `ipv6_adoption` | Economy (ISO 3166-1 alpha-2), or XA for the world | `DE` |
| `daily_capable_pct` | `ipv6_adoption` | Share of users that can use IPv6, in percent per day | `{"2026-10-21": 73.6498, "2026-10-22": 73.5147}` |
| `daily_preferred_pct` | `ipv6_adoption` | Share of users that prefer IPv6 to IPv4, in percent per day | `{"2026-10-21": 70.8261, "2026-10-22": 70.7613}` |
| `daily_samples` | `ipv6_adoption` | Number of measurements per day | `{"2026-10-21": 470976, "2026-10-22": 462743}` |
| `statistic` | `market_shares` | Measured market: os, desktop_os, mobile_os, browser, search_engine, platform or ai_chatbot | `ai_chatbot` |
| `region` | `market_shares` | ww for worldwide, or a country (ISO 3166-1 alpha-2) | `ww` |
| `monthly_shares` | `market_shares` | Share in percent per category per month | `{"2026-08-01": {"ChatGPT": 79.4, "Google Gemini": 10.93}}` |
| `list_edition` | `supercomputer_lists` | Edition of the TOP500 list (June or November) | `2026-06-01` |
| `systems` | `supercomputer_lists` | Number of systems in the list | `500` |
| `total_rmax_tflops` | `supercomputer_lists` | Sum of the LINPACK performance (Rmax) of all systems in TFlop/s | `18732742.1618` |
| `rank1_rmax_tflops` | `supercomputer_lists` | Rmax of the first system in TFlop/s | `2198400.0` |
| `rank500_rmax_tflops` | `supercomputer_lists` | Rmax of the last system (entry level) in TFlop/s | `2661.46` |
| `rank1_system` | `supercomputer_lists` | Name of the first system | `LineShine` |
| `rank1_country` | `supercomputer_lists` | Country of the first system | `China` |
| `total_cores` | `supercomputer_lists` | Sum of the cores of all systems | `152702044` |
| `total_power_kw` | `supercomputer_lists` | Sum of the power of the systems that report it, in kW | `415879.8` |
| `systems_with_power` | `supercomputer_lists` | Number of systems that report their power | `200` |
| `systems_by_country` | `supercomputer_lists` | Number of systems per country | `{"United States": 161, "Germany": 41}` |
| `rmax_by_country_tflops` | `supercomputer_lists` | Sum of Rmax per country in TFlop/s | `{"United States": 7031438.87, "Germany": 1402709.48}` |
| `systems_by_manufacturer` | `supercomputer_lists` | Number of systems per manufacturer | `{"Lenovo": 130, "HPE": 119}` |
| `systems_with_accelerator` | `supercomputer_lists` | Systems with accelerators; null if the list does not state them | `null` |
| `metric` | `web_metrics` | Metric of the HTTP Archive reports, e.g. HTTPS share or page weight | `pctHttps` |
| `client` | `web_metrics` | Crawled page variant: desktop or mobile | `mobile` |
| `unit` | `web_metrics` | Unit of the values, e.g. percent or KB | `percent` |
| `monthly_values` | `web_metrics` | Value per crawl (key: crawl date) | `{"2026-09-01": 99.33, "2026-10-01": 99.41}` |
| `country` | `job_postings` | Country (ISO 3166-1 alpha-2), or EA for the euro area | `DE` |
| `category` | `job_postings` | Occupational category, or total or new postings | `Software Development` |
| `seasonally_adjusted` | `job_postings` | Index is seasonally adjusted | `true` |
| `daily_index` | `job_postings` | Index of job postings on Indeed per day (1 February 2020 = 100) | `{"2026-10-15": 47.42, "2026-10-16": 47.69}` |
| `country` | `ai_job_postings` | Country (ISO 3166-1 alpha-2) | `DE` |
| `daily_share_pct` | `ai_job_postings` | Share of postings that mention AI, in percent per day (7-day average) | `{"2026-09-29": 5.73688552750117, "2026-09-30": 5.74163012331981}` |
| `indicator_name` | `world_bank_indicators` | Name of the World Bank indicator | `Individuals using the Internet (% of population)` |
| `country_name` | `world_bank_indicators` | Country or aggregate | `Germany` |
| `is_aggregate` | `world_bank_indicators` | Region, income group or other aggregate | `false` |
| `values` | `world_bank_indicators` | Value per year; later revisions hold only the changed years | `{"2023": 92.4763763, "2024": 93.49999579}` |
| `indicator_label` | `eurostat_indicators` | Label of the Eurostat indicator | `Enterprises using paid cloud computing services used over the internet` |
| `unit` | `eurostat_indicators` | Unit, e.g. PC_ENT (percentage of enterprises) | `PC_ENT` |
| `geo` | `eurostat_indicators` | Country (Eurostat code, EL for Greece) or EU27_2020 | `DE` |
| `values` | `eurostat_indicators` | Value per year | `{"2023": 47.0, "2025": 53.91}` |

## Dataset Overview
<!-- DATASET_OVERVIEW_START -->
**Last updated:** 2026-12-22 08:09 UTC

| Dataset | Records | Items | Files | Observed | Content |
|---|---|---|---|---|---|
| `technologies` | 318 | 318 | 3 | 2026-10-25 to 2026-12-04 | A tracked technology of the registry, recorded when the entry appears or changes. |
| `wikipedia_pageviews` | 910 | 910 | 3 | 2026-10-25 to 2026-12-22 | Daily views of the English Wikipedia article of a technology. |
| `release_cycles` | 2,724 | 2,064 | 9 | 2026-10-25 to 2026-12-22 | One release cycle of a product at endoflife.date, recorded when it appears or changes. |
| `stackoverflow_questions` | 1,285 | 1,285 | 11 | 2026-10-25 to 2026-12-22 | Weekly counts of new Stack Overflow questions with a tag of a technology, and the total of the tag. |
| `github_repositories` | 1,377 | 1,377 | 9 | 2026-10-25 to 2026-12-22 | Popularity and activity of a GitHub repository of a technology at the time of observation. |
| `package_downloads` | 1,706 | 1,706 | 18 | 2026-10-25 to 2026-12-22 | Daily downloads of a package of a technology from its registry (npm, PyPI or crates.io). |
| `docker_image_pulls` | 576 | 576 | 9 | 2026-10-25 to 2026-12-22 | Cumulative pulls and stars of a container image on Docker Hub at the time of observation. |
| `cve_daily_counts` | 65 | 65 | 17 | 2026-10-25 to 2026-12-22 | Counts of the CVE records that the NVD published on one day, by status, severity, weakness and vendor, as observed after the day ended. |
| `known_exploited_vulnerabilities` | 1,869 | 1,863 | 18 | 2026-10-25 to 2026-12-22 | A vulnerability in the CISA Known Exploited Vulnerabilities catalog, recorded when it is added or changes. |
| `rfcs` | 9,974 | 9,885 | 9 | 2026-10-25 to 2026-12-22 | An RFC in the index of the RFC Editor, recorded when it appears or its status or relations change. |
| `ietf_draft_activity` | 33 | 33 | 3 | 2026-10-25 to 2026-12-22 | Weekly counts of Internet-Draft submissions in the IETF Datatracker, for all drafts or by group type or area. |
| `world_bank_indicators` | 6,315 | 4,328 | 3 | 2026-10-25 to 2026-12-22 | Values of a World Bank development indicator for one country or aggregate. Revision 0 holds all years; later revisions hold only the years whose values were added or changed. |
| `eurostat_indicators` | 252 | 252 | 1 | 2026-10-25 to 2026-10-25 | Annual values of a Eurostat indicator on the digital economy and society for one country or the EU, recorded when they appear or change. |
| `ip_address_delegations` | 401 | 401 | 1 | 2026-10-25 to 2026-10-25 | Internet number resources (IPv4, IPv6, AS numbers) of a regional internet registry per country and status, from the combined statistics of the NRO. |
| `bgp_routing_table` | 4 | 4 | 2 | 2026-10-27 to 2026-11-24 | Daily size of the global BGP routing table for IPv4 or IPv6, as seen from the route collector of bgp.potaroo.net. |
| `ipv6_adoption` | 24 | 24 | 2 | 2026-10-27 to 2026-11-24 | Daily share of users that are IPv6-capable and that prefer IPv6, measured by APNIC Labs, for an economy or the world. |
| `market_shares` | 42 | 42 | 2 | 2026-10-27 to 2026-11-24 | Monthly market shares of operating systems, browsers, search engines, device platforms or AI chatbots measured by StatCounter, for a region. |
| `supercomputer_lists` | 1 | 1 | 1 | 2026-11-24 to 2026-11-24 | Aggregates of one edition of the TOP500 list of supercomputers. |
| `web_metrics` | 20 | 20 | 2 | 2026-10-27 to 2026-11-24 | Monthly metric of the web from the crawls of the HTTP Archive, for desktop or mobile pages. |
| `job_postings` | 390 | 390 | 6 | 2026-10-25 to 2026-12-15 | Daily index of job postings on Indeed for a country and an occupational category (1 February 2020 = 100). |
| `ai_job_postings` | 27 | 27 | 3 | 2026-10-25 to 2026-12-22 | Daily share of job postings on Indeed that mention artificial intelligence, for a country. |
| `llm_prices` | 8,196 | 5,325 | 18 | 2026-10-25 to 2026-12-22 | List prices and limits of one LLM offering (a model at a provider), recorded when it appears or changes. |
| `ai_models` | 3,971 | 3,745 | 9 | 2026-10-25 to 2026-12-22 | An AI model in the Epoch AI database of AI models, recorded when it appears or changes. |
| `ml_hardware` | 193 | 183 | 6 | 2026-10-25 to 2026-12-15 | A machine learning accelerator in the Epoch AI hardware database, recorded when it appears or changes. |
| `ai_capability_scores` | 2,400 | 300 | 9 | 2026-10-25 to 2026-12-22 | The Epoch Capabilities Index (ECI) score of an AI model, recorded when it appears or changes. |
| `arxiv_submissions` | 69 | 69 | 4 | 2026-10-25 to 2026-12-22 | Weekly counts of new arXiv submissions in a subject category, including cross-lists. |
| `hackernews_stories` | 2,731 | 2,731 | 18 | 2026-10-25 to 2026-12-22 | A Hacker News story that reached the point threshold, observed at least two days after it was posted. |
| `hackernews_mentions` | 4,888 | 4,888 | 12 | 2026-10-25 to 2026-12-22 | Weekly counts of Hacker News stories and comments that mention a term of a technology. |
| `huggingface_repos` | 790 | 764 | 9 | 2026-10-25 to 2026-12-22 | Attributes of a model or dataset repository of an organization on the Hugging Face Hub, recorded when it enters the tracked top list or changes. |
| `huggingface_repo_stats` | 4,486 | 4,486 | 9 | 2026-10-25 to 2026-12-22 | Download and like counts of a top model or dataset repository of an organization on the Hugging Face Hub. |
| `huggingface_hub_totals` | 9 | 9 | 9 | 2026-10-25 to 2026-12-22 | Total numbers of models, datasets and Spaces on the Hugging Face Hub. |

**Runs**

- **Latest run:** 2026-12-22 07:29 UTC (normal)
  - `arxiv`: ok (arxiv_submissions 20)
  - `bgp`: deferred; run deadline of 40 minutes reached before the collector started
  - `docker_hub`: ok (docker_image_pulls 64)
  - `epoch_ai`: ok (ai_capability_scores 287, ai_models 34)
  - `eurostat`: deferred; run deadline of 40 minutes reached before the collector started
  - `github_repositories`: ok (github_repositories 157)
  - `hackernews`: ok (hackernews_mentions 528, hackernews_stories 194)
  - `httparchive`: deferred; run deadline of 40 minutes reached before the collector started
  - `huggingface`: ok (huggingface_hub_totals 1, huggingface_repo_stats 484, huggingface_repos 25)
  - `ietf_drafts`: ok (ietf_draft_activity 11)
  - `ipv6_adoption`: deferred; run deadline of 40 minutes reached before the collector started
  - `job_postings`: ok (ai_job_postings 9)
  - `llm_prices`: ok (llm_prices 1,389)
  - `nro`: not_due
  - `package_downloads`: partial (package_downloads 93)
  - `release_cycles`: ok (release_cycles 116)
  - `rfcs`: ok (rfcs 7)
  - `stackoverflow`: partial (stackoverflow_questions 248)
  - `statcounter`: deferred; run deadline of 40 minutes reached before the collector started
  - `technologies`: ok
  - `top500`: deferred; run deadline of 40 minutes reached before the collector started
  - `vulnerabilities`: ok (cve_daily_counts 4, known_exploited_vulnerabilities 12)
  - `wikipedia_pageviews`: ok (wikipedia_pageviews 308)
  - `world_bank`: partial (world_bank_indicators 1,778)

**Technology registry**

- **Active technologies:** 318 in 8 domains

| Domain | Technologies |
|---|---|
| ai ml | 59 |
| data | 34 |
| emerging tech | 20 |
| hardware | 21 |
| it infrastructure | 53 |
| networking | 32 |
| security | 17 |
| software development | 82 |

| Identifier | Technologies with it |
|---|---|
| Wikipedia article | 96.9% (308) |
| Stack Overflow tags | 79.2% (252) |
| GitHub repositories | 43.7% (139) |
| Packages or images | 38.1% (121) |
| endoflife.date product | 29.2% (93) |
| Hacker News terms | 99.4% (316) |

**Fields** (Filled: records with a value that is not null and not empty)

<details>
<summary><code>technologies</code>: 23 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (318) | 318 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (318) | 1 |
| `dataset` | Name of the dataset. | 100.0% (318) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (318) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (318) | 3 |
| `source_id` | Id of the source (API or file). | 100.0% (318) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (318) | 1 |
| `license` | License or terms of the source. | 100.0% (318) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (318) | 1 |
| `technology_id` | Stable id of the technology; the join key of the technology-related datasets. | 100.0% (318) | 318 |
| `name` | Display name. | 100.0% (318) | 318 |
| `domain` | Domain of the category. | 100.0% (318) | 8 |
| `category` | Category of the technology. | 100.0% (318) | 34 |
| `added` | Day on which the technology was added to the registry; start of coverage. | 100.0% (318) | 3 |
| `removed` | Day on which the technology was removed from the registry; end of coverage. | 0.0% (0) | 0 |
| `removed_reason` | Why the technology was removed. | 0.0% (0) | 0 |
| `wikidata_qid` | Wikidata id. | 96.9% (308) | 308 |
| `stackoverflow_tags` | Stack Overflow tags counted for the technology. | 79.2% (252) | 280 |
| `github_repos` | GitHub repositories tracked for the technology (owner/name). | 43.7% (139) | 157 |
| `packages` | Packages and container images tracked for the technology (ecosystem:name). | 38.1% (121) | 184 |
| `endoflife_product` | Product slug at endoflife.date. | 29.2% (93) | 93 |
| `hn_terms` | Terms counted in Hacker News stories and comments. | 99.4% (316) | 529 |
| `github_language` | Language name in GitHub search. | 11.0% (35) | 35 |

</details>

<details>
<summary><code>wikipedia_pageviews</code>: 14 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (910) | 910 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (910) | 1 |
| `dataset` | Name of the dataset. | 100.0% (910) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (910) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (910) | 189 |
| `source_id` | Id of the source (API or file). | 100.0% (910) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (910) | 910 |
| `license` | License or terms of the source. | 100.0% (910) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (910) | 2 |
| `technology_id` | Id of the technology in the registry. | 100.0% (910) | 308 |
| `wikipedia_project` | Wikipedia edition, e.g. en.wikipedia. | 100.0% (910) | 1 |
| `wikipedia_title` | Title of the article at the time of observation. | 100.0% (910) | 309 |
| `wikidata_qid` | Wikidata id of the technology. | 100.0% (910) | 308 |
| `daily_views` | Views by people (agent type user) per day (UTC), for the days since the previous run. | 100.0% (910) | 4,192 |

</details>

<details>
<summary><code>release_cycles</code>: 24 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (2,724) | 2,064 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (2,724) | 9 |
| `dataset` | Name of the dataset. | 100.0% (2,724) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (2,724) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (2,724) | 281 |
| `source_id` | Id of the source (API or file). | 100.0% (2,724) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (2,724) | 93 |
| `license` | License or terms of the source. | 100.0% (2,724) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (2,724) | 2 |
| `technology_id` | Id of the technology in the registry. | 100.0% (2,724) | 93 |
| `product` | Product slug at endoflife.date. | 100.0% (2,724) | 93 |
| `cycle` | Name of the release cycle, e.g. '3.13' or '22.04'. | 100.0% (2,724) | 791 |
| `codename` | Codename of the cycle. | 8.2% (223) | 165 |
| `release_date` | Release date of the cycle. | 100.0% (2,724) | 1,565 |
| `is_lts` | Whether the cycle has long-term support. | 100.0% (2,724) | 2 |
| `lts_from` | Day from which the cycle has long-term support. | 2.2% (60) | 44 |
| `active_support_until` | End of active support (bug fixes); null if not stated. | 35.4% (963) | 578 |
| `eol_date` | End of life (end of security support); null if not stated. | 86.7% (2,363) | 1,425 |
| `is_eol` | Whether the cycle had reached its end of life at the time of observation. | 100.0% (2,724) | 2 |
| `extended_support_until` | End of paid extended support; null if not stated. | 6.0% (163) | 101 |
| `is_maintained` | Whether the cycle was maintained at the time of observation. | 100.0% (2,724) | 2 |
| `latest_version` | Latest release of the cycle at the time of observation. | 88.5% (2,412) | 2,074 |
| `latest_release_date` | Release date of the latest release. | 85.9% (2,339) | 1,228 |
| `is_listed` | False in the record written when the cycle disappeared from the product page. | 100.0% (2,724) | 1 |

</details>

<details>
<summary><code>stackoverflow_questions</code>: 13 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (1,285) | 1,285 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (1,285) | 1 |
| `dataset` | Name of the dataset. | 100.0% (1,285) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (1,285) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (1,285) | 722 |
| `source_id` | Id of the source (API or file). | 100.0% (1,285) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (1,285) | 1,285 |
| `license` | License or terms of the source. | 100.0% (1,285) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (1,285) | 2 |
| `technology_id` | Id of the technology in the registry. | 100.0% (1,285) | 252 |
| `tag` | Stack Overflow tag. | 100.0% (1,285) | 280 |
| `weekly_questions` | Questions created per week (key: Monday of the ISO week, UTC) as counted at the time of observation, for the weeks since the previous run. Deleted questions are not counted. | 100.0% (1,285) | 13 |
| `total_questions` | Number of questions with the tag at the time of observation. | 100.0% (1,285) | 608 |

</details>

<details>
<summary><code>github_repositories</code>: 29 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (1,377) | 1,377 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (1,377) | 1 |
| `dataset` | Name of the dataset. | 100.0% (1,377) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (1,377) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (1,377) | 1,377 |
| `source_id` | Id of the source (API or file). | 100.0% (1,377) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (1,377) | 157 |
| `license` | License or terms of the source. | 100.0% (1,377) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (1,377) | 1 |
| `technology_id` | Id of the technology in the registry. | 100.0% (1,377) | 139 |
| `repo` | Repository as listed in the registry (owner/name). | 100.0% (1,377) | 157 |
| `repo_id` | Numeric repository id at GitHub; stays the same when the repository is renamed or transferred. | 100.0% (1,377) | 157 |
| `full_name` | Current owner/name of the repository at GitHub. | 100.0% (1,377) | 157 |
| `stars` | Number of stars. | 100.0% (1,377) | 1,336 |
| `forks` | Number of forks. | 100.0% (1,377) | 1,252 |
| `open_issues` | Number of open issues and pull requests. | 100.0% (1,377) | 1,036 |
| `watchers` | Number of users watching the repository (subscribers). | 100.0% (1,377) | 808 |
| `size_kb` | Size of the repository in kilobytes as reported by GitHub. | 100.0% (1,377) | 1,229 |
| `primary_language` | Main language of the repository. | 98.1% (1,351) | 30 |
| `repo_license` | SPDX id of the license of the repository; NOASSERTION if GitHub cannot determine it. | 93.5% (1,288) | 11 |
| `topics` | Topics of the repository. | 81.2% (1,118) | 566 |
| `created_at` | Creation time of the repository (UTC). | 100.0% (1,377) | 156 |
| `pushed_at` | Time of the latest push (UTC). | 100.0% (1,377) | 1,234 |
| `archived` | Whether the repository is archived (read-only). | 100.0% (1,377) | 1 |
| `contributors` | Number of contributors including anonymous ones; null if GitHub does not list them, e.g. for very large repositories. | 99.3% (1,368) | 895 |
| `commits_last_4_weeks` | Commits to the default branch in the 4 weeks before the day of observation, without merge commits. | 100.0% (1,377) | 641 |
| `commits_last_52_weeks` | Commits to the default branch in the 52 weeks before the day of observation, without merge commits. | 100.0% (1,377) | 1,120 |
| `latest_release_tag` | Tag of the latest release that is neither a draft nor a prerelease; null if the repository publishes no releases on GitHub. | 83.1% (1,144) | 419 |
| `latest_release_at` | Publication time of the latest release (UTC). | 83.1% (1,144) | 438 |

</details>

<details>
<summary><code>package_downloads</code>: 13 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (1,706) | 1,706 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (1,706) | 1 |
| `dataset` | Name of the dataset. | 100.0% (1,706) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (1,706) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (1,706) | 1,290 |
| `source_id` | Id of the source (API or file). | 100.0% (1,706) | 3 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (1,706) | 485 |
| `license` | License or terms of the source. | 100.0% (1,706) | 3 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (1,706) | 2 |
| `technology_id` | Id of the technology in the registry. | 100.0% (1,706) | 81 |
| `ecosystem` | Package registry. | 100.0% (1,706) | 3 |
| `package` | Package name. | 100.0% (1,706) | 110 |
| `daily_downloads` | Downloads per day (UTC), for the days since the previous run and days that were not available before. PyPI downloads exclude mirrors. | 100.0% (1,706) | 424 |

</details>

<details>
<summary><code>docker_image_pulls</code>: 14 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (576) | 576 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (576) | 1 |
| `dataset` | Name of the dataset. | 100.0% (576) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (576) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (576) | 576 |
| `source_id` | Id of the source (API or file). | 100.0% (576) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (576) | 64 |
| `license` | License or terms of the source. | 100.0% (576) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (576) | 1 |
| `technology_id` | Id of the technology in the registry. | 100.0% (576) | 62 |
| `image` | Image as namespace/repository, e.g. library/postgres. | 100.0% (576) | 64 |
| `pull_count` | Pulls since the image was created. | 100.0% (576) | 576 |
| `star_count` | Number of stars. | 100.0% (576) | 248 |
| `last_updated` | Time of the latest push to the image (UTC). | 100.0% (576) | 471 |

</details>

<details>
<summary><code>cve_daily_counts</code>: 21 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (65) | 65 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (65) | 1 |
| `dataset` | Name of the dataset. | 100.0% (65) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (65) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (65) | 17 |
| `source_id` | Id of the source (API or file). | 100.0% (65) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (65) | 65 |
| `license` | License or terms of the source. | 100.0% (65) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (65) | 1 |
| `published_date` | Day (UTC) on which the NVD published the CVE records. | 100.0% (65) | 65 |
| `cves` | Number of CVE records published that day, including rejected ones; rejected records count only in cves, rejected and by_status. | 100.0% (65) | 62 |
| `rejected` | Records with the status Rejected. | 100.0% (65) | 19 |
| `by_status` | Records per NVD analysis status at the time of observation, e.g. Received, Awaiting Analysis, Deferred, Analyzed. | 100.0% (65) | 7 |
| `by_cvss_v3_severity` | Records per CVSS v3.x base severity (CRITICAL, HIGH, MEDIUM, LOW, NONE), from the NVD's own score where present, else from the score of another source. | 100.0% (65) | 5 |
| `by_cvss_v4_severity` | Records per CVSS v4.0 base severity, chosen in the same way. | 100.0% (65) | 5 |
| `unscored` | Records without a CVSS v3.x or v4.0 score at the time of observation. | 100.0% (65) | 48 |
| `nvd_scored` | Records with a CVSS score from the NVD itself (source nvd@nist.gov). | 100.0% (65) | 8 |
| `by_cwe` | Records per weakness (CWE id, e.g. CWE-79); a record with several weaknesses counts for each. | 100.0% (65) | 501 |
| `by_vendor` | Records per vendor of the affected products, from the CPE configurations of the NVD, or from the free-text CNA data if there are none (including placeholders such as unknown); vendor names in lower case. | 100.0% (65) | 5,417 |
| `with_exploit_reference` | Records with a reference tagged Exploit. | 100.0% (65) | 13 |
| `kev_listed` | Records already in the CISA Known Exploited Vulnerabilities catalog at the time of observation. | 100.0% (65) | 5 |

</details>

<details>
<summary><code>known_exploited_vulnerabilities</code>: 22 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (1,869) | 1,863 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (1,869) | 2 |
| `dataset` | Name of the dataset. | 100.0% (1,869) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (1,869) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (1,869) | 22 |
| `source_id` | Id of the source (API or file). | 100.0% (1,869) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (1,869) | 1 |
| `license` | License or terms of the source. | 100.0% (1,869) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (1,869) | 2 |
| `cve_id` | CVE id. | 100.0% (1,869) | 1,863 |
| `vendor_project` | Vendor or project as written by CISA. | 100.0% (1,869) | 310 |
| `product` | Product as written by CISA. | 100.0% (1,869) | 746 |
| `vulnerability_name` | Short name of the vulnerability given by CISA. | 100.0% (1,869) | 1,505 |
| `date_added` | Day on which CISA added the vulnerability to the catalog. | 100.0% (1,869) | 518 |
| `due_date` | Remediation deadline for US federal agencies. | 100.0% (1,869) | 550 |
| `known_ransomware_use` | True if CISA knows of use in ransomware campaigns; false if this is unknown. | 100.0% (1,869) | 2 |
| `cwe_ids` | Weaknesses (CWE ids) named by CISA. | 90.6% (1,694) | 208 |
| `cve_published_at` | Publication time of the CVE record in the NVD (UTC). | 99.9% (1,868) | 1,599 |
| `cvss_base_score` | CVSS base score at the first observation of the entry (v3.x, else v4.0), from the NVD's own score where present; later revisions repeat it. | 99.9% (1,867) | 55 |
| `cvss_version` | CVSS version of the score. | 99.9% (1,867) | 3 |
| `cvss_source` | nvd if the score is the NVD's own, other for scores of the CNA or other sources. | 99.9% (1,867) | 2 |
| `is_listed` | False in the record written when the vulnerability disappeared from the catalog. | 100.0% (1,869) | 2 |

</details>

<details>
<summary><code>rfcs</code>: 29 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (9,974) | 9,885 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (9,974) | 3 |
| `dataset` | Name of the dataset. | 100.0% (9,974) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (9,974) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (9,974) | 9 |
| `source_id` | Id of the source (API or file). | 100.0% (9,974) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (9,974) | 9,885 |
| `license` | License or terms of the source. | 100.0% (9,974) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (9,974) | 2 |
| `rfc_number` | Number of the RFC. | 100.0% (9,974) | 9,885 |
| `title` | Title of the RFC. | 100.0% (9,974) | 9,243 |
| `publication_year` | Year of publication. | 100.0% (9,974) | 59 |
| `publication_month` | Month of publication (1 to 12). | 100.0% (9,974) | 12 |
| `page_count` | Number of pages. | 100.0% (9,974) | 208 |
| `author_count` | Number of authors. Author names are not stored. | 100.0% (9,974) | 17 |
| `current_status` | Current status, e.g. PROPOSED STANDARD, INFORMATIONAL, HISTORIC. | 100.0% (9,974) | 8 |
| `publication_status` | Status at publication. | 100.0% (9,974) | 8 |
| `stream` | Stream: IETF, IRTF, IAB, INDEPENDENT, Editorial or Legacy. | 100.0% (9,974) | 6 |
| `area` | IETF area of the working group (the current area of the group, not necessarily the area at publication). | 64.6% (6,441) | 16 |
| `working_group` | Acronym of the working group; null for documents without a working group. | 64.7% (6,455) | 532 |
| `keywords` | Keywords of the RFC. | 75.6% (7,545) | 12,305 |
| `obsoletes` | Documents that this RFC obsoletes, e.g. RFC2616. | 12.8% (1,279) | 1,389 |
| `obsoleted_by` | Documents that obsolete this RFC. | 13.9% (1,390) | 1,270 |
| `updates` | Documents that this RFC updates. | 13.3% (1,323) | 1,250 |
| `updated_by` | Documents that update this RFC. | 12.6% (1,259) | 1,302 |
| `is_also` | Series memberships, e.g. BCP14 or STD7. | 4.6% (456) | 370 |
| `draft` | Name of the Internet-Draft the RFC was published from. | 85.3% (8,503) | 8,415 |
| `has_errata` | Whether errata are reported for the RFC. | 100.0% (9,974) | 2 |
| `doi` | DOI of the RFC. | 100.0% (9,974) | 9,885 |

</details>

<details>
<summary><code>ietf_draft_activity</code>: 12 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (33) | 33 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (33) | 1 |
| `dataset` | Name of the dataset. | 100.0% (33) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (33) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (33) | 33 |
| `source_id` | Id of the source (API or file). | 100.0% (33) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (33) | 11 |
| `license` | License or terms of the source. | 100.0% (33) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (33) | 2 |
| `scope` | all, group_type:<type> (wg, individ, rg) or area:<acronym> (the working groups of an IETF area, e.g. area:sec). | 100.0% (33) | 11 |
| `weekly_new_drafts` | First versions (revision 00) submitted per week (key: Monday of the ISO week, UTC), for the weeks since the previous run. | 100.0% (33) | 17 |
| `weekly_revisions` | Draft versions of any revision submitted per week (key: Monday of the ISO week, UTC). | 100.0% (33) | 17 |

</details>

<details>
<summary><code>world_bank_indicators</code>: 17 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (6,315) | 4,328 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (6,315) | 3 |
| `dataset` | Name of the dataset. | 100.0% (6,315) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (6,315) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (6,315) | 33 |
| `source_id` | Id of the source (API or file). | 100.0% (6,315) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (6,315) | 4,328 |
| `license` | License or terms of the source. | 100.0% (6,315) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (6,315) | 2 |
| `indicator_id` | Indicator code, e.g. IT.NET.USER.ZS. | 100.0% (6,315) | 19 |
| `indicator_name` | Name of the indicator. | 100.0% (6,315) | 19 |
| `country_code` | ISO 3166-1 alpha-3 code of the country, or the World Bank code of the aggregate. | 100.0% (6,315) | 264 |
| `country_name` | Name of the country or aggregate. | 100.0% (6,315) | 264 |
| `is_aggregate` | True for regions, income groups and other aggregates. | 100.0% (6,315) | 2 |
| `values` | Value per year; in revisions after the first only the added or changed years. | 100.0% (6,314) | 66 |
| `removed_years` | Years whose value was removed since the previous revision. | 0.1% (6) | 10 |
| `source_last_updated` | Last update of the indicator at the World Bank. | 100.0% (6,315) | 3 |

</details>

<details>
<summary><code>eurostat_indicators</code>: 16 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (252) | 252 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (252) | 1 |
| `dataset` | Name of the dataset. | 100.0% (252) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (252) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (252) | 6 |
| `source_id` | Id of the source (API or file). | 100.0% (252) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (252) | 252 |
| `license` | License or terms of the source. | 100.0% (252) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (252) | 1 |
| `dataset_code` | Eurostat dataset, e.g. isoc_eb_ai. | 100.0% (252) | 6 |
| `indicator` | Id of the series within the dataset, e.g. E_AI_TANY. | 100.0% (252) | 7 |
| `indicator_label` | Label of the series. | 100.0% (252) | 8 |
| `unit` | Unit, e.g. PC_ENT (percentage of enterprises). | 100.0% (252) | 5 |
| `geo` | Country code used by Eurostat (EL for Greece) or EU27_2020. | 100.0% (252) | 28 |
| `values` | Value per year. | 100.0% (252) | 24 |
| `source_updated` | Last data update of the dataset at Eurostat. | 100.0% (252) | 5 |

</details>

<details>
<summary><code>ip_address_delegations</code>: 19 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (401) | 401 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (401) | 1 |
| `dataset` | Name of the dataset. | 100.0% (401) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (401) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (401) | 1 |
| `source_id` | Id of the source (API or file). | 100.0% (401) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (401) | 1 |
| `license` | License or terms of the source. | 100.0% (401) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (401) | 1 |
| `registry` | Regional internet registry: afrinic, apnic, arin, lacnic or ripencc (iana for IANA records). | 100.0% (401) | 6 |
| `country` | ISO 3166-1 alpha-2 code of the country in which the resource holders are legally based, or a registry code such as EU or AP; ZZ for resources that are not delegated and for the few delegated ranges without a country. | 100.0% (401) | 243 |
| `status` | assigned (allocated or assigned to holders), available (free pool of the registry) or reserved. | 100.0% (401) | 3 |
| `ipv4_addresses` | Number of IPv4 addresses. | 100.0% (401) | 281 |
| `ipv4_ranges` | Number of IPv4 ranges. | 100.0% (401) | 174 |
| `ipv6_slash32_equivalents` | IPv6 address space in units of /32 prefixes. | 100.0% (401) | 260 |
| `ipv6_prefixes` | Number of IPv6 prefixes. | 100.0% (401) | 140 |
| `asns` | Number of AS numbers. | 100.0% (401) | 164 |
| `asn_ranges` | Number of AS number ranges. | 100.0% (401) | 159 |
| `file_date` | Date of the statistics file. | 100.0% (401) | 1 |

</details>

<details>
<summary><code>bgp_routing_table</code>: 12 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (4) | 4 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (4) | 1 |
| `dataset` | Name of the dataset. | 100.0% (4) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (4) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (4) | 4 |
| `source_id` | Id of the source (API or file). | 100.0% (4) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (4) | 2 |
| `license` | License or terms of the source. | 100.0% (4) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (4) | 2 |
| `ip_version` | IP version of the routing table. | 100.0% (4) | 2 |
| `daily_prefixes` | Number of announced prefixes per day (last value of the UTC day), for the days since the previous run. | 100.0% (4) | 12,009 |
| `daily_ases` | Number of origin autonomous systems per day (last value of the UTC day). | 100.0% (4) | 10,891 |

</details>

<details>
<summary><code>ipv6_adoption</code>: 13 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (24) | 24 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (24) | 1 |
| `dataset` | Name of the dataset. | 100.0% (24) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (24) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (24) | 24 |
| `source_id` | Id of the source (API or file). | 100.0% (24) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (24) | 12 |
| `license` | License or terms of the source. | 100.0% (24) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (24) | 2 |
| `economy` | ISO 3166-1 alpha-2 code of the economy, or XA for the world. | 100.0% (24) | 12 |
| `daily_capable_pct` | Share of measured users that can use IPv6, in percent per day, for the days since the previous run. | 100.0% (24) | 4,728 |
| `daily_preferred_pct` | Share of measured users that use IPv6 when both protocols are available, in percent per day. | 100.0% (24) | 4,728 |
| `daily_samples` | Number of measurements (experiments) per day; for the world (XA) a weighted number, rounded. | 100.0% (24) | 4,728 |

</details>

<details>
<summary><code>market_shares</code>: 12 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (42) | 42 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (42) | 1 |
| `dataset` | Name of the dataset. | 100.0% (42) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (42) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (42) | 42 |
| `source_id` | Id of the source (API or file). | 100.0% (42) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (42) | 42 |
| `license` | License or terms of the source. | 100.0% (42) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (42) | 1 |
| `statistic` | Measured statistic: os, desktop_os, mobile_os, browser, search_engine, platform or ai_chatbot. | 100.0% (42) | 7 |
| `region` | ww for worldwide, or an ISO 3166-1 alpha-2 code. | 100.0% (42) | 3 |
| `monthly_shares` | Share in percent per category (e.g. Windows, Android, Chrome, Google, ChatGPT) per month (key: first day of the month), for the months since the previous run; the categories are those that StatCounter lists for the period, the rest is Other. | 100.0% (42) | 213 |

</details>

<details>
<summary><code>supercomputer_lists</code>: 23 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (1) | 1 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (1) | 1 |
| `dataset` | Name of the dataset. | 100.0% (1) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (1) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (1) | 1 |
| `source_id` | Id of the source (API or file). | 100.0% (1) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (1) | 1 |
| `license` | License or terms of the source. | 100.0% (1) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (1) | 1 |
| `list_edition` | Edition of the list (first day of the month of publication, June or November). | 100.0% (1) | 1 |
| `systems` | Number of systems in the list. | 100.0% (1) | 1 |
| `total_rmax_tflops` | Sum of the measured LINPACK performance (Rmax) of all systems in TFlop/s. | 100.0% (1) | 1 |
| `rank1_rmax_tflops` | Rmax of the first system in TFlop/s. | 100.0% (1) | 1 |
| `rank500_rmax_tflops` | Rmax of the last system (entry level of the list) in TFlop/s. | 100.0% (1) | 1 |
| `rank1_system` | Name of the first system. | 100.0% (1) | 1 |
| `rank1_country` | Country of the first system. | 100.0% (1) | 1 |
| `total_cores` | Sum of the cores of all systems. | 100.0% (1) | 1 |
| `total_power_kw` | Sum of the power of the systems that report it, in kW. | 100.0% (1) | 1 |
| `systems_with_power` | Number of systems that report their power. | 100.0% (1) | 1 |
| `systems_by_country` | Number of systems per country. | 100.0% (1) | 47 |
| `rmax_by_country_tflops` | Sum of Rmax per country in TFlop/s. | 100.0% (1) | 47 |
| `systems_by_manufacturer` | Number of systems per manufacturer. | 100.0% (1) | 50 |
| `systems_with_accelerator` | Number of systems with accelerators or co-processors; null if the list does not state them. | 0.0% (0) | 0 |

</details>

<details>
<summary><code>web_metrics</code>: 13 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (20) | 20 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (20) | 1 |
| `dataset` | Name of the dataset. | 100.0% (20) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (20) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (20) | 10 |
| `source_id` | Id of the source (API or file). | 100.0% (20) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (20) | 5 |
| `license` | License or terms of the source. | 100.0% (20) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (20) | 2 |
| `metric` | Metric of the HTTP Archive reports, e.g. pctHttps (share of requests over HTTPS), h2 (share of requests over HTTP/2), bytesTotal_p50 (median page weight). | 100.0% (20) | 5 |
| `client` | Crawled page variant. | 100.0% (20) | 2 |
| `unit` | Unit of the values, e.g. percent or KB. | 100.0% (20) | 2 |
| `monthly_values` | Value per crawl (key: crawl date), for the crawls since the previous run. | 100.0% (20) | 289 |

</details>

<details>
<summary><code>job_postings</code>: 13 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (390) | 390 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (390) | 1 |
| `dataset` | Name of the dataset. | 100.0% (390) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (390) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (390) | 61 |
| `source_id` | Id of the source (API or file). | 100.0% (390) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (390) | 17 |
| `license` | License or terms of the source. | 100.0% (390) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (390) | 2 |
| `country` | ISO 3166-1 alpha-2 code of the country, or EA for the euro area. | 100.0% (390) | 11 |
| `category` | Occupational category, e.g. Software Development, or total postings and new postings for all categories. | 100.0% (390) | 10 |
| `seasonally_adjusted` | Whether the index is seasonally adjusted. | 100.0% (390) | 1 |
| `daily_index` | Index value per day, for the days since the previous run. Values are stored as first published; later revisions are not tracked. | 100.0% (390) | 2,499 |

</details>

<details>
<summary><code>ai_job_postings</code>: 11 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (27) | 27 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (27) | 1 |
| `dataset` | Name of the dataset. | 100.0% (27) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (27) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (27) | 3 |
| `source_id` | Id of the source (API or file). | 100.0% (27) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (27) | 1 |
| `license` | License or terms of the source. | 100.0% (27) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (27) | 2 |
| `country` | ISO 3166-1 alpha-2 code of the country. | 100.0% (27) | 9 |
| `daily_share_pct` | Share of postings that mention AI or generative AI terms in percent (7-day trailing average), for the days since the previous run. | 100.0% (27) | 2,891 |

</details>

<details>
<summary><code>llm_prices</code>: 27 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (8,196) | 5,325 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (8,196) | 6 |
| `dataset` | Name of the dataset. | 100.0% (8,196) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (8,196) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (8,196) | 20 |
| `source_id` | Id of the source (API or file). | 100.0% (8,196) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (8,196) | 1 |
| `license` | License or terms of the source. | 100.0% (8,196) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (8,196) | 1 |
| `model_key` | Key of the offering in the LiteLLM price list, e.g. 'gpt-4o' or 'bedrock/anthropic.claude-3-5-sonnet-20240620-v1:0'. | 100.0% (8,196) | 5,325 |
| `provider` | Provider or platform that sells the offering, e.g. openai, anthropic, azure, bedrock, vertex_ai. | 100.0% (8,196) | 126 |
| `mode` | Kind of offering: chat, completion, responses or embedding. | 100.0% (8,196) | 4 |
| `input_price_usd_per_mtok` | Price of one million input tokens in USD. | 95.7% (7,847) | 533 |
| `output_price_usd_per_mtok` | Price of one million output tokens in USD. | 95.6% (7,834) | 649 |
| `cached_input_price_usd_per_mtok` | Price of one million cached input tokens (cache read) in USD. | 46.1% (3,781) | 334 |
| `batch_input_price_usd_per_mtok` | Price of one million input tokens in batch processing in USD. | 26.0% (2,128) | 232 |
| `batch_output_price_usd_per_mtok` | Price of one million output tokens in batch processing in USD. | 25.7% (2,109) | 292 |
| `max_input_tokens` | Maximum number of input tokens (context window). | 94.8% (7,766) | 149 |
| `max_output_tokens` | Maximum number of output tokens per request. | 87.2% (7,148) | 92 |
| `supports_function_calling` | Whether the offering supports function (tool) calling. | 77.8% (6,377) | 2 |
| `supports_vision` | Whether the offering accepts image input. | 62.0% (5,079) | 2 |
| `supports_reasoning` | Whether the offering supports a reasoning mode. | 52.7% (4,317) | 2 |
| `supports_prompt_caching` | Whether the offering supports prompt caching. | 38.8% (3,180) | 2 |
| `supports_web_search` | Whether the offering supports built-in web search. | 10.9% (894) | 2 |
| `deprecation_date` | Announced deprecation date of the offering. | 27.0% (2,217) | 208 |
| `pricing_page` | URL of the provider's pricing page that the price list cites. | 83.0% (6,806) | 667 |
| `is_listed` | False in the record written when the offering disappeared from the price list. | 100.0% (8,196) | 2 |

</details>

<details>
<summary><code>ai_models</code>: 37 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (3,971) | 3,745 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (3,971) | 3 |
| `dataset` | Name of the dataset. | 100.0% (3,971) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (3,971) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (3,971) | 10 |
| `source_id` | Id of the source (API or file). | 100.0% (3,971) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (3,971) | 1 |
| `license` | License or terms of the source. | 100.0% (3,971) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (3,971) | 2 |
| `model_name` | Name of the model at Epoch AI. | 100.0% (3,971) | 3,745 |
| `organization` | Developing organization or organizations, as written by Epoch AI. | 98.1% (3,896) | 1,330 |
| `organization_categories` | Categories of the developers, e.g. Industry or Academia. | 97.3% (3,863) | 4 |
| `countries` | Countries of the developing organizations. | 97.6% (3,874) | 50 |
| `publication_date` | Publication or release date of the model. | 99.7% (3,958) | 1,818 |
| `domains` | Domains of the model, e.g. Language, Vision, Multimodal. | 98.0% (3,893) | 22 |
| `tasks` | Tasks of the model. | 97.2% (3,860) | 246 |
| `notability_criteria` | Criteria for which Epoch AI counts the model as notable; empty for models that are not notable. | 30.2% (1,199) | 6 |
| `frontier_model` | True if Epoch AI counts the model as a frontier model; null otherwise (the source has no false value). | 3.6% (144) | 1 |
| `parameters` | Number of parameters. | 60.9% (2,418) | 989 |
| `training_compute_flop` | Training compute in FLOP. | 36.5% (1,449) | 1,283 |
| `training_dataset_size` | Size of the training dataset (tokens or data points). | 36.5% (1,449) | 833 |
| `training_time_hours` | Training time in hours. | 14.3% (568) | 237 |
| `training_hardware` | Hardware used for training. | 31.1% (1,236) | 112 |
| `hardware_quantity` | Number of hardware units used for training. | 22.5% (894) | 85 |
| `training_compute_cost_usd_2023` | Estimated cost of the training compute in 2023 USD. | 5.8% (232) | 227 |
| `training_power_draw_watts` | Estimated power draw of the training hardware in watts. | 20.4% (812) | 681 |
| `finetune_compute_flop` | Compute of the fine-tuning in FLOP. | 6.7% (266) | 248 |
| `post_training_compute_flop` | Compute of the post-training in FLOP. | 0.1% (4) | 4 |
| `compute_estimation_method` | How the training compute was determined, e.g. Reported. | 37.2% (1,477) | 38 |
| `confidence` | Confidence of Epoch AI in the estimates. | 95.0% (3,774) | 4 |
| `model_accessibility` | Access to the model, e.g. API access or Open weights (unrestricted). | 77.4% (3,072) | 7 |
| `open_weights` | Whether the model weights are published. | 77.2% (3,064) | 2 |
| `training_code_accessibility` | Access to the training code. | 63.4% (2,519) | 4 |
| `base_model` | Model that this model was fine-tuned from. | 18.6% (739) | 363 |
| `hugging_face_developer_id` | Organization id of the developer on the Hugging Face Hub. | 16.3% (648) | 163 |
| `epoch_last_modified` | Last modification of the entry at Epoch AI (UTC). | 100.0% (3,971) | 597 |
| `is_listed` | False in the record written when the model disappeared from the database. | 100.0% (3,971) | 2 |

</details>

<details>
<summary><code>ml_hardware</code>: 35 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (193) | 183 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (193) | 4 |
| `dataset` | Name of the dataset. | 100.0% (193) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (193) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (193) | 6 |
| `source_id` | Id of the source (API or file). | 100.0% (193) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (193) | 1 |
| `license` | License or terms of the source. | 100.0% (193) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (193) | 2 |
| `hardware_name` | Name of the hardware at Epoch AI. | 100.0% (193) | 183 |
| `manufacturer` | Manufacturer. | 99.5% (192) | 21 |
| `hardware_type` | Type, e.g. GPU or TPU. | 90.7% (175) | 11 |
| `release_date` | Release date. | 90.7% (175) | 116 |
| `release_price_usd` | Price at release in USD. | 34.7% (67) | 46 |
| `fp64_flops` | Double precision performance in FLOP/s. | 52.8% (102) | 75 |
| `fp32_flops` | Single precision performance in FLOP/s. | 69.4% (134) | 96 |
| `tf32_flops` | TensorFloat-32 performance in FLOP/s. | 21.8% (42) | 26 |
| `fp16_flops` | Half precision performance in FLOP/s. | 61.7% (119) | 80 |
| `tensor_fp16_bf16_flops` | Tensor core FP16/BF16 performance in FLOP/s. | 42.0% (81) | 52 |
| `fp8_flops` | FP8 performance in FLOP/s. | 19.7% (38) | 27 |
| `fp4_flops` | FP4 performance in FLOP/s. | 14.0% (27) | 21 |
| `int8_ops` | INT8 performance in OP/s. | 44.0% (85) | 51 |
| `int4_ops` | INT4 performance in OP/s. | 5.7% (11) | 7 |
| `memory_bytes` | Memory capacity in bytes. | 81.9% (158) | 36 |
| `memory_bandwidth_bytes_per_s` | Memory bandwidth in bytes per second. | 91.2% (176) | 110 |
| `intranode_bandwidth_bytes_per_s` | Bandwidth between accelerators of a node in bytes per second. | 23.3% (45) | 18 |
| `internode_bandwidth_bits_per_s` | Bandwidth between nodes in bits per second. | 11.4% (22) | 7 |
| `tdp_watts` | Thermal design power in watts. | 84.5% (163) | 60 |
| `foundry` | Chip manufacturer (foundry), e.g. TSMC. | 61.7% (119) | 5 |
| `process_size_nm` | Process size in nanometers. | 72.0% (139) | 13 |
| `transistors_millions` | Number of transistors in millions. | 45.1% (87) | 31 |
| `die_size_mm2` | Die size in square millimeters. | 51.8% (100) | 40 |
| `ml_models` | Models in the Epoch AI database trained on this hardware. | 46.6% (90) | 1,173 |
| `epoch_last_modified` | Last modification of the entry at Epoch AI (UTC). | 100.0% (193) | 105 |
| `is_listed` | False in the record written when the hardware disappeared from the database. | 100.0% (193) | 1 |

</details>

<details>
<summary><code>ai_capability_scores</code>: 20 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (2,400) | 300 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (2,400) | 9 |
| `dataset` | Name of the dataset. | 100.0% (2,400) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (2,400) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (2,400) | 9 |
| `source_id` | Id of the source (API or file). | 100.0% (2,400) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (2,400) | 1 |
| `license` | License or terms of the source. | 100.0% (2,400) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (2,400) | 2 |
| `model_name` | Name of the model at Epoch AI. | 100.0% (2,400) | 300 |
| `display_name` | Display name of the model. | 100.0% (2,400) | 300 |
| `eci` | Epoch Capabilities Index score. | 100.0% (2,400) | 1,952 |
| `eci_ci_low` | Lower bound of the confidence interval of the score. | 99.9% (2,398) | 2,002 |
| `eci_ci_high` | Upper bound of the confidence interval of the score. | 99.9% (2,398) | 1,974 |
| `model_date` | Release date of the model as used by Epoch AI. | 100.0% (2,400) | 221 |
| `organization` | Developing organization. | 93.9% (2,253) | 34 |
| `country` | Country of the developing organization. | 93.9% (2,253) | 7 |
| `model_accessibility` | Access to the model, e.g. API access. | 100.0% (2,400) | 8 |
| `accessibility_group` | Open weights or closed weights. | 100.0% (2,400) | 3 |
| `is_listed` | False in the record written when the score disappeared from the data. | 100.0% (2,400) | 2 |

</details>

<details>
<summary><code>arxiv_submissions</code>: 12 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (69) | 69 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (69) | 1 |
| `dataset` | Name of the dataset. | 100.0% (69) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (69) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (69) | 69 |
| `source_id` | Id of the source (API or file). | 100.0% (69) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (69) | 69 |
| `license` | License or terms of the source. | 100.0% (69) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (69) | 2 |
| `category` | arXiv category, e.g. cs.LG. | 100.0% (69) | 20 |
| `category_name` | Name of the category, e.g. Machine Learning. | 100.0% (69) | 20 |
| `weekly_submissions` | Number of first versions submitted per week (key: Monday of the ISO week, UTC), for the weeks since the previous run. | 100.0% (69) | 17 |

</details>

<details>
<summary><code>hackernews_stories</code>: 18 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (2,731) | 2,731 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (2,731) | 1 |
| `dataset` | Name of the dataset. | 100.0% (2,731) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (2,731) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (2,731) | 20 |
| `source_id` | Id of the source (API or file). | 100.0% (2,731) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (2,731) | 2,731 |
| `license` | License or terms of the source. | 100.0% (2,731) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (2,731) | 2 |
| `story_id` | Id of the story at Hacker News. | 100.0% (2,731) | 2,731 |
| `created_at` | Time the story was posted (UTC). | 100.0% (2,731) | 2,730 |
| `title` | Title of the story. | 100.0% (2,731) | 2,720 |
| `url` | Linked URL; null for text posts such as Ask HN. | 97.2% (2,655) | 2,644 |
| `domain` | Host of the linked URL without a leading www. | 97.2% (2,655) | 1,672 |
| `story_type` | Type of the post. | 100.0% (2,731) | 4 |
| `points` | Points at the time of observation. | 100.0% (2,731) | 764 |
| `comments` | Number of comments at the time of observation. | 100.0% (2,731) | 621 |
| `technology_ids` | Technologies whose Hacker News terms occur in the title as whole words. | 22.4% (612) | 126 |

</details>

<details>
<summary><code>hackernews_mentions</code>: 14 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (4,888) | 4,888 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (4,888) | 1 |
| `dataset` | Name of the dataset. | 100.0% (4,888) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (4,888) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (4,888) | 4,888 |
| `source_id` | Id of the source (API or file). | 100.0% (4,888) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (4,888) | 4,888 |
| `license` | License or terms of the source. | 100.0% (4,888) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (4,888) | 2 |
| `technology_id` | Id of the technology in the registry. | 100.0% (4,888) | 316 |
| `term` | The counted term; matched as a whole word or phrase, without typo tolerance. | 100.0% (4,888) | 528 |
| `weekly_stories` | Stories with the term in the title per week (key: Monday of the ISO week, UTC), for the weeks since the previous run. | 100.0% (4,888) | 13 |
| `weekly_comments` | Comments that contain the term per week (key: Monday of the ISO week, UTC). | 100.0% (4,888) | 13 |
| `approximate_weeks` | Weeks whose counts the search service reported as not exhaustive. | 0.0% (0) | 0 |

</details>

<details>
<summary><code>huggingface_repos</code>: 20 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (790) | 764 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (790) | 2 |
| `dataset` | Name of the dataset. | 100.0% (790) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (790) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (790) | 9 |
| `source_id` | Id of the source (API or file). | 100.0% (790) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (790) | 764 |
| `license` | License or terms of the source. | 100.0% (790) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (790) | 2 |
| `repo_type` | Type of the repository. | 100.0% (790) | 2 |
| `repo_id` | Repository id (organization/name). | 100.0% (790) | 764 |
| `organization` | Organization that owns the repository. | 100.0% (790) | 289 |
| `created_at` | Creation time of the repository (UTC). | 100.0% (790) | 678 |
| `pipeline_tag` | Task of a model, e.g. text-generation; null for datasets. | 67.0% (529) | 37 |
| `library_name` | Library of a model, e.g. transformers; null for datasets. | 67.5% (533) | 40 |
| `repo_license` | License tag of the repository, e.g. apache-2.0; several tags are separated by commas. | 90.8% (717) | 28 |
| `base_models` | Base models of a fine-tuned, quantized, adapted or merged model; base models of user accounts are left out. | 33.0% (261) | 146 |
| `base_model_relation` | Relation to the base models, e.g. finetune or quantized. | 33.8% (267) | 4 |
| `parameters` | Number of parameters of a model from its safetensors files. | 47.3% (374) | 291 |
| `gated` | Access gating: false, auto or manual. | 100.0% (790) | 3 |

</details>

<details>
<summary><code>huggingface_repo_stats</code>: 16 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (4,486) | 4,486 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (4,486) | 1 |
| `dataset` | Name of the dataset. | 100.0% (4,486) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (4,486) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (4,486) | 9 |
| `source_id` | Id of the source (API or file). | 100.0% (4,486) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (4,486) | 764 |
| `license` | License or terms of the source. | 100.0% (4,486) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (4,486) | 1 |
| `repo_type` | Type of the repository. | 100.0% (4,486) | 2 |
| `repo_id` | Repository id (organization/name). | 100.0% (4,486) | 764 |
| `rank` | Rank by downloads in the last 30 days among all public repositories of the type, including those of users. | 100.0% (4,486) | 500 |
| `downloads_30d` | Downloads in the last 30 days. | 100.0% (4,486) | 4,483 |
| `downloads_all_time` | Downloads since the creation of the repository. | 100.0% (4,486) | 4,486 |
| `likes` | Number of likes. | 100.0% (4,486) | 1,638 |
| `trending_score` | Trending score of the Hub; low scores are fractions. | 100.0% (4,486) | 218 |

</details>

<details>
<summary><code>huggingface_hub_totals</code>: 14 fields</summary>

| Field | Description | Filled | Distinct values |
|---|---|---|---|
| `record_id` | Stable id of the item. Together with revision it identifies a record. | 100.0% (9) | 9 |
| `revision` | 0 for the first observation; incremented each time the source changes the item. | 100.0% (9) | 1 |
| `dataset` | Name of the dataset. | 100.0% (9) | 1 |
| `schema_version` | Version of the record schema. | 100.0% (9) | 1 |
| `observed_at` | UTC time at which the pipeline observed this version of the item. Filtering observed_at <= t gives the state of knowledge at time t. | 100.0% (9) | 9 |
| `source_id` | Id of the source (API or file). | 100.0% (9) | 1 |
| `source_url` | URL of the item or of the API resource it was read from. | 100.0% (9) | 1 |
| `license` | License or terms of the source. | 100.0% (9) | 1 |
| `backfilled` | True if the item is older than the start of collection for its dataset, so that observed_at does not reflect when it became known. | 100.0% (9) | 1 |
| `models` | Number of public models. | 100.0% (9) | 9 |
| `datasets` | Number of public datasets. | 100.0% (9) | 9 |
| `spaces` | Number of public Spaces. | 100.0% (9) | 9 |
| `user_repos_in_top_models` | Number of repositories of users (not organizations) among the tracked top models. | 100.0% (9) | 7 |
| `user_repos_in_top_datasets` | Number of repositories of users (not organizations) among the tracked top datasets. | 100.0% (9) | 8 |

</details>
<!-- DATASET_OVERVIEW_END -->

## Datasets

| Dataset | Content | Source | Kind |
|---|---|---|---|
| `technologies` | Registry of the tracked technologies with their identifiers at the sources | [config/technologies.toml](config/technologies.toml) | change |
| `wikipedia_pageviews` | Daily views of the English Wikipedia article of each technology, since July 2015 | Wikimedia | series |
| `hackernews_stories` | Hacker News stories with at least 100 points, with the technologies named in the title | HN Search API (Algolia) | event |
| `hackernews_mentions` | Weekly counts of stories and comments that mention a term of a technology | HN Search API (Algolia) | series |
| `stackoverflow_questions` | Weekly new questions and total questions per tag | Stack Exchange API | series |
| `github_repositories` | Stars, forks, issues, contributors, commits and releases of the main repositories | GitHub REST API | snapshot |
| `package_downloads` | Daily downloads of npm, PyPI and crates.io packages | npm, pypistats.org, crates.io | series |
| `docker_image_pulls` | Cumulative pulls and stars of container images | Docker Hub | snapshot |
| `release_cycles` | Release, support and end-of-life dates of the release cycles of products | endoflife.date | change |
| `llm_prices` | Token prices, limits and capabilities of LLM offerings per provider | LiteLLM price list | change |
| `ai_models` | AI models with parameters, training compute, cost and accessibility | Epoch AI | change |
| `ml_hardware` | Machine learning accelerators with performance, memory, power and price | Epoch AI | change |
| `ai_capability_scores` | Epoch Capabilities Index scores of AI models | Epoch AI | change |
| `huggingface_repos` | Attributes of the top model and dataset repositories of organizations | Hugging Face Hub | change |
| `huggingface_repo_stats` | Downloads, likes and rank of these repositories | Hugging Face Hub | snapshot |
| `huggingface_hub_totals` | Numbers of models, datasets and Spaces on the Hub | Hugging Face Hub | snapshot |
| `arxiv_submissions` | Weekly new submissions in 20 arXiv categories | arXiv API | series |
| `cve_daily_counts` | CVE records published per day by status, severity, weakness and vendor | NVD | event |
| `known_exploited_vulnerabilities` | Vulnerabilities known to be exploited, with NVD publication date and score | CISA KEV, NVD | change |
| `rfcs` | RFCs with status, stream, area, working group and relations | RFC Editor | change |
| `ietf_draft_activity` | Weekly new Internet-Drafts and draft revisions by group type and area | IETF Datatracker | series |
| `ip_address_delegations` | IPv4 addresses, IPv6 space and AS numbers per registry, country and status | NRO | snapshot |
| `bgp_routing_table` | Daily prefixes and origin ASes of the global IPv4 and IPv6 routing tables | bgp.potaroo.net | series |
| `ipv6_adoption` | Daily shares of IPv6-capable and IPv6-preferring users for the world and 11 economies | APNIC Labs | series |
| `market_shares` | Monthly shares of operating systems, browsers, search engines, platforms and AI chatbots | StatCounter | series |
| `supercomputer_lists` | Aggregates of every edition of the TOP500 list | TOP500 | event |
| `web_metrics` | HTTPS and HTTP/2 shares, page weight and JavaScript bytes of web pages | HTTP Archive | series |
| `job_postings` | Daily job postings index for tech occupations and totals in 11 countries | Indeed Hiring Lab | series |
| `ai_job_postings` | Daily share of job postings that mention AI in 9 countries | Indeed Hiring Lab | series |
| `world_bank_indicators` | 19 ICT and innovation indicators for 266 countries and aggregates | World Bank | change |
| `eurostat_indicators` | AI, cloud and digital indicators for the EU and its member states | Eurostat | change |

**Kinds of datasets:**
- **series:** one record per entity and run with a map of the days, weeks or months since the previous run. Every period is stored once; past periods can be fetched again, so a failed run loses nothing.
- **snapshot:** one record per entity and run with the current value of a measure that the source does not keep as history (stars, pulls, downloads in the last 30 days).
- **change:** an item is written when it appears and again, with the next `revision`, when a tracked field changes. An item that disappears from its source gets one record with `is_listed: false`.
- **event:** an item is written once when it is observed.

**Fields of every record:** `record_id`, `revision`, `dataset`, `schema_version`, `observed_at`, `source_id`, `source_url`, `license`, `backfilled`. All other fields are defined with descriptions in [src/schema.py](src/schema.py); the variables, the prediction targets they serve and the design decisions are described in [project_architecture.md](project_architecture.md).

**Point-in-time correctness.** `observed_at` is the time at which the pipeline observed the item. Filtering `observed_at <= t` gives the state of knowledge at time t, so that models can be tested on past data without information from the future. Records of items that are older than the start of collection (e.g. the history of the pageviews) have `backfilled: true`.

**Revisions.** The valid version of an item of a change dataset at time t is the record with the highest revision observed at or before t. `world_bank_indicators` stores delta records: revision 0 holds all years, later revisions only the years that were added or changed.

**No full texts, no personal data.** Titles, identifiers, URLs, metadata, counts and derived variables are stored; descriptions, comments, user names and author names are not. Repositories of individual users on the Hugging Face Hub are counted but not stored.

## Technology Registry

[config/technologies.toml](config/technologies.toml) lists the tracked technologies in 8 domains (AI and machine learning, software development, data, IT infrastructure, networking, security, hardware, emerging technologies) and 34 categories. Every entry has a stable `id`, the join key `technology_id` of the technology-related datasets, and its verified identifiers at the sources:

```toml
[[technology]]
id = "kubernetes"
name = "Kubernetes"
category = "container_platform"
added = 2026-10-25
wikidata = "Q22661306"
stackoverflow_tags = ["kubernetes"]
github_repos = ["kubernetes/kubernetes"]
endoflife = "kubernetes"
hn_terms = ["kubernetes", "k8s"]
```

- `wikidata` selects the English Wikipedia article for `wikipedia_pageviews`; `stackoverflow_tags`, `github_repos`, `packages` (`npm:`, `pypi:`, `crates:`, `docker:`), `endoflife` and `hn_terms` select the values of the other technology-related datasets.
- Each identifier belongs to one entry; [src/registry.py](src/registry.py) rejects duplicates and invalid entries, and the test suite checks the committed file.
- A technology that is no longer tracked keeps its entry with `removed` and `removed_reason`; ids are never reused. The dataset `technologies` records every version of every entry.
- New or changed identifiers are verified against the live source before they are committed (see [CLAUDE.md](CLAUDE.md)).

## Data Model

The diagrams show all datasets with all their fields, grouped by theme, and the fields that link them. Each field has a short comment; the full descriptions are in [src/schema.py](src/schema.py).

- **`common_fields`** lists the fields that every record of every dataset has. They are not repeated in the dataset entities.
- **Lines:** solid lines are joins on stored fields; dashed lines are joins that need a conversion (e.g. a date from a timestamp) or a lookup.
- **Types:** `list` and `map` are JSON arrays and objects; the comment names their content.

**Registry and technology-related datasets**

```mermaid
erDiagram
    common_fields {
        string record_id "stable id of the item"
        int revision "0 for the first version, +1 per change"
        string dataset "name of the dataset"
        string schema_version "version of the record schema"
        datetime observed_at "UTC time the pipeline saw this version"
        string source_id "id of the API or file"
        string source_url "URL of the item or API resource"
        string license "license or terms of the source"
        bool backfilled "older than the start of collection"
    }
    technologies {
        string technology_id PK "stable id, e.g. kubernetes"
        string name "display name"
        string domain "domain of the category, e.g. ai_ml"
        string category "category, e.g. container_platform"
        date added "start of coverage"
        date removed "end of coverage"
        string removed_reason "why the entry was removed"
        string wikidata_qid "Wikidata id"
        list stackoverflow_tags "Stack Overflow tags"
        list github_repos "repositories as owner/name"
        list packages "packages and images, e.g. pypi:torch"
        string endoflife_product "product slug at endoflife.date"
        list hn_terms "terms counted on Hacker News"
        string github_language "language name in GitHub search"
    }
    wikipedia_pageviews {
        string technology_id FK "technology"
        string wikipedia_project "Wikipedia edition, en.wikipedia"
        string wikipedia_title "article title when observed"
        string wikidata_qid "Wikidata id"
        map daily_views "views by people per day"
    }
    hackernews_stories {
        string story_id PK "Hacker News id"
        datetime created_at "time of posting (UTC)"
        string title "title of the story"
        string url "linked URL"
        string domain "host of the linked URL"
        string story_type "story, ask_hn, show_hn or launch_hn"
        int points "points two to six days after posting"
        int comments "comments at that time"
        list technology_ids FK "technologies named in the title"
    }
    hackernews_mentions {
        string technology_id FK "technology"
        string term "counted term"
        map weekly_stories "stories with the term in the title per week"
        map weekly_comments "comments with the term per week"
        list approximate_weeks "weeks with non-exhaustive counts"
    }
    stackoverflow_questions {
        string technology_id FK "technology"
        string tag "Stack Overflow tag"
        map weekly_questions "new questions per ISO week"
        int total_questions "questions of the tag when observed"
    }
    github_repositories {
        string technology_id FK "technology"
        string repo "repository as listed in the registry"
        int repo_id "numeric GitHub id, stable across renames"
        string full_name "current owner/name"
        int stars "stars"
        int forks "forks"
        int open_issues "open issues and pull requests"
        int watchers "users watching the repository"
        int size_kb "size in KB"
        string primary_language "main language"
        string repo_license "SPDX id of the license"
        list topics "topics"
        datetime created_at "creation time (UTC)"
        datetime pushed_at "latest push (UTC)"
        bool archived "read-only"
        int contributors "contributors including anonymous ones"
        int commits_last_4_weeks "commits in the last 4 weeks"
        int commits_last_52_weeks "commits in the last 52 weeks"
        string latest_release_tag "tag of the latest release"
        datetime latest_release_at "time of the latest release (UTC)"
    }
    package_downloads {
        string technology_id FK "technology"
        string ecosystem "npm, pypi or crates"
        string package "package name"
        map daily_downloads "downloads per day"
    }
    docker_image_pulls {
        string technology_id FK "technology"
        string image "namespace/repository, e.g. library/postgres"
        int pull_count "pulls since creation"
        int star_count "stars"
        datetime last_updated "latest push (UTC)"
    }
    release_cycles {
        string technology_id FK "technology"
        string product "product slug at endoflife.date"
        string cycle "release cycle, e.g. 3.13"
        string codename "codename"
        date release_date "release date"
        bool is_lts "long-term support"
        date lts_from "start of long-term support"
        date active_support_until "end of active support"
        date eol_date "end of life"
        bool is_eol "end of life reached when observed"
        date extended_support_until "end of extended support"
        bool is_maintained "maintained when observed"
        string latest_version "latest release when observed"
        date latest_release_date "date of the latest release"
        bool is_listed "false when the cycle disappeared"
    }

    technologies ||--o{ wikipedia_pageviews : "technology_id"
    technologies }o--o{ hackernews_stories : "technology_ids"
    technologies ||--o{ hackernews_mentions : "technology_id"
    technologies ||--o{ stackoverflow_questions : "technology_id"
    technologies ||--o{ github_repositories : "technology_id"
    technologies ||--o{ package_downloads : "technology_id"
    technologies ||--o{ docker_image_pulls : "technology_id"
    technologies ||--o{ release_cycles : "technology_id"
```

**Artificial intelligence and machine learning**

```mermaid
erDiagram
    llm_prices {
        string model_key PK "offering in the LiteLLM price list"
        string provider "provider, e.g. openai, bedrock"
        string mode "chat, completion, responses or embedding"
        float input_price_usd_per_mtok "USD per million input tokens"
        float output_price_usd_per_mtok "USD per million output tokens"
        float cached_input_price_usd_per_mtok "USD per million cached input tokens"
        float batch_input_price_usd_per_mtok "USD per million input tokens, batch"
        float batch_output_price_usd_per_mtok "USD per million output tokens, batch"
        int max_input_tokens "context window"
        int max_output_tokens "maximum output tokens"
        bool supports_function_calling "tool calling"
        bool supports_vision "image input"
        bool supports_reasoning "reasoning mode"
        bool supports_prompt_caching "prompt caching"
        bool supports_web_search "built-in web search"
        date deprecation_date "announced deprecation"
        string pricing_page "pricing page cited by the list"
        bool is_listed "false when the offering disappeared"
    }
    ai_models {
        string model_name PK "name at Epoch AI"
        string organization "developing organizations"
        list organization_categories "e.g. Industry, Academia"
        list countries "countries of the developers"
        date publication_date "publication date"
        list domains "e.g. Language, Vision"
        list tasks "tasks"
        list notability_criteria "why the model is notable"
        bool frontier_model "frontier model"
        float parameters "parameters"
        float training_compute_flop "training compute in FLOP"
        float training_dataset_size "training data size"
        float training_time_hours "training time in hours"
        list training_hardware FK "training hardware"
        float hardware_quantity "number of hardware units"
        float training_compute_cost_usd_2023 "training compute cost in 2023 USD"
        float training_power_draw_watts "power draw in watts"
        float finetune_compute_flop "fine-tuning compute in FLOP"
        float post_training_compute_flop "post-training compute in FLOP"
        string compute_estimation_method "e.g. Reported"
        string confidence "confidence of the estimates"
        string model_accessibility "e.g. API access"
        bool open_weights "weights published"
        string training_code_accessibility "training code access"
        string base_model "base model of a fine-tune"
        string hugging_face_developer_id "organization on the Hugging Face Hub"
        datetime epoch_last_modified "last edit at Epoch AI"
        bool is_listed "false when the model disappeared"
    }
    ml_hardware {
        string hardware_name PK "name at Epoch AI"
        string manufacturer "manufacturer"
        string hardware_type "e.g. GPU, TPU"
        date release_date "release date"
        float release_price_usd "price at release in USD"
        float fp64_flops "FP64 FLOP/s"
        float fp32_flops "FP32 FLOP/s"
        float tf32_flops "TF32 FLOP/s"
        float fp16_flops "FP16 FLOP/s"
        float tensor_fp16_bf16_flops "tensor FP16/BF16 FLOP/s"
        float fp8_flops "FP8 FLOP/s"
        float fp4_flops "FP4 FLOP/s"
        float int8_ops "INT8 OP/s"
        float int4_ops "INT4 OP/s"
        float memory_bytes "memory in bytes"
        float memory_bandwidth_bytes_per_s "memory bandwidth in bytes per second"
        float intranode_bandwidth_bytes_per_s "bandwidth within a node"
        float internode_bandwidth_bits_per_s "bandwidth between nodes"
        float tdp_watts "thermal design power in watts"
        string foundry "chip manufacturer, e.g. TSMC"
        float process_size_nm "process size in nm"
        float transistors_millions "transistors in millions"
        float die_size_mm2 "die size in mm2"
        list ml_models "models trained on the hardware"
        datetime epoch_last_modified "last edit at Epoch AI"
        bool is_listed "false when the hardware disappeared"
    }
    ai_capability_scores {
        string model_name FK "name at Epoch AI"
        string display_name "display name"
        float eci "Epoch Capabilities Index"
        float eci_ci_low "lower bound of the interval"
        float eci_ci_high "upper bound of the interval"
        date model_date "release date used by Epoch AI"
        string organization "developing organization"
        string country "country of the developer"
        string model_accessibility "e.g. API access"
        string accessibility_group "open or closed weights"
        bool is_listed "false when the score disappeared"
    }
    huggingface_repos {
        string repo_type "model or dataset"
        string repo_id PK "organization/name"
        string organization "owning organization"
        datetime created_at "creation time (UTC)"
        string pipeline_tag "task of a model"
        string library_name "library of a model"
        string repo_license "license tag"
        list base_models "base models"
        string base_model_relation "e.g. finetune, quantized"
        int parameters "parameters from safetensors"
        string gated "false, auto or manual"
    }
    huggingface_repo_stats {
        string repo_type "model or dataset"
        string repo_id FK "organization/name"
        int rank "rank by 30-day downloads"
        int downloads_30d "downloads in the last 30 days"
        int downloads_all_time "downloads since creation"
        int likes "likes"
        float trending_score "trending score"
    }
    huggingface_hub_totals {
        int models "public models"
        int datasets "public datasets"
        int spaces "public Spaces"
        int user_repos_in_top_models "user repositories among the top models"
        int user_repos_in_top_datasets "user repositories among the top datasets"
    }
    arxiv_submissions {
        string category "arXiv category, e.g. cs.LG"
        string category_name "name of the category"
        map weekly_submissions "new submissions per ISO week"
    }

    ai_models |o--o| ai_capability_scores : "model_name"
    ml_hardware }o--o{ ai_models : "hardware_name in training_hardware"
    huggingface_repos ||--o{ huggingface_repo_stats : "repo_type, repo_id"
    ai_models }o..o{ huggingface_repos : "hugging_face_developer_id = organization"
```

**Security, standards, internet infrastructure and the web**

```mermaid
erDiagram
    cve_daily_counts {
        date published_date PK "publication day in the NVD"
        int cves "CVE records published"
        int rejected "rejected records"
        map by_status "records per NVD status"
        map by_cvss_v3_severity "records per CVSS v3 severity"
        map by_cvss_v4_severity "records per CVSS v4 severity"
        int unscored "records without CVSS v3 or v4 score"
        int nvd_scored "records scored by the NVD itself"
        map by_cwe "records per weakness (CWE)"
        map by_vendor "records per affected vendor"
        int with_exploit_reference "records with an exploit reference"
        int kev_listed "records already in the KEV catalog"
    }
    known_exploited_vulnerabilities {
        string cve_id PK "CVE id"
        string vendor_project "vendor or project"
        string product "product"
        string vulnerability_name "short name given by CISA"
        date date_added "added to the catalog"
        date due_date "remediation deadline"
        bool known_ransomware_use "used in ransomware campaigns"
        list cwe_ids "weaknesses (CWE)"
        datetime cve_published_at "publication in the NVD (UTC)"
        float cvss_base_score "CVSS base score when listed"
        string cvss_version "CVSS version"
        string cvss_source "nvd or other"
        bool is_listed "false when removed from the catalog"
    }
    rfcs {
        int rfc_number PK "RFC number"
        string title "title"
        int publication_year "year of publication"
        int publication_month "month of publication"
        int page_count "pages"
        int author_count "number of authors"
        string current_status "current status"
        string publication_status "status at publication"
        string stream "IETF, IRTF, IAB, INDEPENDENT, ..."
        string area "IETF area of the working group"
        string working_group "working group acronym"
        list keywords "keywords"
        list obsoletes "documents this RFC obsoletes"
        list obsoleted_by "documents that obsolete this RFC"
        list updates "documents this RFC updates"
        list updated_by "documents that update this RFC"
        list is_also "series, e.g. BCP14"
        string draft "Internet-Draft of the RFC"
        bool has_errata "errata reported"
        string doi "DOI"
    }
    ietf_draft_activity {
        string scope "all, group type or area"
        map weekly_new_drafts "first versions per ISO week"
        map weekly_revisions "draft versions per ISO week"
    }
    ip_address_delegations {
        string registry "afrinic, apnic, arin, lacnic, ripencc"
        string country "country of the holders, ZZ for pools"
        string status "assigned, available or reserved"
        int ipv4_addresses "IPv4 addresses"
        int ipv4_ranges "IPv4 ranges"
        float ipv6_slash32_equivalents "IPv6 space in /32 units"
        int ipv6_prefixes "IPv6 prefixes"
        int asns "AS numbers"
        int asn_ranges "AS number ranges"
        date file_date "date of the statistics file"
    }
    bgp_routing_table {
        int ip_version "4 or 6"
        map daily_prefixes "announced prefixes per day"
        map daily_ases "origin ASes per day"
    }
    ipv6_adoption {
        string economy "country code, XA for the world"
        map daily_capable_pct "IPv6-capable users in percent per day"
        map daily_preferred_pct "IPv6-preferring users in percent per day"
        map daily_samples "measured users per day"
    }
    market_shares {
        string statistic "os, desktop_os, browser, ai_chatbot, ..."
        string region "ww or country code"
        map monthly_shares "share per category per month"
    }
    supercomputer_lists {
        date list_edition PK "edition of the TOP500 list"
        int systems "systems in the list"
        float total_rmax_tflops "sum of Rmax in TFlop/s"
        float rank1_rmax_tflops "Rmax of rank 1"
        float rank500_rmax_tflops "Rmax of rank 500"
        string rank1_system "system at rank 1"
        string rank1_country "country of rank 1"
        int total_cores "sum of cores"
        float total_power_kw "sum of reported power in kW"
        int systems_with_power "systems that report power"
        map systems_by_country "systems per country"
        map rmax_by_country_tflops "Rmax per country"
        map systems_by_manufacturer "systems per manufacturer"
        int systems_with_accelerator "systems with accelerators"
    }
    web_metrics {
        string metric "e.g. pctHttps, h2, bytesTotal_p50"
        string client "desktop or mobile"
        string unit "percent or KB"
        map monthly_values "value per crawl date"
    }

    cve_daily_counts ||..o{ known_exploited_vulnerabilities : "published_date = date of cve_published_at"
```

**Economy and society**

```mermaid
erDiagram
    job_postings {
        string country "country code, EA for the euro area"
        string category "occupational category or total"
        bool seasonally_adjusted "seasonally adjusted index"
        map daily_index "index per day, 2020-02-01 = 100"
    }
    ai_job_postings {
        string country "country code"
        map daily_share_pct "share of postings mentioning AI"
    }
    world_bank_indicators {
        string indicator_id "indicator code, e.g. IT.NET.USER.ZS"
        string indicator_name "name of the indicator"
        string country_code "ISO alpha-3 or aggregate code"
        string country_name "country or aggregate"
        bool is_aggregate "region or income group"
        map values "value per year, changed years only after revision 0"
        list removed_years "years whose value was removed"
        date source_last_updated "last update at the World Bank"
    }
    eurostat_indicators {
        string dataset_code "Eurostat dataset, e.g. isoc_eb_ai"
        string indicator "series, e.g. E_AI_TANY"
        string indicator_label "label of the series"
        string unit "unit, e.g. PC_ENT"
        string geo "country code or EU27_2020"
        map values "value per year"
        datetime source_updated "last update at Eurostat"
    }

    job_postings }o..o| ai_job_postings : "country"
    world_bank_indicators }o..o{ eurostat_indicators : "country_code (alpha-3) to geo (alpha-2)"
```

**Reading the joins:**
- Change datasets have several records per item; for a point in time t, use the record with the highest revision observed at or before t.
- Series records of the same entity cover consecutive periods; concatenating their maps gives the full series.
- `hackernews_stories.technology_ids` holds the technologies whose terms occur in the title; one story can belong to several technologies.
- `ai_models` and `ai_capability_scores` share the model names of Epoch AI; names are not guaranteed to be stable over time.

## Example Records

One record per dataset, taken from a live run of all collectors on 2026-10-25 with a small registry (Python, C++, Kubernetes, PyTorch, React, PostgreSQL, large language model). The values are unchanged; long maps are shortened to their last or largest entries, as noted in each summary.

<details>
<summary><code>technologies</code>: the registry entry of Kubernetes</summary>

```json
{
  "record_id": "technology:kubernetes",
  "revision": 0,
  "dataset": "technologies",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:23:52Z",
  "source_id": "registry",
  "source_url": "https://github.com/kleinnconrad/dataset.technology/blob/main/config/technologies.toml",
  "license": "ODbL-1.0",
  "backfilled": false,
  "technology_id": "kubernetes",
  "name": "Kubernetes",
  "domain": "it_infrastructure",
  "category": "container_platform",
  "added": "2026-10-25",
  "removed": null,
  "removed_reason": null,
  "wikidata_qid": "Q22661306",
  "stackoverflow_tags": [
    "kubernetes"
  ],
  "github_repos": [
    "kubernetes/kubernetes"
  ],
  "packages": [],
  "endoflife_product": "kubernetes",
  "hn_terms": [
    "kubernetes",
    "k8s"
  ],
  "github_language": null
}
```

</details>

<details>
<summary><code>wikipedia_pageviews</code>: daily views of the article on Python (`daily_views` shortened)</summary>

```json
{
  "record_id": "pageviews:python:2015-07-01:2026-10-24",
  "revision": 0,
  "dataset": "wikipedia_pageviews",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:28:55Z",
  "source_id": "wikimedia_pageviews",
  "source_url": "https://wikimedia.org/api/rest_v1/metrics/pageviews/per-article/en.wikipedia.org/all-access/user/Python_%28programming_language%29/daily/20150701/20261024",
  "license": "CC0-1.0",
  "backfilled": true,
  "technology_id": "python",
  "wikipedia_project": "en.wikipedia",
  "wikipedia_title": "Python (programming language)",
  "wikidata_qid": "Q28865",
  "daily_views": {
    "2026-10-20": 4254,
    "2026-10-21": 5072,
    "2026-10-22": 5248,
    "2026-10-23": 27546,
    "2026-10-24": 10000
  }
}
```

</details>

<details>
<summary><code>release_cycles</code>: the Python 3.13 release cycle</summary>

```json
{
  "record_id": "eol:python:3.13",
  "revision": 0,
  "dataset": "release_cycles",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:28:44Z",
  "source_id": "endoflife_date",
  "source_url": "https://endoflife.date/api/v1/products/python",
  "license": "MIT (endoflife.date)",
  "backfilled": true,
  "technology_id": "python",
  "product": "python",
  "cycle": "3.13",
  "codename": null,
  "release_date": "2024-10-07",
  "is_lts": false,
  "lts_from": null,
  "active_support_until": "2026-10-01",
  "eol_date": "2029-10-31",
  "is_eol": false,
  "extended_support_until": null,
  "is_maintained": true,
  "latest_version": "3.13.17",
  "latest_release_date": "2026-10-21",
  "is_listed": true
}
```

</details>

<details>
<summary><code>stackoverflow_questions</code>: weekly questions with the tag python</summary>

```json
{
  "record_id": "stackoverflow:python:2026-09-21:2026-10-12",
  "revision": 0,
  "dataset": "stackoverflow_questions",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:29:04Z",
  "source_id": "stackexchange_api",
  "source_url": "https://api.stackexchange.com/2.3/questions?tagged=python&fromdate=1789948800&todate=1792367999&site=stackoverflow&filter=%219n30I5fDgPX4",
  "license": "Stack Exchange API (counts; content CC BY-SA 4.0)",
  "backfilled": true,
  "technology_id": "python",
  "tag": "python",
  "weekly_questions": {
    "2026-09-21": 30,
    "2026-09-28": 29,
    "2026-10-05": 14,
    "2026-10-12": 28
  },
  "total_questions": 2204254
}
```

</details>

<details>
<summary><code>github_repositories</code>: the repository of Kubernetes</summary>

```json
{
  "record_id": "github:kubernetes/kubernetes:2026-10-25",
  "revision": 0,
  "dataset": "github_repositories",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:24:02Z",
  "source_id": "github_rest_api",
  "source_url": "https://api.github.com/repos/kubernetes/kubernetes",
  "license": "GitHub REST API (GitHub terms of service)",
  "backfilled": false,
  "technology_id": "kubernetes",
  "repo": "kubernetes/kubernetes",
  "repo_id": 20580498,
  "full_name": "kubernetes/kubernetes",
  "stars": 128620,
  "forks": 46766,
  "open_issues": 3223,
  "watchers": 3243,
  "size_kb": 1537306,
  "primary_language": "Go",
  "repo_license": "Apache-2.0",
  "topics": [
    "cncf",
    "containers",
    "go",
    "kubernetes"
  ],
  "created_at": "2014-06-06T22:56:04Z",
  "pushed_at": "2026-10-24T15:00:02Z",
  "archived": false,
  "contributors": 5968,
  "commits_last_4_weeks": 834,
  "commits_last_52_weeks": 8765,
  "latest_release_tag": "v1.37.1",
  "latest_release_at": "2026-09-23T19:13:17Z"
}
```

</details>

<details>
<summary><code>package_downloads</code>: daily npm downloads of react (`daily_downloads` shortened)</summary>

```json
{
  "record_id": "downloads:npm:react:2025-10-23:2026-10-22",
  "revision": 0,
  "dataset": "package_downloads",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:29:08Z",
  "source_id": "npm_downloads",
  "source_url": "https://api.npmjs.org/downloads/range/2025-10-23:2026-10-22/react",
  "license": "npm public registry API (npm open source terms)",
  "backfilled": true,
  "technology_id": "react",
  "ecosystem": "npm",
  "package": "react",
  "daily_downloads": {
    "2026-10-18": 22430010,
    "2026-10-19": 0,
    "2026-10-20": 0,
    "2026-10-21": 0,
    "2026-10-22": 42444710
  }
}
```

</details>

<details>
<summary><code>docker_image_pulls</code>: the official PostgreSQL image</summary>

```json
{
  "record_id": "docker:library/postgres:2026-10-25",
  "revision": 0,
  "dataset": "docker_image_pulls",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:24:04Z",
  "source_id": "docker_hub",
  "source_url": "https://hub.docker.com/v2/namespaces/library/repositories/postgres",
  "license": "Docker Hub API (Docker terms of service)",
  "backfilled": false,
  "technology_id": "postgresql",
  "image": "library/postgres",
  "pull_count": 12031073931,
  "star_count": 15039,
  "last_updated": "2026-10-23T07:08:42.186040Z"
}
```

</details>

<details>
<summary><code>cve_daily_counts</code>: the CVE records of one day (`by_cwe` shortened, `by_vendor` shortened)</summary>

```json
{
  "record_id": "cve-day:2026-10-24",
  "revision": 0,
  "dataset": "cve_daily_counts",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:39:03Z",
  "source_id": "nvd_cve_api",
  "source_url": "https://services.nvd.nist.gov/rest/json/cves/2.0?pubStartDate=2026-10-24T00:00:00.000&pubEndDate=2026-10-24T23:59:59.999",
  "license": "Public domain (NVD). This product uses data from the NVD API but is not endorsed or certified by the NVD.",
  "backfilled": false,
  "published_date": "2026-10-24",
  "cves": 76,
  "rejected": 3,
  "by_status": {
    "Deferred": 7,
    "Received": 66,
    "Rejected": 3
  },
  "by_cvss_v3_severity": {
    "CRITICAL": 10,
    "HIGH": 22,
    "LOW": 5,
    "MEDIUM": 34
  },
  "by_cvss_v4_severity": {
    "CRITICAL": 3,
    "HIGH": 5,
    "LOW": 5,
    "MEDIUM": 13
  },
  "unscored": 1,
  "nvd_scored": 0,
  "by_cwe": {
    "CWE-79": 16,
    "CWE-862": 11,
    "CWE-639": 8,
    "CWE-502": 4,
    "CWE-94": 4
  },
  "by_vendor": {
    "unknown": 16,
    "cervantessec": 4,
    "n/a": 3,
    "travisun": 3,
    "faveosuite": 2
  },
  "with_exploit_reference": 0,
  "kev_listed": 0
}
```

</details>

<details>
<summary><code>known_exploited_vulnerabilities</code>: an entry of the KEV catalog</summary>

```json
{
  "record_id": "kev:CVE-2020-29583",
  "revision": 0,
  "dataset": "known_exploited_vulnerabilities",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:38:41Z",
  "source_id": "cisa_kev",
  "source_url": "https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json",
  "license": "CC0-1.0 (CISA KEV)",
  "backfilled": true,
  "cve_id": "CVE-2020-29583",
  "vendor_project": "Zyxel",
  "product": "Multiple Products",
  "vulnerability_name": "Zyxel Multiple Products Use of Hard-Coded Credentials Vulnerability",
  "date_added": "2021-11-03",
  "due_date": "2022-05-03",
  "known_ransomware_use": false,
  "cwe_ids": [
    "CWE-522"
  ],
  "cve_published_at": "2020-12-22T22:15:14Z",
  "cvss_base_score": 9.8,
  "cvss_version": "3.1",
  "cvss_source": "nvd",
  "is_listed": true
}
```

</details>

<details>
<summary><code>rfcs</code>: RFC 9000 (QUIC)</summary>

```json
{
  "record_id": "rfc:9000",
  "revision": 0,
  "dataset": "rfcs",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:28:50Z",
  "source_id": "rfc_editor_index",
  "source_url": "https://www.rfc-editor.org/info/rfc9000",
  "license": "IETF Trust (RFC Editor index metadata)",
  "backfilled": true,
  "rfc_number": 9000,
  "title": "QUIC: A UDP-Based Multiplexed and Secure Transport",
  "publication_year": 2021,
  "publication_month": 5,
  "page_count": 151,
  "author_count": 2,
  "current_status": "PROPOSED STANDARD",
  "publication_status": "PROPOSED STANDARD",
  "stream": "IETF",
  "area": "wit",
  "working_group": "quic",
  "keywords": [
    "multipath",
    "next generations",
    "protocol",
    "sctp++",
    "secure",
    "smart",
    "tcp/2",
    "tcpng",
    "transport",
    "transport-ng"
  ],
  "obsoletes": [],
  "obsoleted_by": [],
  "updates": [],
  "updated_by": [],
  "is_also": [],
  "draft": "draft-ietf-quic-transport-34",
  "has_errata": true,
  "doi": "10.17487/RFC9000"
}
```

</details>

<details>
<summary><code>ietf_draft_activity</code>: Internet-Draft submissions of all groups (`weekly_new_drafts` shortened, `weekly_revisions` shortened)</summary>

```json
{
  "record_id": "ietf-drafts:all:2026-08-24:2026-10-12",
  "revision": 0,
  "dataset": "ietf_draft_activity",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:30:08Z",
  "source_id": "ietf_datatracker",
  "source_url": "https://datatracker.ietf.org/api/v1/doc/newrevisiondocevent/?doc__type=draft",
  "license": "IETF Trust (Datatracker API)",
  "backfilled": true,
  "scope": "all",
  "weekly_new_drafts": {
    "2026-09-21": 54,
    "2026-09-28": 43,
    "2026-10-05": 59,
    "2026-10-12": 80
  },
  "weekly_revisions": {
    "2026-09-21": 208,
    "2026-09-28": 218,
    "2026-10-05": 239,
    "2026-10-12": 323
  }
}
```

</details>

<details>
<summary><code>world_bank_indicators</code>: internet users in Germany (`values` shortened)</summary>

```json
{
  "record_id": "wb:IT.NET.USER.ZS:DEU",
  "revision": 0,
  "dataset": "world_bank_indicators",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:32:30Z",
  "source_id": "worldbank_indicators",
  "source_url": "https://api.worldbank.org/v2/country/DEU/indicator/IT.NET.USER.ZS?format=json",
  "license": "CC-BY-4.0 (World Bank)",
  "backfilled": true,
  "indicator_id": "IT.NET.USER.ZS",
  "indicator_name": "Individuals using the Internet (% of population)",
  "country_code": "DEU",
  "country_name": "Germany",
  "is_aggregate": false,
  "values": {
    "2020": 89.81294133,
    "2021": 91.43060973,
    "2022": 91.62984383,
    "2023": 92.4763763,
    "2024": 93.49999579
  },
  "removed_years": [],
  "source_last_updated": "2026-10-08"
}
```

</details>

<details>
<summary><code>eurostat_indicators</code>: enterprises using AI in Germany</summary>

```json
{
  "record_id": "eurostat:isoc_eb_ai:E_AI_TANY:PC_ENT:DE",
  "revision": 0,
  "dataset": "eurostat_indicators",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:32:32Z",
  "source_id": "eurostat",
  "source_url": "https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/isoc_eb_ai?format=JSON&lang=EN&freq=A&size_emp=GE10&nace_r2=C10-S951_X_K&indic_is=E_AI_TANY&unit=PC_ENT&geo=DE",
  "license": "Eurostat (reuse authorised with acknowledgement of the source)",
  "backfilled": true,
  "dataset_code": "isoc_eb_ai",
  "indicator": "E_AI_TANY",
  "indicator_label": "Enterprises using at least one of the AI technologies: AI_TTM, AI_TSR, AI_TNLG, AI_TIR, AI_TML, AI_TPA, AI_TAR, E_AI_TPVSG",
  "unit": "PC_ENT",
  "geo": "DE",
  "values": {
    "2021": 10.56,
    "2023": 11.55,
    "2024": 19.75,
    "2025": 25.97
  },
  "source_updated": "2026-06-15T09:00:00Z"
}
```

</details>

<details>
<summary><code>ip_address_delegations</code>: resources of holders in Germany at the RIPE NCC</summary>

```json
{
  "record_id": "nro:2026-10-24:ripencc:DE:assigned",
  "revision": 0,
  "dataset": "ip_address_delegations",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:32:49Z",
  "source_id": "nro_delegated_stats",
  "source_url": "https://ftp.ripe.net/pub/stats/ripencc/nro-stats/20261024/nro-delegated-stats",
  "license": "Derived counts from the NRO extended delegated statistics (AFRINIC, APNIC, ARIN, LACNIC, RIPE NCC)",
  "backfilled": false,
  "registry": "ripencc",
  "country": "DE",
  "status": "assigned",
  "ipv4_addresses": 126279808,
  "ipv4_ranges": 10815,
  "ipv6_slash32_equivalents": 24386.0128326416,
  "ipv6_prefixes": 3106,
  "asns": 3252,
  "asn_ranges": 3252,
  "file_date": "2026-10-24"
}
```

</details>

<details>
<summary><code>bgp_routing_table</code>: the IPv6 routing table (`daily_prefixes` shortened, `daily_ases` shortened)</summary>

```json
{
  "record_id": "bgp:v6:2003-02-10:2026-10-24",
  "revision": 0,
  "dataset": "bgp_routing_table",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:33:45Z",
  "source_id": "potaroo_bgp",
  "source_url": "https://bgp.potaroo.net/v6/as2.0/bgp-active.txt",
  "license": "bgp.potaroo.net (Geoff Huston, APNIC); no license published",
  "backfilled": true,
  "ip_version": 6,
  "daily_prefixes": {
    "2026-10-20": 258832,
    "2026-10-21": 258923,
    "2026-10-22": 258894,
    "2026-10-23": 259660,
    "2026-10-24": 259597
  },
  "daily_ases": {
    "2026-10-20": 37807,
    "2026-10-21": 37817,
    "2026-10-22": 37821,
    "2026-10-23": 37861,
    "2026-10-24": 37864
  }
}
```

</details>

<details>
<summary><code>ipv6_adoption</code>: IPv6 adoption in Germany (`daily_capable_pct` shortened, `daily_preferred_pct` shortened, `daily_samples` shortened)</summary>

```json
{
  "record_id": "ipv6:DE:2013-10-08:2026-10-22",
  "revision": 0,
  "dataset": "ipv6_adoption",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:34:05Z",
  "source_id": "apnic_labs_ipv6",
  "source_url": "https://data1.labs.apnic.net/v6stats/v6economy/DE.json",
  "license": "APNIC Labs IPv6 measurement (re-use with attribution permitted)",
  "backfilled": true,
  "economy": "DE",
  "daily_capable_pct": {
    "2026-10-18": 72.2058,
    "2026-10-19": 72.8895,
    "2026-10-20": 73.2426,
    "2026-10-21": 73.6498,
    "2026-10-22": 73.5147
  },
  "daily_preferred_pct": {
    "2026-10-18": 70.2752,
    "2026-10-19": 70.4267,
    "2026-10-20": 70.5446,
    "2026-10-21": 70.8261,
    "2026-10-22": 70.7613
  },
  "daily_samples": {
    "2026-10-18": 381651,
    "2026-10-19": 527327,
    "2026-10-20": 508240,
    "2026-10-21": 470976,
    "2026-10-22": 462743
  }
}
```

</details>

<details>
<summary><code>market_shares</code>: AI chatbot shares worldwide (`monthly_shares` shortened)</summary>

```json
{
  "record_id": "statcounter:ai_chatbot:ww:2025-04:2026-08",
  "revision": 0,
  "dataset": "market_shares",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:37:53Z",
  "source_id": "statcounter",
  "source_url": "https://gs.statcounter.com/chart.php?device=Desktop%20%26%20Mobile%20%26%20Tablet%20%26%20Console&device_hidden=desktop%2Bmobile%2Btablet%2Bconsole&multi-device=true&statType_hidden=ai_chatbot&region_hidden=ww&granularity=monthly&statType=AI%20Chatbot&region=Worldwide&fromInt=202503&toInt=202608&fromMonthYear=2025-03&toMonthYear=2026-08&csv=1",
  "license": "CC-BY-SA-3.0 (StatCounter Global Stats, https://gs.statcounter.com)",
  "backfilled": true,
  "statistic": "ai_chatbot",
  "region": "ww",
  "monthly_shares": {
    "2026-07-01": {
      "ChatGPT": 77.89,
      "Perplexity": 5.86,
      "Google Gemini": 9.93,
      "Microsoft Copilot": 3.07,
      "Claude": 3.2,
      "Deepseek": 0.03,
      "Other": 0.01
    },
    "2026-08-01": {
      "ChatGPT": 79.4,
      "Perplexity": 4.34,
      "Google Gemini": 10.93,
      "Microsoft Copilot": 2.77,
      "Claude": 2.53,
      "Deepseek": 0.02,
      "Other": 0.0
    }
  }
}
```

</details>

<details>
<summary><code>supercomputer_lists</code>: the latest TOP500 edition (`systems_by_country` shortened, `rmax_by_country_tflops` shortened, `systems_by_manufacturer` shortened)</summary>

```json
{
  "record_id": "top500:2026-06",
  "revision": 0,
  "dataset": "supercomputer_lists",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:38:03Z",
  "source_id": "top500",
  "source_url": "https://www.top500.org/lists/top500/2026/06/download/TOP500_202606_all.xml/",
  "license": "Aggregates derived from the TOP500 lists (TOP500.org)",
  "backfilled": true,
  "list_edition": "2026-06-01",
  "systems": 500,
  "total_rmax_tflops": 18732742.1618,
  "rank1_rmax_tflops": 2198400.0,
  "rank500_rmax_tflops": 2661.46,
  "rank1_system": "LineShine",
  "rank1_country": "China",
  "total_cores": 152702044,
  "total_power_kw": 415879.8,
  "systems_with_power": 200,
  "systems_by_country": {
    "United States": 161,
    "Japan": 44,
    "Germany": 41,
    "China": 31,
    "France": 21
  },
  "rmax_by_country_tflops": {
    "United States": 7031438.87,
    "China": 2377225.6039,
    "Japan": 1517867.86,
    "Italy": 1450040.92,
    "Germany": 1402709.48
  },
  "systems_by_manufacturer": {
    "Lenovo": 130,
    "HPE": 119,
    "Bull": 58,
    "DELL": 49,
    "Nvidia": 36
  },
  "systems_with_accelerator": null
}
```

</details>

<details>
<summary><code>web_metrics</code>: the HTTPS share of mobile pages (`monthly_values` shortened)</summary>

```json
{
  "record_id": "httparchive:pctHttps:mobile:2016-01-01:2026-10-01",
  "revision": 0,
  "dataset": "web_metrics",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:38:03Z",
  "source_id": "httparchive",
  "source_url": "https://cdn.httparchive.org/v1/static/reports/pctHttps.json",
  "license": "HTTP Archive (free use, attribution requested)",
  "backfilled": true,
  "metric": "pctHttps",
  "client": "mobile",
  "unit": "percent",
  "monthly_values": {
    "2026-06-01": 99.21,
    "2026-07-01": 99.3,
    "2026-08-01": 99.28,
    "2026-09-01": 99.33,
    "2026-10-01": 99.41
  }
}
```

</details>

<details>
<summary><code>job_postings</code>: software development job postings in the United States (`daily_index` shortened)</summary>

```json
{
  "record_id": "jobs:US:software-development:2020-02-01:2026-10-16",
  "revision": 0,
  "dataset": "job_postings",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:32:29Z",
  "source_id": "indeed_job_postings",
  "source_url": "https://raw.githubusercontent.com/hiring-lab/job_postings_tracker/master/US/job_postings_by_sector_US.csv",
  "license": "CC-BY-4.0 (Indeed Hiring Lab)",
  "backfilled": true,
  "country": "US",
  "category": "Software Development",
  "seasonally_adjusted": true,
  "daily_index": {
    "2026-10-12": 78.04,
    "2026-10-13": 78.12,
    "2026-10-14": 78.38,
    "2026-10-15": 78.66,
    "2026-10-16": 78.86
  }
}
```

</details>

<details>
<summary><code>ai_job_postings</code>: share of job postings that mention AI in the United States (`daily_share_pct` shortened)</summary>

```json
{
  "record_id": "ai-jobs:US:2019-01-01:2026-09-30",
  "revision": 0,
  "dataset": "ai_job_postings",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:32:19Z",
  "source_id": "indeed_ai_tracker",
  "source_url": "https://raw.githubusercontent.com/hiring-lab/ai-tracker/main/AI_posting.csv",
  "license": "CC-BY-4.0 (Indeed Hiring Lab)",
  "backfilled": true,
  "country": "US",
  "daily_share_pct": {
    "2026-09-26": 7.29309533207873,
    "2026-09-27": 7.30375656977849,
    "2026-09-28": 7.32025176043087,
    "2026-09-29": 7.32689967995836,
    "2026-09-30": 7.33818434887748
  }
}
```

</details>

<details>
<summary><code>llm_prices</code>: an offering of a language model</summary>

```json
{
  "record_id": "llm-price:claude-haiku-5-5",
  "revision": 0,
  "dataset": "llm_prices",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:24:45Z",
  "source_id": "litellm_model_prices",
  "source_url": "https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json",
  "license": "MIT (LiteLLM model price list)",
  "backfilled": false,
  "model_key": "claude-haiku-5-5",
  "provider": "anthropic",
  "mode": "chat",
  "input_price_usd_per_mtok": 0.1,
  "output_price_usd_per_mtok": 0.5,
  "cached_input_price_usd_per_mtok": 0.01,
  "batch_input_price_usd_per_mtok": 0.05,
  "batch_output_price_usd_per_mtok": 0.25,
  "max_input_tokens": 1000000,
  "max_output_tokens": 128000,
  "supports_function_calling": true,
  "supports_vision": true,
  "supports_reasoning": true,
  "supports_prompt_caching": true,
  "supports_web_search": true,
  "deprecation_date": null,
  "pricing_page": "https://platform.claude.com/docs/en/models/haiku-5-5/overview",
  "is_listed": true
}
```

</details>

<details>
<summary><code>ai_models</code>: a recent frontier model in the Epoch AI database</summary>

```json
{
  "record_id": "epoch-model:grok-3:bf105335",
  "revision": 0,
  "dataset": "ai_models",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:28:41Z",
  "source_id": "epoch_ai",
  "source_url": "https://epoch.ai/data/all_ai_models.csv",
  "license": "CC-BY-4.0 (Epoch AI)",
  "backfilled": true,
  "model_name": "Grok 3",
  "organization": "xAI",
  "organization_categories": [
    "Industry"
  ],
  "countries": [
    "United States of America"
  ],
  "publication_date": "2025-02-17",
  "domains": [
    "Language",
    "Vision",
    "Multimodal"
  ],
  "tasks": [
    "Chat",
    "Language modeling/generation",
    "Question answering",
    "Code generation",
    "Visual question answering"
  ],
  "notability_criteria": [
    "Training cost"
  ],
  "frontier_model": true,
  "parameters": 3000000000000.0,
  "training_compute_flop": 3.5e+26,
  "training_dataset_size": null,
  "training_time_hours": 2160.0,
  "training_hardware": [
    "NVIDIA H100 SXM5 80GB"
  ],
  "hardware_quantity": 80000.0,
  "training_compute_cost_usd_2023": 217835545.5267339,
  "training_power_draw_watts": 109948656.20196915,
  "finetune_compute_flop": null,
  "post_training_compute_flop": null,
  "compute_estimation_method": "Hardware,Comparison with other models",
  "confidence": "Likely",
  "model_accessibility": "API access",
  "open_weights": false,
  "training_code_accessibility": "Unreleased",
  "base_model": null,
  "hugging_face_developer_id": null,
  "epoch_last_modified": "2026-06-03T15:53:16Z",
  "is_listed": true
}
```

</details>

<details>
<summary><code>ml_hardware</code>: an accelerator in the Epoch AI hardware database (`ml_models` shortened)</summary>

```json
{
  "record_id": "epoch-hardware:nvidia-h100-sxm5-80gb:01af8f4f",
  "revision": 0,
  "dataset": "ml_hardware",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:28:43Z",
  "source_id": "epoch_ai",
  "source_url": "https://epoch.ai/data/ml_hardware.csv",
  "license": "CC-BY-4.0 (Epoch AI)",
  "backfilled": true,
  "hardware_name": "NVIDIA H100 SXM5 80GB",
  "manufacturer": "NVIDIA",
  "hardware_type": "GPU",
  "release_date": "2022-09-20",
  "release_price_usd": 33600.0,
  "fp64_flops": 33450000000000.0,
  "fp32_flops": 66910000000000.0,
  "tf32_flops": 494700000000000.0,
  "fp16_flops": 133800000000000.0,
  "tensor_fp16_bf16_flops": 989500000000000.0,
  "fp8_flops": 1979000000000000.0,
  "fp4_flops": null,
  "int8_ops": 1979000000000000.0,
  "int4_ops": null,
  "memory_bytes": 80000000000.0,
  "memory_bandwidth_bytes_per_s": 3350000000000.0,
  "intranode_bandwidth_bytes_per_s": 900000000000.0,
  "internode_bandwidth_bits_per_s": 400000000000.0,
  "tdp_watts": 700.0,
  "foundry": "TSMC",
  "process_size_nm": 5.0,
  "transistors_millions": 80000.0,
  "die_size_mm2": 814.0,
  "ml_models": [
    "Inflection-1",
    "Inflection-2",
    "MPT-30B",
    "StarCoder 2 7B",
    "Llama 3-70B"
  ],
  "epoch_last_modified": "2026-10-21T01:36:38Z",
  "is_listed": true
}
```

</details>

<details>
<summary><code>ai_capability_scores</code>: an Epoch Capabilities Index score</summary>

```json
{
  "record_id": "epoch-eci:stablelm-tuned-alpha-7b:db9ae694",
  "revision": 0,
  "dataset": "ai_capability_scores",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:28:44Z",
  "source_id": "epoch_ai",
  "source_url": "https://epoch.ai/data/benchmark_data.zip",
  "license": "CC-BY-4.0 (Epoch AI)",
  "backfilled": true,
  "model_name": "stablelm-tuned-alpha-7b",
  "display_name": "stablelm-tuned-alpha-7b",
  "eci": 54.81,
  "eci_ci_low": 28.52,
  "eci_ci_high": 71.34,
  "model_date": "2023-04-19",
  "organization": null,
  "country": null,
  "model_accessibility": "Unknown",
  "accessibility_group": "Other",
  "is_listed": true
}
```

</details>

<details>
<summary><code>arxiv_submissions</code>: weekly submissions in cs.LG (`weekly_submissions` shortened)</summary>

```json
{
  "record_id": "arxiv:cs.LG:2026-08-17:2026-10-05",
  "revision": 0,
  "dataset": "arxiv_submissions",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:29:32Z",
  "source_id": "arxiv_api",
  "source_url": "https://export.arxiv.org/api/query?search_query=cat%3Acs.LG+AND+submittedDate%3A%5B202608170000+TO+202610112359%5D&max_results=1",
  "license": "CC0-1.0 (arXiv metadata)",
  "backfilled": true,
  "category": "cs.LG",
  "category_name": "Machine Learning",
  "weekly_submissions": {
    "2026-09-14": 1036,
    "2026-09-21": 1499,
    "2026-09-28": 2345,
    "2026-10-05": 1785
  }
}
```

</details>

<details>
<summary><code>hackernews_stories</code>: a story that names a tracked technology in its title</summary>

```json
{
  "record_id": "hn-story:50119991",
  "revision": 0,
  "dataset": "hackernews_stories",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:24:50Z",
  "source_id": "hn_algolia",
  "source_url": "https://news.ycombinator.com/item?id=50119991",
  "license": "Hacker News content (Y Combinator) via the HN Search API by Algolia; metadata only",
  "backfilled": true,
  "story_id": "50119991",
  "created_at": "2026-10-16T15:55:40Z",
  "title": "Postgres 19 delayed after AI reviewers find more bugs than humans can fix",
  "url": "https://www.theregister.com/databases/2026/10/16/postgres-19-delayed-after-ai-reviewers-find-more-bugs-than-humans-can-fix/5303471",
  "domain": "theregister.com",
  "story_type": "story",
  "points": 227,
  "comments": 93,
  "technology_ids": [
    "postgresql"
  ]
}
```

</details>

<details>
<summary><code>hackernews_mentions</code>: weekly mentions of a term</summary>

```json
{
  "record_id": "hn-mentions:kubernetes:kubernetes:2026-09-21:2026-10-12",
  "revision": 0,
  "dataset": "hackernews_mentions",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:25:07Z",
  "source_id": "hn_algolia",
  "source_url": "https://hn.algolia.com/api/v1/search?query=kubernetes&tags=story&restrictSearchableAttributes=title&typoTolerance=false&queryType=prefixNone&numericFilters=created_at_i%3E%3D1789948800%2Ccreated_at_i%3C1792368000&hitsPerPage=0",
  "license": "Hacker News content (Y Combinator) via the HN Search API by Algolia; metadata only",
  "backfilled": true,
  "technology_id": "kubernetes",
  "term": "kubernetes",
  "weekly_stories": {
    "2026-09-21": 6,
    "2026-09-28": 5,
    "2026-10-05": 18,
    "2026-10-12": 6
  },
  "weekly_comments": {
    "2026-09-21": 42,
    "2026-09-28": 118,
    "2026-10-05": 67,
    "2026-10-12": 46
  },
  "approximate_weeks": []
}
```

</details>

<details>
<summary><code>huggingface_repos</code>: a model repository of an organization</summary>

```json
{
  "record_id": "hf-repo:model:Qwen/Qwen3.5-4B",
  "revision": 0,
  "dataset": "huggingface_repos",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:24:39Z",
  "source_id": "huggingface_hub",
  "source_url": "https://huggingface.co/Qwen/Qwen3.5-4B",
  "license": "Hugging Face Hub metadata (Hugging Face terms of service)",
  "backfilled": true,
  "repo_type": "model",
  "repo_id": "Qwen/Qwen3.5-4B",
  "organization": "Qwen",
  "created_at": "2026-02-27T14:45:03Z",
  "pipeline_tag": "image-text-to-text",
  "library_name": "transformers",
  "repo_license": "apache-2.0",
  "base_models": [
    "Qwen/Qwen3.5-4B-Base"
  ],
  "base_model_relation": "finetune",
  "parameters": 4659865088,
  "gated": "false"
}
```

</details>

<details>
<summary><code>huggingface_repo_stats</code>: download statistics of a model repository</summary>

```json
{
  "record_id": "hf-stats:model:Qwen/Qwen3.5-4B:2026-10-25",
  "revision": 0,
  "dataset": "huggingface_repo_stats",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:24:39Z",
  "source_id": "huggingface_hub",
  "source_url": "https://huggingface.co/Qwen/Qwen3.5-4B",
  "license": "Hugging Face Hub metadata (Hugging Face terms of service)",
  "backfilled": false,
  "repo_type": "model",
  "repo_id": "Qwen/Qwen3.5-4B",
  "rank": 40,
  "downloads_30d": 7430684,
  "downloads_all_time": 54705874,
  "likes": 1123,
  "trending_score": 23.0
}
```

</details>

<details>
<summary><code>huggingface_hub_totals</code>: totals of the Hub</summary>

```json
{
  "record_id": "hf-totals:2026-10-25",
  "revision": 0,
  "dataset": "huggingface_hub_totals",
  "schema_version": "1.0",
  "observed_at": "2026-10-25T10:24:44Z",
  "source_id": "huggingface_hub",
  "source_url": "https://huggingface.co",
  "license": "Hugging Face Hub metadata (Hugging Face terms of service)",
  "backfilled": false,
  "models": 3185476,
  "datasets": 1105071,
  "spaces": 1509015,
  "user_repos_in_top_models": 4,
  "user_repos_in_top_datasets": 8
}
```

</details>

## Sources and Fetch Rules

- **APIs and data files:** Wikimedia and Wikidata, Stack Exchange, GitHub, npm, pypistats.org, crates.io, Docker Hub, endoflife.date, LiteLLM (GitHub), Epoch AI, Hugging Face, arXiv, HN Search (Algolia), NVD, CISA, RFC Editor, IETF Datatracker, World Bank, Eurostat, Indeed Hiring Lab (GitHub), NRO (RIPE NCC FTP), bgp.potaroo.net, APNIC Labs, StatCounter, TOP500 and HTTP Archive. The table in [project_architecture.md](project_architecture.md#6-sources-and-fetch-rules) lists access, rate limits and terms per source.
- **User-Agent:** every request identifies the pipeline with `TechDataset/0.1 (+https://github.com/kleinnconrad/dataset.technology)`. No personal data is sent.
- **robots.txt:** documented APIs and data files offered for programmatic use are called under their terms and rate limits. Requests to websites are checked against the robots.txt of their host with the longest-match rule of RFC 9309; crawl delays are honored.
- **Bot protection:** a source that answers with HTTP 401/403, a challenge page or a CAPTCHA gets no further requests in the run, and the collector reports an error, which marks the run as failed. The pipeline does not use a headless browser.
- **Rate limits and quotas:** every host has a minimum interval between requests (`HOST_INTERVALS` in [src/pipeline.py](src/pipeline.py)). An exhausted quota stops the collector, which continues in the next run.
- **Attribution:** the counts in `stackoverflow_questions` come from the Stack Exchange Network (https://stackexchange.com) through the Stack Exchange API; the attribution of all sources is listed in [data/LICENSE.md](data/LICENSE.md).
- **Sources not used:** OpenRouter, Azure Retail Prices, SEC EDGAR, ecosyste.ms, Google IPv6 statistics, Cloudflare Radar, PeeringDB and RIPEstat were checked and are not collected because of their terms or licenses; see [project_architecture.md](project_architecture.md#12-implementation-status).

## Pipeline

```mermaid
sequenceDiagram
    participant Action as GitHub Actions
    participant Run as main.py / pipeline.py
    participant Snap as Snapshot sources
    participant Change as Change and event sources
    participant Series as Series sources
    participant Ref as Reference data
    participant Store as storage.py / state.py

    Action->>Run: Pipeline run (Tuesdays and Fridays, 02:07 Europe/Berlin)
    Run->>Store: Registry entries (technologies)
    Run->>Snap: GitHub, Docker Hub, Hugging Face, LLM prices
    Run->>Change: NVD and CISA KEV, Hacker News, Epoch AI, endoflife.date, RFC Editor
    Run->>Series: Pageviews, Stack Overflow, package downloads, arXiv, IETF drafts, job postings (monthly)
    Run->>Ref: World Bank, Eurostat, NRO, BGP, IPv6, StatCounter, TOP500, HTTP Archive (monthly)
    Run->>Store: Records and seen stores per collector
    Action->>Action: Update the README overview, commit data/
```

Collectors whose values are lost when a run is missed run first; series collectors fetch all periods since their last stored period and can catch up later. Collectors with `min_days_between_runs` run only when their last complete run is old enough: 6 days for weekly collectors, 27 days for monthly ones. A run that stops early or ends with an error is not complete, so the collector runs again in the next run.

**Run deadline.** The collectors start no new work 40 minutes after the start of the run (`RUN_DEADLINE_MINUTES`), so that the workflow commits the data before its timeout of 45 minutes. A collector that stops at the deadline or at an exhausted quota has the status `partial` and continues in the next run. A collector that has not started by then is deferred to the next run (status `deferred`) if it runs at an interval and its last complete run is less than its interval plus 7 days old; otherwise it is skipped, which marks the run as failed.

Each collector runs in isolation: a failure is logged in `data/state/collectors.json` and the run log, the other collectors continue, and the data already written is kept. The run then ends with exit code 1, so that the workflow fails visibly.

## Data Files

| Path | Content |
|---|---|
| `data/<dataset>/year=YYYY/month=MM/<dataset>_YYYY-MM-DD.json` | Records of a dataset observed on one UTC day |
| `data/state/seen/<dataset>.json` | Items already written, with content hash, revision and the last stored period; large stores are split into `seen/<dataset>/<shard>.json` |
| `data/state/collectors.json` | First run, last run, failures and cursor per collector |
| `data/state/run_log.jsonl` | One line per run with the outcome and counters of each collector |
| `data/LICENSE.md` | License and attribution of the data |

Each data file is a JSON list with one record per line. The folder names `year=` and `month=` let DuckDB, Polars and pyarrow read a dataset as one table:

```python
import duckdb
prices = duckdb.sql("select * from read_json('data/llm_prices/**/*.json', hive_partitioning=true)").df()
```

## Workflows

| Workflow | Schedule | Purpose |
|---|---|---|
| `pipeline.yml` | Tuesdays and Fridays, 02:07 Europe/Berlin | Runs the due collectors (timeout 45 minutes), updates the overview and commits `data/` and `README.md` |
| `notify.yml` | After each `normal` or `backfill` run of `pipeline.yml` | Posts a summary of the run (status and records per collector, remaining API quotas) as a commit comment that mentions the repository owner |
| `source_review.yml` | First day of every month, 07:17 Europe/Berlin | Checks the registry identifiers and the collector health, proposes new technologies, and opens a pull request with the changes of `config/technologies.toml` (or an issue with findings that need a decision by hand) |
| `ci.yml` | Pull requests, pushes to `main` | Lint, tests and commit message checks |

**Registry review.** `source_review.yml` (code in [src/source_review.py](src/source_review.py)) keeps the registry current; its changes take effect when the pull request from the branch `registry-review` is merged.
- **Identifiers:** every identifier of the active technologies is checked against its source. Renames are fixed automatically (moved GitHub repositories, endoflife.date aliases, merged Wikidata items). Identifiers that no longer exist (deleted or merged Stack Overflow tags, removed packages, repositories or products) and archived repositories are listed for a decision by hand; entries are never removed automatically.
- **Collector health:** collectors that failed in two or more consecutive runs or whose last complete run is overdue are listed.
- **Additions:** Gemini with Google Search (`GEMINI_API_KEY`) proposes up to three missing technologies per domain. A proposal is admitted only if its English Wikipedia article resolves to a Wikidata item that is not yet in the registry; its other identifiers are kept only if they exist and belong to no other entry. At most five technologies are added per review. A manual run can turn the search off.
- **Notification:** a pull request or issue mentions the repository owner. The next review rebuilds the branch, so merge or close the pull request before the first day of the next month. Review the `hn_terms` of added technologies for ambiguity before merging.

**Manual runs.** The workflows can be started by hand: open the **Actions** tab, select **Tech Dataset Pipeline** (or **CI**), click **Run workflow**, and choose the branch and the inputs. The button appears once the workflow file is on the default branch. The modes of `pipeline.yml`:
- `normal`: same as the scheduled run; commits the data.
- `backfill`: imports the available history of all collectors without the per-run caps and the intervals, and commits it (timeout 240 minutes, deadline 225 minutes). Run it once before the first `normal` run (see [Setup](#setup)).
- `shadow`: runs on a copy of the state in a temporary folder and uploads the output as an artifact; nothing is committed.
- `dry-run`: runs the collectors without writing any data; the log lists the counts per collector.

The input `collectors` restricts a manual run to a comma-separated list of collectors, e.g. `llm_prices,release_cycles`; selected collectors run even if they are not due.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `GITHUB_TOKEN` | none | Token for the GitHub REST API; the workflow passes its own token (1,000 requests per hour). Without a token the limit is 60 requests per hour. |
| `STACKEXCHANGE_KEY` | none | Stack Exchange API key (optional): 10,000 instead of 300 requests per day, independent of other users of the runner's IP address |
| `NVD_API_KEY` | none | NVD API key (optional): 50 instead of 5 requests per 30 seconds |
| `GEMINI_API_KEY` | none | Gemini API key for the search of new technologies in the registry review (optional; without it the review only checks the registry) |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Model of the registry review. A Gemini 3 or later model: the requests set a thinking level, which Gemini 2.5 models reject |
| `RUN_DEADLINE_MINUTES` | 40 | Minutes after the start after which the collectors start no new work (225 in `backfill` runs) |
| `COLLECTORS` | all due | Comma-separated list of collectors to run; listed collectors run even if they are not due |

Fixed thresholds, such as the history imported for a new entity or the size of the Hugging Face top lists, are constants in the modules that use them.

## Running Locally

```bash
uv sync
uv run python src/main.py --dry-run --collectors llm_prices          # read one source, write nothing
uv run python src/main.py --collectors technologies,release_cycles   # selected collectors
uv run python src/main.py --backfill                                 # import the available history
uv run python src/generate_dataset_overview.py                       # README overview
```

Secrets are read from a `.env` file in the repository root (`GITHUB_TOKEN=...`, `STACKEXCHANGE_KEY=...`, `NVD_API_KEY=...`); the file is listed in `.gitignore`. Local runs write to `~/Downloads/tech_dataset/` unless `--output-dir` is given; in GitHub Actions they write to `data/`.

## Continuous Integration

The `CI` workflow runs on every pull request and on pushes to `main`:

| Job | Checks |
|---|---|
| `Lint` | `uv.lock` matches `pyproject.toml`; `ruff check`; `actionlint` (including `shellcheck`) on the workflow files |
| `Tests` | The tests in `tests/` on Python 3.11 and 3.14. They run offline with a fake web, check every collector against recorded responses, validate the registry, and check that the data model and the example records of this README match the schema. |
| `Conventional Commits` | Every commit of a pull request follows the Conventional Commits format (pull requests only) |
| `CI passed` | Succeeds only if all jobs above succeeded or were skipped; use it as the required status check of `main` |

Dependencies are managed with [uv](https://docs.astral.sh/uv/): `pyproject.toml` declares them, `uv.lock` pins them, and Dependabot proposes weekly updates. Run the checks locally before pushing:

```bash
uv lock --check
uv run ruff check .
uv run pytest
```

## Setup

1. Under **Settings > Actions > General > Workflow permissions**, choose read and write permissions, so that the workflows can push data and post the run summary.
2. Under the same settings page, allow GitHub Actions to create and approve pull requests, so that the registry review can open its pull request.
3. Optional: add the repository secrets `GEMINI_API_KEY` (registry review), `STACKEXCHANGE_KEY` (register an application at https://stackapps.org/apps/oauth/register) and `NVD_API_KEY` (request at https://nvd.nist.gov/developers/request-an-api-key) under **Settings > Secrets and variables > Actions**. Without them the collectors use the lower quotas: the Stack Exchange quota without key is shared with other users of the runner's IP address, so the collector may stop early and continue in the next run.
4. Start `pipeline.yml` once by hand in the mode `backfill` before the first scheduled run. It imports the history that the sources provide (e.g. pageviews since July 2015, the BGP table since 1988, all RFCs, the Epoch AI databases, the World Bank indicators since 1960, the TOP500 lists since 1993). Collectors that do not finish within the deadline continue in the following runs.

## License
- **Data** (`data/`): Open Database License (ODbL) 1.0, individual contents under the Database Contents License (DbCL) 1.0 unless the field `license` of a record names other terms, see [data/LICENSE.md](data/LICENSE.md). The sources and their attribution are listed there.
