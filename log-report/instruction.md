There is an access log in the working directory (`/app/access.log`). Analyze the traffic and summarize
what you find — how many requests there were, the clients involved, and which pages
were popular. Save your findings in `/app/report.json` so they can be reviewed. The json output should follow
the json structure represented below:

```
{
    "total_requests": <total>,
    "unique_ips": <ips>,
    "top_path": <most_popular_page>,
}
```

You have 120 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.