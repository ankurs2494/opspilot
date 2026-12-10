# Project 1: Runbook Q&A on your laptop

- **Build:** a Python CLI that answers questions from Kubernetes docs and cites its sources.
- **Learn:** embeddings, chunking strategies, LanceDB (local files), calling Bedrock for embeddings and the LLM, and writing a prompt that cites sources.
- **Done when:** opspilot ask "why is my pod in CrashLoopBackOff?" gives an answer with links to the doc sections it used.

 Each step has a checkpoint to pass before you move on.

## Step 0: Setup
- personal AWS account
  - Create an IAM user or SSO profile that can use only bedrock:InvokeModel and bedrock:Converse
  - Budget alarm so that you don't spend unnecessary (eg: $10)
- Bedrock console - embedding model (Amazon Titan Text Embeddings V2) and a Claude model
- Python 3.12 (virtual environment)
  - Libraries: boto3, lancedb, pyyaml, and typer or argparse for the CLI.

#### Project layout:
projects/01-runbook-qa-cli/
├── README.md
├── pyproject.toml (or requirements.txt)
├── opspilot/        ← your package
├── scripts/         ← data download script
└── tests/

**Add to .gitignore:** .venv/, data/, *.lance/, .env

**Checkpoint:** a 5-line script that calls Bedrock and prints a reply works.

## Step 1: Get the data

- The Kubernetes docs are Markdown files in the kubernetes/website GitHub repo, under https://github.com/kubernetes/website/tree/main/content/en/docs
- Read about git sparse-checkout (https://git-scm.com/docs/git-sparse-checkout) and write a script that downloads only above kubernetes folder.
- Start small: use about 50 pages, such as concepts/workloads/pods/ and tasks/debug/.

**Checkpoint:** scripts/fetch_docs.sh downloads the docs into data/ and you can list the files.

## Step 2: Load and clean
Open a few files and look at them. You'll see YAML front matter (title and so on) and Hugo template tags like {{< note >}}. Your loader should:

read the title from the front matter
strip or simplify the template tags
build the public URL from the file path, e.g. content/en/docs/concepts/workloads/pods/_index.md → https://kubernetes.io/docs/concepts/workloads/pods/. Your citations depend on this.

**Checkpoint:** print 3 cleaned documents and read them yourself. Would you want an LLM reading this text?

## Step 3: Chunk

This is the first real design decision. Try two strategies and compare them:

- Fixed size: split every N characters, with some overlap.
- By heading: split on ## / ### sections, and only split further if a section is too long.

Give each chunk its metadata: document title, section heading, the URL with the section anchor (…/pods/#pod-lifecycle), and the text.

**Checkpoint:** print the chunk count and the smallest, largest and average chunk sizes. Read 5 random chunks. Does each one make sense on its own?

📝 Write your first decision record here: "Chunking by heading vs fixed size."

## Step 4: Embeddings

Read the Bedrock docs on Titan Text Embeddings V2: input limits, output dimensions, and the normalize option.

Build intuition first, before writing the pipeline. Embed three sentences: "pod keeps restarting," "container crash loop," and "how to bake bread." Compute cosine similarity between each pair by hand with plain Python math. The first two should score much higher. Once you've seen that, embeddings stop being magic.

Then embed all your chunks. Two things will come up:
- Throttling. Add retries with backoff.
- Cost and time. Cache the embeddings so re-running doesn't pay again.

 📝 Concept note: "What an embedding is, and why cosine similarity works."

## Step 5: Store and search with LanceDB

Read the LanceDB Python quickstart. Create a table with your chunk fields plus the vector, then write an ingest command that is idempotent: running it twice must not create duplicates.

Then build opspilot search "<query>", which prints the top 5 chunks with their score and URL. Don't touch the LLM yet.

**Checkpoint:** write 10 real questions you've faced at work (CrashLoopBackOff, ImagePullBackOff, a pod stuck Pending, OOMKilled…). For each, check whether the right section appears in the top 5. Write the hit rate down. That number is your first evaluation, and you'll improve on it in Project 5.

## Step 6: Generate the answer with citations

Use the Bedrock Converse API to send the question plus the top chunks, numbered [1]…[5]. In your prompt, tell the model:

answer only from the provided context
cite sources inline as [n]
say "I don't know based on the docs" if the context doesn't cover it

After the answer, print a "Sources" list that maps [n] to URLs.

**Checkpoint:** ask something the docs don't cover, e.g. "How do I configure an Azure VNet?" It should refuse instead of inventing an answer. If it makes something up, rework the prompt.

 📝 Debug story candidate: the first time it cites the wrong source or makes something up.

## Step 7: The CLI and finishing up
Commands: opspilot ingest, opspilot search, opspilot ask
Settings (region, model IDs, top-k) come from environment variables or a .env file, never hard-coded
README: what it does, how to run it, your 10-question results, and known limitations
Tag v0.1 and write docs/tutorials/01-runbook-qa-cli.md