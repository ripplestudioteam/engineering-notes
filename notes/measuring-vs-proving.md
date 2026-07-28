# Measuring vs. proving: three systems, three different relationships with correctness

*This note covers three demonstration repositories built as a set: an
application, the infrastructure it runs on, and a system whose correctness
cannot be asserted, only measured. See
[`bookings-api`](https://github.com/ripplestudioteam/bookings-api),
[`gcp-infrastructure`](https://github.com/ripplestudioteam/gcp-infrastructure),
and [`rag-evaluation-pipeline`](https://github.com/ripplestudioteam/rag-evaluation-pipeline).
All three are demonstration builds on public or synthetic data, not client
work.*

## 1. Framing

I built three things meant to sit next to each other: a small booking API,
the Terraform that runs it, and a RAG evaluation pipeline that has nothing
to do with booking rooms. The first two are the usual portfolio pair, an
application and its infrastructure. The third breaks the pattern on
purpose. A booking API has a correctness condition you can write down: two
reservations either overlap or they don't, and every case is enumerable. A
RAG system has no such condition: nobody can write
`assert answer_is_good(response)`. What replaces that assertion, and how
honestly a system admits it's an approximation, is the most interesting
question across all three repos. This note follows it: a system where
correctness can be stated precisely, then one where it can't, then the
infrastructure decisions that are really the same idea from another angle:
limiting what a mistake costs, and being clear about what a machine should
decide versus what a person should.

## 2. Correctness you can state precisely

The core invariant in `bookings-api` is that two bookings for the same room
must not overlap. The predicate that decides this is one line, in
[`app/overlap.py`](https://github.com/ripplestudioteam/bookings-api/blob/main/app/overlap.py):

```python
def intervals_overlap(a_start, a_end, b_start, b_end) -> bool:
    return a_start < b_end and b_start < a_end
```

Bookings are half-open intervals, `[starts_at, ends_at)`. The start belongs
to the booking, the end doesn't, which is what makes the strict
inequalities correct: a booking ending at 10:00 and one starting at 10:00
share only the boundary instant, and `10:00 < 10:00` is false, so they
don't conflict. The tempting alternative, a `BETWEEN`-style check with
`<=` on both sides, is wrong in exactly three configurations: a booking
ending when the next one starts, one starting when the previous ends, and
any attempt to pack bookings back-to-back with no gap at all. A calendar
that rejects back-to-back meetings over an off-by-one in its interval logic
is a bug that looks like a feature request.

[`tests/test_overlap.py`](https://github.com/ripplestudioteam/bookings-api/blob/main/tests/test_overlap.py)
doesn't collapse this into one assertion. It's a table of eight cases
(partial-front, partial-back, contained, containing, identical, and the
three adjacency cases), each carrying a `reason` string that becomes the
test id:

```python
(_at(11), _at(12), False, "adjacent after: B begins at the instant A ends"),
```

A failing test reads as a sentence, not a line number.

The predicate is expressed once more, as a SQLAlchemy filter in the same
module, so the in-memory check and the database query can't drift apart.
That filter is what
[`create_booking`](https://github.com/ripplestudioteam/bookings-api/blob/main/app/routers/bookings.py)
runs before inserting: query for a conflict, and if none is found, insert.
That's also the honest limitation. Two concurrent requests for the same
room and time can both run the query, both see no conflict, and both
commit: a time-of-check-to-time-of-use race. SQLite's connection-level
write serialization hides this in the default setup; real Postgres
concurrency does not. The documented fix is an exclusion constraint:

```sql
ALTER TABLE bookings
  ADD CONSTRAINT no_overlapping_bookings
  EXCLUDE USING gist (
    room_id WITH =,
    tstzrange(starts_at, ends_at, '[)') WITH &&
  );
```

I left this out of the default build for a specific reason: the project
defaults to SQLite so it can run with zero external services, and
`tstzrange` exclusion constraints are Postgres-only. Shipping a migration
that only works on one of two supported backends breaks the "clone and run"
promise the rest of the repo makes. The application predicate is the
portable guard; the exclusion constraint is the upgrade a real Postgres
deployment under load would need, and I'd rather write that gap down than
paper over it.

## 3. Correctness you cannot state precisely

`rag-evaluation-pipeline` has no equivalent of `intervals_overlap`. No
function returns `True` or `False` for "correct" on a generated answer. At
every step (retrieval, fusion, optional reranking, generation), "better"
is a judgment call, not a proof.

What replaces the test suite is a stack of proxies, each weaker than the
last. At the bottom is a labelled set,
[`data/testset/qa.jsonl`](https://github.com/ripplestudioteam/rag-evaluation-pipeline/blob/main/data/testset/qa.jsonl),
48 question/answer pairs over 200 arXiv `cs.IR` abstracts, drafted from each
abstract by a language model and verified against the source text.
[`scripts/validate_testset.py`](https://github.com/ripplestudioteam/rag-evaluation-pipeline/blob/main/scripts/validate_testset.py)
checks that at least three distinctive words from the answer (long words,
or words containing digits) appear in the source; its own docstring admits
"it cannot judge nuance." I'll be more specific: this check isn't wired into
CI. It's a script you can run, not a gate anything runs automatically, and
that's a real gap in a project whose whole point is measurement discipline.

Above the labelled set sit retrieval metrics, exactly
[`recall_at_k` and `reciprocal_rank`](https://github.com/ripplestudioteam/rag-evaluation-pipeline/blob/main/src/rageval/eval/metrics.py),
no nDCG, no precision@k, no MAP. Narrower than the field's full vocabulary,
but I'd rather ship two correct metrics than five I hadn't validated.

Above retrieval sits the part with no ground truth at all: is the answer
good? The proxy is an LLM judge whose rubric is a plain string in
[`judge.py`](https://github.com/ripplestudioteam/rag-evaluation-pipeline/blob/main/src/rageval/eval/judge.py),
reproduced verbatim in the README so it's inspectable rather than a black
box, scoring faithfulness and relevance 1 to 5 with scale anchors written
out for each grade. The rubric has no version field anywhere. It's a bare
module-level string, so the interesting number in a results file could
quietly stop meaning what it meant last week if I ever edit the wording.
Parsing is tolerant by necessity: small models rarely emit clean JSON, so
`parse_verdict` falls back from strict JSON to a keyword search, and marks
the verdict unparsed rather than coercing garbage into a number when
neither works. The harness reports that parse rate instead of hiding it.

The judge's own docstring names the sharpest limitation directly: the
committed run uses the same model instance to generate and to judge, and a
model judging its own family's output is biased toward rating it
favorably. `compare.py` states this at the point the instance is
constructed; the README lists it as the second Limitations bullet, not the
last.

This is the contrast I most want to draw. Section 2 has a predicate whose
correctness I can enumerate exhaustively: the parametrized test file *is*
the proof. Section 3 has no predicate, only a labelled set built by a model
and spot-checked by a heuristic, two metrics chosen for being simple enough
to trust, and a judge that is admittedly a biased proxy for a human opinion
nobody collected. None of that is a failure; it's the correct response to a
problem with no closed form. The failure mode would be pretending
otherwise, publishing one "quality score" with no disclosure of what it
measures. The repo's own Limitations section says it plainly: "Treat
faithfulness and relevance as directional signals, not ground truth." That
sentence does more engineering work than most dashboards I've seen.

One number makes the stakes concrete. Adding a cross-encoder reranker
([`cross-encoder/ms-marco-MiniLM-L-6-v2`](https://github.com/ripplestudioteam/rag-evaluation-pipeline/blob/main/src/rageval/retrieval/rerank.py))
drives every retrieval metric to a perfect 1.000, and in
`results/eval_cs512_ov64_hybrid_rerank_k5.json` the rerank stage accounts
for 2521.6ms of a 2526.8ms retrieval p50, effectively all of it, while
judged faithfulness and relevance barely move. Dense retrieval alone
already finds the right document nearly all the time here, so the
reranker buys a rounding-error improvement at three orders of magnitude
more latency: a negative result, reported as one instead of quietly
picking the config that looked best on paper.

## 4. Boundaries and blast radius

A recurring shape across the infrastructure and the API: assume the
compromise happens, and ask what it reveals. In
[`modules/cloud_run/main.tf`](https://github.com/ripplestudioteam/gcp-infrastructure/blob/main/modules/cloud_run/main.tf),
each Cloud Run service gets its own service account, created inside the
module, with a `secretAccessor` grant per injected secret and
`cloudsql.client` only when a database is actually attached. A service with
no database gets zero database permissions. If that service is
compromised, the blast radius is exactly the secrets it was handed.

The database has no public IP.
`ipv4_enabled = false` in [`modules/database/main.tf`](https://github.com/ripplestudioteam/gcp-infrastructure/blob/main/modules/database/main.tf),
reachable only through Private Services Access peering, with Cloud Run
connecting over a mounted Unix socket rather than crossing the VPC at all.
No path exists from the public internet to Postgres, regardless of any
firewall rule.

The application makes the same move at the HTTP layer. Fetching someone
else's booking returns 404, not 403, in
[`_get_owned_or_404`](https://github.com/ripplestudioteam/bookings-api/blob/main/app/routers/bookings.py):
a 403 would confirm the row exists, itself a leak; to an unauthorized
caller the resource is simply absent. Login makes the same choice for a
different oracle: a wrong password and an unregistered email return the
identical 401 and message, and
[`routers/auth.py`](https://github.com/ripplestudioteam/bookings-api/blob/main/app/routers/auth.py)
pre-computes a dummy bcrypt hash and verifies against it when no user
matches, so an unregistered email costs the same wall-clock time as a wrong
password. Admin-only room writes correctly return 403, since `/rooms`
plainly exists and the refusal is about privilege, not existence. Both
rules boil down to one: reveal exactly as much as the caller is entitled
to, whether the bit in question is a database's existence on the network
or a booking's existence in a table.

## 5. What the machine owns versus what a person owns

Two secrets in `gcp-infrastructure` (the database password and the app
signing key) are generated by `random_password` resources and written
straight to Secret Manager; no operator ever sees the plaintext. That's a
stated tradeoff, not a hidden one: those values land in Terraform state
because Terraform generated them, which is why the state bucket has to be
private and versioned. The state file is itself a secret past that point.

The container image tag lives in `lifecycle.ignore_changes`:

```hcl
lifecycle {
  # CD updates the image on every deploy; if Terraform also managed it,
  # each apply would revert the service to whatever image was last applied.
  ignore_changes = [
    template[0].containers[0].image,
  ]
}
```

CI/CD deploys new images on every merge to main; Terraform manages
everything else. If both tried to own the image, each `apply` would
silently roll the service back to whatever was last in state. I picked a
side and named the cost: `terraform plan` no longer answers "what's
actually running" — you have to ask `gcloud run services describe`.

Migrations are verified reversible, not just applied, in CI — `alembic
upgrade head`, `downgrade base`, `upgrade head` in sequence. A migration
that can't be cleanly downgraded turns any rollback into a manual incident;
this forces that failure onto a pull request instead of an outage.

And prod applies stop for a person. `apply-dev` runs unattended on every
merge to main; `apply-prod` needs dev to succeed first, then pauses on the
`production` GitHub Environment, gated by a required reviewer. Dev is
continuous because dev breaking is cheap; prod is one click away, never
zero clicks, because it isn't. Automation should own what's cheap to get
wrong and easy to reverse; a person should own what's expensive to get
wrong and slow to reverse: the same principle, four different risks.

## 6. Costs accepted deliberately

Dev scales to zero (`min_instances = 0`) and Cloud Run throttles CPU
between requests via `cpu_idle = var.min_instances == 0`. That buys
near-zero idle cost, paid for in cold starts: the startup probe budgets up
to 300 seconds for a container to come up from nothing. Prod keeps one
warm instance to avoid that tax on live traffic.

Prod's database runs `REGIONAL` availability, a synchronous standby in a
second zone, where dev runs `ZONAL`. The README's cost table states the
consequence directly: regional HA roughly doubles the Cloud SQL bill, the
single largest lever in the table. It's on in prod for automatic failover
and off in dev because dev doesn't need to survive a zone outage, a
tradeoff stated as a number rather than a virtue.

The reranker in the RAG pipeline is the same shape of decision from a
different domain: hybrid retrieval alone gets recall to roughly 0.98 on this
corpus at low milliseconds of latency; the reranker pushes retrieval to a
perfect 1.000 at 200 to 600 times the latency. I chose hybrid without
reranking as the default because the sweep showed the reranker's cost
wasn't justified by its gain *on this corpus*: a weaker first-stage corpus
would change the arithmetic, which is why the decision came from running
the comparison, not from a rule of thumb.

## 7. What is missing and what would come next

`bookings-api` has no refresh tokens or session revocation; a compromised
access token is valid until it expires with no way to cut it off early.
There's no rate limiting on `/auth/login` or `/auth/register`, so
credential stuffing isn't blunted at the edge. And the concurrency race
from section 2 is real today, not hypothetical: the exclusion constraint
is written down but not migrated in.

`gcp-infrastructure` has no WAF or Cloud Armor in front of Cloud Run, no
budget alerts, and no security scanning in CI — no `tfsec`, no `checkov`,
nothing to catch a misconfigured IAM binding before a human reviews the
plan by eye. GitHub Actions are pinned to major tags, not commit SHAs, a
supply-chain gap in a pipeline that otherwise argues hard for least
privilege everywhere else.

`rag-evaluation-pipeline`'s biggest gap is the one its own README names
first: no bootstrap, no confidence interval, no significance test anywhere.
"Chunk size 256 beats chunk size 128" is a human reading a markdown table,
not a statistical claim, on a 48-item set where the difference between two
configs can easily be noise. There's also no cross-family judge run to
quantify the shared-family bias, and no correlation ever computed between
the LLM judge and a human rating.

The open question underneath all three gaps runs through this whole set of
decisions: at what point does a measured system earn the trust a proven one
gets by default? A parametrized test suite with named cases is proof in the
ordinary sense — every case enumerated and checked. An LLM judge scoring
faithfulness 1 to 5 against a rubric is not proof, no matter how carefully
the rubric is written or how honestly the limitations section describes it.
Somewhere between those two, teams shipping production RAG systems are
making ship/no-ship calls on numbers that look exactly as authoritative as
a passing test suite, and I don't think the industry has settled how much
confidence a bootstrapped interval on an LLM-judged metric deserves, or
what evidence would have to change for that confidence to be earned rather
than assumed.
