# Goozali Jobs

Search open tech jobs in Israel from your AI assistant. Goozali collects jobs from the career pages of companies hiring in Israel
and links every job to the employer's own posting.

## What you can ask

- "Find backend developer jobs in Tel Aviv"
- "Which junior data jobs in Israel are hybrid?"
- "Show me the full description of the second one"

## Tools

- `search_jobs`: open jobs by words, field, city, level, work mode or company.
- `get_job`: one job with its full description.
- `my_usage`: how many calls you have left today.
- `get_profile`: a code that stands for the connected account. It has no name or email in it.

The tools only read job listings. They cannot see your profile or CV, and they cannot apply for you.

## Installing in Claude Code

```
/plugin install goozali-jobs --marketplace AviLewis/goozali-plugin
```

## Connecting

The server is `https://goozali.com/api/v1/mcp`. Your assistant opens a page where you sign in to Goozali and approve the connection.
You can remove the connection at any time from your Goozali profile. A free Goozali account is enough. It has a daily limit: ask "How many Goozali searches do I have left today?" to see it.

Help: https://goozali.com/contact. Privacy: https://goozali.com/privacy. Terms: https://goozali.com/terms.
