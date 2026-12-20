<a href="#"><img src="https://github.com/hrshjngra/repo2hire/blob/main/assets/banner%20(1).svg" alt="repo2hire" width="100%"></a> 
<br>

![status](https://img.shields.io/badge/status-cooking_🍳-6d5dfc?style=flat-square)
![vibes](https://img.shields.io/badge/vibes-immaculate_✨-ec4899?style=flat-square)
![ATS](https://img.shields.io/badge/ATS-approved_🤖-16a34a?style=flat-square)
![PRs](https://img.shields.io/badge/PRs-welcome_💌-f59e0b?style=flat-square)

[🌐 Live demo?](https://github.com/your-username/repo2hire/issues/new?labels=enhancement&title=%5BIdea%5D+&body=What+would+you+like+to+see%3F%0A%0AWhy+would+it+help%3F) · [🐛 Found a bug?](https://github.com/your-username/repo2hire/issues/new?labels=bug&title=%5BBug%5D+&body=What+happened%3F%0A%0ASteps+to+reproduce%3A%0A1.+) · [💡 Got an idea?](https://github.com/your-username/repo2hire/issues/new?labels=enhancement&title=%5BIdea%5D+&body=What+would+you+like+to+see%3F%0A%0AWhy+would+it+help%3F)

</div>

---

## 👀 tl;dr

your resume: a blank Word doc at 2am. 😶‍🌫️
your GitHub: 47 repos, 41 of them named `test2_final_FINAL`. 💀
your LeetCode: a 200 day streak nobody knows about. 🔥

**repo2hire** takes your GitHub + LeetCode usernames, pulls your public data, drafts the resume bullets, and hands you a clean PDF. you edit, you download, you apply. that's the whole plot. 🎬

<div align="center">
<img src="assets/preview.svg" alt="repo2hire app preview" width="90%">
</div>

---

## 😭 the problem

- "what do i even write under my projects" 🫠
- a template that looked so cute in Canva and then the ATS read it like alphabet soup 🍜
- "responsible for developing" x 6 because every bullet sounds the same 🥴
- finding out the deadline is tonight 🚨

we've all been there. that's why this exists. 🫶

---

## 💅 what it does

| | feature | vibe |
|---|---|---|
| ⚡ | **one-click import** | enter your GitHub + LeetCode username, get a draft instantly |
| ✍️ | **AI bullet writer** | turns "made a todo app" into impact-style bullets with your stack |
| 📄 | **ATS-safe templates** | single column, clean fonts, no tables or icons that break parsers |
| 🎨 | **multiple templates** | minimal, classic, modern, you pick the aesthetic |
| 🎯 | **JD matcher** *(premium)* | paste a job description, see missing keywords + match score |
| 🗂️ | **multiple versions** *(premium)* | one resume per company, no more chaos |
| 📊 | **coding stats section** | problems solved, contest rating, top languages, auto-picked |
| ⬇️ | **instant PDF export** | clean, text-selectable PDF |

---

## 🔄 how it works

<div align="center">
<img src="assets/flow.svg" alt="How repo2hire works" width="100%">
</div>

four steps. no signup maze. no "please upgrade to see your own resume" energy. 🙅

---

## 🤖 ATS vibe check

what the resume robots like, in plain words:

- ✅ one column. the robot reads left to right, top to bottom, like a normal person
- ✅ normal fonts. it's a resume, not a ransom note 💌
- ✅ clear section names: "Projects", "Skills", "Education"
- ❌ tables, text boxes and skill bars (the robot cannot read a progress bar 😔)
- ❌ icons instead of words
- ❌ your whole resume as one image

and the honest part: nothing can *guarantee* you get selected. good projects, practice and a referral still do the heavy lifting. we just make sure your resume doesn't get lost on the way in. 🫡

---

## 🛠️ tech stack

**🎨 frontend:** Next.js · React · TypeScript · Tailwind CSS
**⚙️ backend:** Node.js · Supabase (Postgres)
**🔌 data:** GitHub REST API · LeetCode GraphQL (unofficial 👀) · an LLM API for drafting
**📄 PDF + 💸 payments:** react-pdf · Razorpay
**☁️ hosting:** Vercel

![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-0ea5e9?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ecf8e?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub_API-181717?style=flat-square&logo=github&logoColor=white)
![LeetCode](https://img.shields.io/badge/LeetCode-ffa116?style=flat-square&logo=leetcode&logoColor=black)
![GraphQL](https://img.shields.io/badge/GraphQL-e10098?style=flat-square&logo=graphql&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0c2451?style=flat-square&logo=razorpay&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

delete whatever you don't end up using. we won't tell. 🤫

---

## 🤓 for nerds

okay, you scrolled this far. here's what's actually going on under the hood.

<details>
<summary><b>🏗️ architecture</b></summary>

<br>

```mermaid
flowchart LR
  A[User enters usernames] --> B[Next.js API route]
  B --> C[GitHub REST API]
  B --> D[LeetCode GraphQL]
  C --> E[Normalizer]
  D --> E
  E --> F[(Supabase cache)]
  E --> G[LLM bullet drafter]
  G --> H[Validator]
  H --> I[Template renderer]
  I --> J[PDF export]
```

Everything is normalized into one internal `Profile` object, so the templates never care where the data came from. Add a new source later (Codeforces, CodeChef) by writing one more fetcher that returns the same shape.

</details>

<details>
<summary><b>🐙 GitHub data</b></summary>

<br>

Endpoints used, all from the public REST API:

```
GET /users/{username}
GET /users/{username}/repos?per_page=100&sort=pushed
GET /repos/{owner}/{repo}/languages
GET /repos/{owner}/{repo}/readme
```

Repo ranking for the resume is a simple weighted score, not magic: recent activity, stars, having a README, and a description. Forks are skipped by default. The top 3 to 5 repos make it onto the page. An unauthenticated request is rate limited hard, so every call uses a token and results are cached.

</details>

<details>
<summary><b>🧩 LeetCode data</b></summary>

<br>

LeetCode has **no official public API**. This uses the same GraphQL endpoint their site calls, which means it can change or break without warning. Treat it as best effort.

```graphql
query userStats($username: String!) {
  matchedUser(username: $username) {
    username
    submitStats: submitStatsGlobal {
      acSubmissionNum { difficulty count }
    }
  }
  userContestRanking(username: $username) {
    rating
    attendedContestsCount
    topPercentage
  }
}
```

If the call fails, the UI falls back to manual entry, so one upstream change never blocks a user from finishing a resume.

</details>

<details>
<summary><b>✍️ how bullets are generated (and kept honest)</b></summary>

<br>

1. Input to the model: repo name, description, languages, README excerpt, and structured stats. Nothing else.
2. The prompt asks for 2 to 3 bullets, action verb first, stack mentioned, no invented numbers.
3. **Validator step:** any number in a generated bullet (users, % improvement, requests per second) must appear in the source data. If it doesn't, the bullet is rejected and regenerated, or the number is stripped.
4. The user always sees an editable draft. Nothing is exported without a review step.

The goal is bullets you can defend in an interview. Invented metrics are the fastest way to get exposed there.

</details>

<details>
<summary><b>🎯 JD matcher (premium)</b></summary>

<br>

Deliberately simple and explainable, not a black box:

1. Extract skill and tool keywords from the job description using a maintained skills dictionary plus basic normalization (`node` = `node.js`, `k8s` = `kubernetes`).
2. Compare against the keywords already on the resume.
3. Show matched, missing and nice-to-have terms, plus a rough match percentage.

It tells you what to consider adding, but only add things you've actually done. The score is a guide, not a grade, and it doesn't reflect any specific company's real ATS.

</details>

<details>
<summary><b>📄 PDF + ATS rules</b></summary>

<br>

- Rendered with `react-pdf`, so the output keeps a real text layer (selectable, searchable, parseable).
- Single column, standard fonts (embedded), no tables for layout, no text inside images.
- Standard section headings so parsers can map them.
- Links are plain visible text, not just icons.

A good test: export a PDF, open it, press Ctrl+A and copy into a text editor. If the order and content look right, parsers will likely read it well too.

</details>

<details>
<summary><b>🗄️ data model</b></summary>

<br>

```sql
create table resumes (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users not null,
  title text not null,
  template text not null default 'classic',
  profile jsonb not null,        -- normalized Profile object
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table fetch_cache (
  source text not null,          -- 'github' | 'leetcode'
  username text not null,
  payload jsonb not null,
  fetched_at timestamptz default now(),
  primary key (source, username)
);

alter table resumes enable row level security;
create policy "own rows only" on resumes
  for all using (auth.uid() = user_id);
```

Row level security keeps each user's resumes private. The cache has a short TTL (an hour or so) to stay under rate limits and keep things fast.

</details>

<details>
<summary><b>🔐 security + privacy notes</b></summary>

<br>

- Only public profile data is fetched. No passwords, no private repos.
- API keys live in server-side env vars, never shipped to the browser.
- Rate limit the generate endpoint per user and per IP so nobody burns your LLM credits.
- Add a privacy policy and a delete-my-data button before public launch.

</details>

---

## 🚀 getting started

**you'll need:** Node.js 18+, a Supabase project (free tier is fine), a GitHub personal access token, and an LLM API key.

```bash
git clone https://github.com/your-username/repo2hire.git
cd repo2hire
npm install
cp .env.example .env.local
npm run dev
```

open http://localhost:3000 and you're in. 🎉

### 🔑 environment variables

```env
GITHUB_TOKEN=your_github_token
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
LLM_API_KEY=your_llm_api_key

# only for premium payments
RAZORPAY_KEY_ID=your_key_id
RAZORPAY_KEY_SECRET=your_key_secret
```

> ⚠️ never commit `.env.local`. put it in `.gitignore`. your future self says thanks. 🙏

---

## 📁 project structure

```
repo2hire/
├── 📂 app/          pages and routes
├── 📂 assets/       images for this README
├── 📂 components/   reusable UI
├── 📂 lib/          github + leetcode fetchers, helpers
├── 📂 templates/    resume templates
└── 📂 public/       static files
```

---

## 🗺️ roadmap

- [ ] 🐙 GitHub import
- [ ] 🧩 LeetCode import + manual fallback
- [ ] 🎨 3 ATS-friendly templates
- [ ] ⬇️ PDF export
- [ ] ✍️ bullet drafting from repo data
- [ ] 🎯 job description keyword matcher
- [ ] 🗂️ multiple resume versions
- [ ] 💌 cover letter drafts
- [ ] 🏁 Codeforces + CodeChef support

---

## 💬 faq

**will this get me a job?** 🥺
we wish. it gets your resume looking clean and readable. the rest is projects, practice, and a bit of luck. 🍀

**what if the LeetCode import breaks?** 🫠
it might, because there's no official API. that's why manual entry exists. we planned for the drama.

**will the AI lie about my projects?** 🤥
it's not supposed to. generated bullets can only use facts from your repos and stats, there's a validator for invented numbers, and you review everything before download.

**what data do you store?** 🔒
only the public profile data needed to build your resume. if you self-host, add your own privacy policy before going live.

**is it free?** 💸
the core is meant to stay useful for free. the premium extras (JD matcher, multiple versions, more templates) are for people who want them.

---

## 🤝 contributing

PRs are welcome and appreciated. 💖

1. fork it 🍴
2. branch: `git checkout -b feature/your-idea`
3. commit: `git commit -m "add your idea"`
4. push: `git push origin feature/your-idea`
5. open a PR 🎉

small fixes, typo patches and new templates are all good first contributions.

---

## 📜 license

MIT. do cool things. see `LICENSE`.

---

<div align="center">

### built by a student, for students 🎓
**if this saved you from a 2am resume panic, drop a ⭐**

made with ☕, curiosity, and way too many browser tabs

</div>
