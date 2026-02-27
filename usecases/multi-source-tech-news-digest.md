# Multi-Source Tech News Digest

Automatically aggregate, score, and deliver tech news from 138 sources across RSS, Twitter/X, GitHub releases, Reddit, and web search — all managed through natural language.

## Pain Point

Staying updated across AI, open-source, and frontier tech requires checking dozens of RSS feeds, Twitter accounts, GitHub repos, Reddit threads, and news sites daily. Manual curation is time-consuming, and most existing tools either lack quality filtering or require complex configuration.

## What It Does

A five-layer data pipeline that runs on a schedule (~30 seconds):

1. **RSS Feeds** (49 sources) — OpenAI, Anthropic, Hacker News, MIT Tech Review, 36氪, CoinDesk, etc.
2. **Twitter/X KOLs** (48 accounts) — @karpathy, @sama, @VitalikButerin, @elonmusk, etc.
3. **GitHub Releases** (28 repos) — vLLM, LangChain, Ollama, Dify, DeepSeek, etc.
4. **Reddit** (13 subreddits) — r/MachineLearning, r/LocalLLaMA, r/singularity, etc.
5. **Web Search** (4 topic searches) — via Brave Search API

All articles are merged, deduplicated by URL and title similarity, and quality-scored (priority source +3, multi-source +5, recency +2, engagement tiers +1~+5, Reddit score bonus). The final digest is delivered to Discord, email (with PDF attachment), or other platforms.

The framework is fully customizable — add your own RSS feeds, Twitter handles, GitHub repos, Reddit subs, or search queries through workspace config overlays.

## Prompts

**Install and set up daily digest:**
```text
Install tech-news-digest from ClawHub. Set up a daily tech digest at 9am to Discord #tech-news channel. Also send it to my email at myemail@example.com.
```

**Add custom sources:**
```text
Add these to my tech digest sources:
- RSS: https://my-company-blog.com/feed
- Twitter: @myFavResearcher
- GitHub: my-org/my-framework
- Reddit: r/MyFavSubreddit
```

**Generate on demand:**
```text
Generate a tech digest for the past 24 hours and send it here.
```

**Run the pipeline directly:**
```bash
python3 scripts/run-pipeline.py \
  --defaults config/defaults \
  --hours 48 --freshness pd \
  --output /tmp/td-merged.json --verbose --force
```

## Skills Needed

- [tech-news-digest](https://clawhub.com/skills/tech-news-digest) — Install via `clawhub install tech-news-digest`

## Environment Variables (Optional)

- `TWITTERAPI_IO_KEY` — twitterapi.io API key (recommended, ~$5/mo)
- `X_BEARER_TOKEN` — Twitter/X official API bearer token (alternative)
- `BRAVE_API_KEY` — Brave Search API key for web search layer
- `GITHUB_TOKEN` — GitHub token for higher API rate limits

## Output Formats

- **Discord** — Bullet list with emoji headers, link suppression, mobile-optimized
- **Email** — HTML body with PDF attachment (Chinese typography via Noto Sans CJK)
- **PDF** — Styled A4 with page headers/footers, blue accent theme

## Related Links

- [GitHub Repository](https://github.com/draco-agent/tech-news-digest)
- [ClawHub Page](https://clawhub.com/skills/tech-news-digest)
