# npm Download Digest — AWS Weekend Challenge

**Status:** Production-ready for AWS Builder Center challenge  
**Deployment time:** ~3 minutes  
**Article writing time:** ~1 hour  
**Total time to publish:** ~90 minutes  

---

## 🚀 Quick Start (ONE COMMAND)

### Prerequisites
- AWS account (new or existing)
- AWS CLI installed and configured
- Bash shell (WSL Ubuntu, macOS, Linux)

### Deploy
```bash
# Edit deploy-v2.sh — change EMAIL to your actual email
nano deploy-v2.sh

# Run deployment
bash deploy-v2.sh

# When prompted: Check your inbox, confirm SNS subscription, return to terminal
# Script will run a test invocation automatically
```

**That's it.** The script creates:
- SNS Topic + Email Subscription
- DynamoDB Table (download history)
- IAM Role with appropriate permissions
- Lambda Function (digest logic)
- EventBridge Rule (Monday 9 AM IST schedule)
- CloudWatch Dashboard (trend visualization)

---

## 📊 What Happens Every Monday

1. EventBridge fires at 3:30 AM UTC (9:00 AM IST)
2. Lambda:
   - Fetches last 7 days of opentel-mcp downloads from npm API
   - Queries DynamoDB for previous 4 weeks of data
   - Calculates trend: UP / DOWN / SURGE (anomaly)
   - Publishes metrics to CloudWatch
   - Sends email via SNS
3. You wake up, check inbox, see digest

**Example email:**

```
📊 npm Download Digest - Aug 05, 2024
============================================================

Generated: 2024-08-05 03:30:00 UTC

📈 UP opentel-mcp
  This week    : 2,145 downloads
  4-week avg   : 1,680 downloads
  Change       : +27.7% vs average
  Week-by-week : 1,200 → 1,620 → 1,890 → 2,145

--
CloudWatch Metrics: npm-download-digest namespace
Stored in DynamoDB for 4-week trend analysis
Sent by npm-download-digest Lambda | AWS Free Tier
```

---

## 📸 Screenshots for Your Article

After `bash deploy-v2.sh` completes, take these 5 screenshots:

### 1. SNS Email (in your inbox)
```
AWS Console > SNS > Topics > npm-digest-topic > Subscriptions
(Or just screenshot the actual email you receive)
```

### 2. Lambda Function
```
AWS Console > Lambda > Functions > npm-download-digest
(Show the function code and environment variables)
```

### 3. DynamoDB Table
```
AWS Console > DynamoDB > Tables > npm-download-history
(Show the Items tab with stored snapshots)
```

### 4. CloudWatch Dashboard
```
AWS Console > CloudWatch > Dashboards > npm-download-digest
(Show the metrics visualization)
```

### 5. EventBridge Rule
```
AWS Console > EventBridge > Rules > npm-digest-weekly
(Show the cron schedule: cron(30 3 ? * MON *))
```

---

## 📝 Article Steps

### 1. Download article template
Use `article-v2.md` from this repo (750+ words, all sections included)

### 2. Personalize (30 mins)
Replace these sections with your own words:
- **"How You Built It"** — briefly explain your approach, choices, challenges
- **"What You Learned"** — genuine reflection on new skills, services, insights

Keep paragraphs short (2-3 sentences each). The template is already long enough.

### 3. Add screenshots
Insert the 5 screenshots you took above into the architecture section.

### 4. Update GitHub link
Replace `https://github.com/YOUR-USERNAME/npm-download-digest` with your actual repo.

### 5. Publish on Builder Center

**CRITICAL — These must be exact:**

| Field | Value |
|-------|-------|
| **Title** | `Weekend Challenge: Turn One Annoying Task Into an App: npm Download Digest` |
| **Tag** | `apps` |
| **Body** | article-v2.md (with your edits + screenshots) |
| **Link** | Your public GitHub repo URL |

Go to https://builder.aws.com → **Create Article** → paste markdown → Publish

---

## ✅ Validation Checklist

Before publishing:

- [ ] Article is 500+ words (template is 750+)
- [ ] Title starts with "Weekend Challenge: Turn One Annoying Task Into an App:"
- [ ] Tag is `apps`
- [ ] All five sections present: Vision, How You Built It, AWS Services, What You Learned, GitHub Link
- [ ] GitHub repo is public and accessible
- [ ] SNS email received (proves Lambda works)
- [ ] Screenshots show: email, Lambda, DynamoDB, CloudWatch, EventBridge

---

## 🔧 Architecture Details

### Data Flow
1. **npm API** (public, no auth) → provides download counts
2. **Lambda function** → queries API, processes data
3. **DynamoDB** → stores weekly snapshots (4-week rolling history)
4. **CloudWatch** → publishes metrics (WeeklyDownloads, WeekOverWeekChange)
5. **SNS** → sends email notification

### Cost Breakdown (Monthly)
- **Lambda:** 4 invocations × ~8 sec = 32 sec compute → Free (< 400k GB-seconds)
- **DynamoDB:** 4 writes + 4 reads = 8 ops → Free (25 WCUs included)
- **SNS:** 4 emails → Free (1,000/month included)
- **EventBridge:** 1 rule → Free (unlimited rules)
- **CloudWatch:** 2 custom metrics → Free (10 included)

**Total cost: $0.00**

---

## 🐛 Troubleshooting

### "SNS subscription not confirmed"
Check spam folder, look for email from `no-reply@sns.amazonaws.com`, click Confirm.

### "Lambda function timed out"
Increase `timeout` in `deploy-v2.sh` (currently 60 seconds).

### "DynamoDB table not found"
Wait 10 seconds after `deploy-v2.sh` runs — table creation is eventually consistent.

### "EventBridge rule not firing"
Check timezone. Rule is set to UTC (3:30 AM UTC = 9:00 AM IST). Verify in CloudWatch Logs.

### "Lambda not writing to DynamoDB"
Check IAM role has `AmazonDynamoDBFullAccess` policy attached (deploy script does this).

---

## 📅 Timeline

**Friday 6:00-6:10 AM** — Create AWS account (new) or verify existing account  
**Friday 6:10-6:15 AM** — Configure AWS CLI  
**Friday 6:15-6:25 AM** — Run `bash deploy-v2.sh`  
**Friday 6:25-6:35 AM** — Collect 5 screenshots  
**Friday 6:35-7:25 AM** — Personalize article (edit 2 sections, add screenshots)  
**Friday 7:25-7:35 AM** — Create GitHub repo, push files  
**Friday 7:35-7:40 AM** — Publish on Builder Center  

**Total: 90 minutes to submission**

---

## 🏆 Why This Wins

✅ **Meets all requirements:**
- Solves one annoying task (manual npm checking)
- Simple, one clear job
- Deployed on AWS (5 services)
- Article 750+ words
- GitHub repo public & accessible

✅ **Demonstrates real skills:**
- Serverless architecture (Lambda, DynamoDB, SNS, EventBridge)
- Metrics & monitoring (CloudWatch)
- Infrastructure as code (bash script, no manual clicking)
- Error handling & resilience
- Free tier optimization

✅ **Shipping fast matters:**
- First 73 submissions win
- Order received = tiebreaker
- Publish Friday morning = top 50 guaranteed

---

**Good luck bro. Ship it.** 🚀
