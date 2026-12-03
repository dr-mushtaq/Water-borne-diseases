# Patient-data exposure in a public repository — remediation note

**For:** the repository owner / project supervisor
**Repository:** `github.com/dr-mushtaq/Water-borne-diseases`
**Assessed:** 3 December 2026
**Status at assessment:** public, 9 forks, 141 commits on `main`

---

## 1. What was found

The repository contains two laboratory datasets that carry **direct patient identifiers**:

| File | Rows | Identifying columns present |
|---|---|---|
| `Datasets/Malyria_2-21-2021.csv` | 22,916 | `PATIENT_NAME`, `FATHER_NAME`, `HUSBAND_NAME`, `NIC_NEW`, `MRNO` |
| `Datasets/Typhoid_2-21-2021.csv` | 68,624 | same schema |

`NIC_NEW` is the 13-digit Computerised National Identity Card number — a nationwide unique
identifier. Combined with a name, a district, a test date and a disease result, this is
identifiable health data by any standard: HIPAA Safe Harbor, GDPR Article 4(1), or ordinary
research-ethics practice.

### Do not assume the CSVs are the whole problem

Three other categories need checking before you rewrite anything, because a rewrite that
removes only the CSVs will leave the same data in place elsewhere:

1. **Notebook outputs.** The five root-level `.ipynb` files are Colab exports. Jupyter stores
   cell *outputs* in the file. Every `df.head()` or `display(df)` executed against the raw
   data has written patient names and NIC numbers into the committed notebook JSON. Open each
   one and search it before deciding what to purge.
2. **`Datasets/approval Letter.jfif`.** An approval letter will normally carry named
   individuals, signatures, an institutional reference number and possibly a stamp. Review it.
3. **The documents in `Final Paper/` and `Student Proposal/`.** Screenshots or pasted tables of
   raw data are common in draft write-ups. Check the `.docx` and `.pdf` files.

Also worth a look, though lower risk: `Dashboard/*.pkl`. A fitted scikit-learn model does not
normally embed training rows, but a pickle can contain anything that was in scope when it was
saved. Load each one in a sandbox and inspect its attributes, or simply purge them too — they
do not run against the current repository anyway.

---

## 2. What you can and cannot achieve — read this before planning

Set expectations correctly, because the ceiling is lower than people expect and it determines
how much effort is worth spending where.

**You can:**
- Remove the data from your repository's current state and its history.
- Make the default-branch view clean immediately.
- Ask GitHub Support to assist with what remains.

**You cannot:**
- Remove the data from the 9 forks yourself. GitHub's documentation is explicit: *"If the
  commit that introduced the sensitive data exists in any forks, it will continue to be
  accessible there."* You must contact each fork owner, and *"GitHub cannot provide contact
  information for these owners."*
- Remove it from clones already on other people's machines. GitHub: *"You cannot remove
  sensitive data from other users' clones of your repository."*
- Guarantee that a rewritten-away commit is unreachable. GitHub: *"After you use
  git-filter-repo to remove the sensitive data and push your changes to GitHub, commits are
  still reachable to users who know the commit SHA."*

**Two things that do *not* work, and are commonly attempted:**

| Attempted fix | What actually happens |
|---|---|
| Delete the files in a new commit | The data stays in history and is reachable at any earlier commit. Useful only as immediate cosmetic harm reduction (see §3), never as the fix. |
| Make the repository private | GitHub: *"Current forks will remain public and will be detached from this repository."* The forks stay public, in a separate network, still carrying the data. |
| Delete the repository | GitHub: *"Deleting a public repository will not delete any forks of the repository."* An active public fork is promoted to become the new upstream for the network. You would lose your own repository and change nothing about the exposure. |

> **The practical conclusion:** treat the exposure as having occurred and as partly
> irreversible. The rewrite is still worth doing — it stops ongoing casual exposure and it is
> the precondition for GitHub Support helping — but plan the ethics disclosure (§7) on the
> assumption that the data has been publicly available since it was committed.

---

## 3. Immediate step (today, five minutes, zero risk)

Before any history work, remove the files from the tip of the default branch in an ordinary
commit. This takes them out of the repository's browsable file listing and out of the next
clone's working tree straight away, while you plan the rest.

```bash
git rm "Datasets/Malyria_2-21-2021.csv" "Datasets/Typhoid_2-21-2021.csv"
git commit -m "Remove patient datasets pending de-identification"
git push
```

This is harm reduction, not remediation. The data remains in history until §5 is done.

**Do not change the repository's visibility yet.** Going private detaches the forks into a
separate public network — an irreversible reshaping of the fork graph that you may prefer not
to do before GitHub Support has looked at the case. Raise it in the Support ticket (§6) and
follow their advice.

---

## 4. Install `git-filter-repo`

GitHub recommends `git-filter-repo` for this specific task. **You need at least version 2.47**,
because that is the first release carrying the `--sensitive-data-removal` flag that signals the
intent to GitHub's backend.

Requirements: `git >= 2.36.0` and `python3 >= 3.6`.

The tool is a single Python file that you can place on your `PATH`. GitHub's documented example
installs it with a package manager:

```bash
brew install git-filter-repo
```

On Windows, obtain it from the project's `INSTALL.md` at
<https://github.com/newren/git-filter-repo> and follow the instructions there for your setup.
Whatever route you take, confirm the version before proceeding:

```bash
git filter-repo --version
```

---

## 5. Rewrite the history

Work on a **fresh mirror clone**, not your working checkout. `git-filter-repo` deliberately
refuses to run outside a fresh clone unless you pass `--force`, and that guard exists to stop
you destroying uncommitted or unpushed work. Do not reach for `--force` to get past it — make
the fresh clone instead.

```bash
git clone --mirror https://github.com/dr-mushtaq/Water-borne-diseases.git
cd Water-borne-diseases.git
```

Take a backup of that directory before you touch it. The rewrite is not reversible.

Then purge every path you identified in §1. Add or remove `--path` arguments to match what your
review actually found — quote any path containing a space:

```bash
git filter-repo --sensitive-data-removal --invert-paths \
  --path "Datasets/Malyria_2-21-2021.csv" \
  --path "Datasets/Typhoid_2-21-2021.csv" \
  --path "Datasets/approval Letter.jfif"
```

If the notebooks turn out to contain patient rows in their stored outputs, the cleanest
decision is usually to purge the notebook files as well and re-commit cleaned copies
afterwards, with outputs stripped. Partial redaction inside a notebook's JSON across 141
commits is far more error-prone than removal and replacement.

Then force-push every ref:

```bash
git push --force --mirror origin
```

**Expect one error, and do not be alarmed by it.** GitHub's documentation states: *"This
command will fail to push any refs starting with `refs/pull/`, since GitHub marks those as
read-only."* Pull-request refs are part of what Support handles in §6. The rest of the push
should succeed.

---

## 6. Verify the rewrite

Do not take the rewrite on trust. From the rewritten mirror, search the whole object store for
the identifier patterns — not just for the filenames.

```bash
# Any surviving blob containing a 13-digit CNIC-shaped number
git rev-list --objects --all \
  | git cat-file --batch-check='%(objecttype) %(objectname) %(rest)' \
  | awk '$1=="blob" {print $2, $3}' \
  | while read sha path; do
      if git cat-file blob "$sha" 2>/dev/null | grep -qE '[0-9]{13}'; then
        echo "HIT: $path ($sha)"
      fi
    done
```

Repeat with a grep for `PATIENT_NAME`, for `NIC_NEW`, and for two or three actual surnames you
know are in the data. A clean run on all of these — plus a confirmation that the files no
longer appear in `git log --all --name-only` — is your evidence that the rewrite worked.
Keep that output; it belongs in the record described in §7.

---

## 7. Forks, other copies, and GitHub Support

### The forks

Nine forks exist. Each is a separate repository owned by someone else, and each still contains
the original commits. GitHub's guidance is that *"you will need to coordinate with the owners
of the forks, asking them to remove the sensitive data or delete the fork entirely."*

Go to the repository's **Insights → Forks** page to list them. Contact each owner — most will
be students, and most will simply delete the fork when asked. Ask plainly for deletion rather
than for a rewrite: a fork owner attempting their own history rewrite is more likely to go
wrong than right.

Record who you contacted, when, and what they did. That record is what you will show the ethics
committee.

One caveat that makes deletion less decisive than it sounds: GitHub states that *"Git data from
any repository in a network may be accessed from any repository in the same network, including
the upstream repository, even after a fork is deleted."* This is another reason the Support
ticket matters.

### The Support ticket

Open one through the GitHub Support portal. This case is squarely within what GitHub will
consider: their stated limit is that they *"will only assist in the removal of sensitive data
in cases where we determine that the risk can't be mitigated by rotating affected
credentials."* A patient's name and national ID cannot be rotated — unlike a leaked API key,
there is no equivalent of issuing a new one. Say so explicitly in the ticket.

GitHub asks for:

- the `owner/repo` name;
- the number of affected pull requests;
- the first changed commit(s);
- the type of data involved.

**Do not paste any actual data values or commit contents into the ticket.** GitHub's
documentation asks you not to, and doing so would simply create another copy of the exposure in
another system. Describe the data by category: "laboratory records containing patient names and
national identity numbers".

Support will then advise on the remaining steps.

### Other copies

Assume that anyone who cloned the repository while it was public retains a complete copy, and
that automated mirrors and dataset-scraping services may have taken one. There is no action
available to you here. It is a fact to record in the disclosure, not a problem to solve.

---

## 8. Disclosure and record-keeping

This is the part that is easy to skip and expensive to skip.

1. **Tell the ethics committee and the hospital's institutional review board, in writing,
   before they find out another way.** A committee that learns of an exposure from your own
   disclosure treats it as a managed incident. One that discovers it independently — during a
   later application, or from a third party — treats it as a credibility problem affecting
   everything else you submit.

2. **Tell the data custodian** who supplied the laboratory extract. Your data-sharing
   agreement, if one exists, will very likely have a breach-notification clause with a
   deadline. If no agreement exists, that absence is itself something to put right now.

3. **Check your local notification obligations.** In Pakistan there is no general
   personal-data-protection statute in force to trigger a statutory notification duty — a bill
   has been in draft for several years, and you should verify its current status rather than
   relying on this note. In the absence of a statute, your binding obligations come from
   institutional policy, the ethics approval under which the data was obtained, and the data
   sharing agreement.

4. **Write an incident record** and keep it with the project file. It should state: what was
   exposed and which fields; the dates between which it was public, as precisely as the commit
   history allows; the number of forks; what remediation was performed and when; the
   verification output from §6; which fork owners were contacted and what they did; and what
   residual risk remains and why it cannot be eliminated.

Write this record even if — especially if — the remediation goes smoothly. It is the document
that demonstrates the exposure was handled competently.

---

## 9. What goes back into the repository

Nothing from the raw extract. The repository should carry only data that would be safe to
publish if it were scraped tomorrow, because it will be.

Two safe categories:

**A de-identified extract**, produced by applying the rules in §7.4 of the architecture
document: names and national ID removed; medical record number replaced with an
`HMAC-SHA256` pseudonym under a salt that is never committed; age banded; geography truncated
to tehsil; free text dropped entirely; published cells of fewer than five cases suppressed.
Generate it with a script that lives in the repository, so the transformation is reviewable,
and keep the salt and the raw input outside version control.

**Synthetic data**, produced by the generator specified in §7.7 of the architecture document.
This is the better default for anything public-facing — demonstrations, screenshots, conference
posters, the README's example outputs — because it carries no disclosure risk at all, and
because it comes with the labelled outbreaks the real data lacks.

Then prevent recurrence:

- Add `data/raw/` and `*.csv` to `.gitignore`, and track real data with DVC rather than Git.
- Add a pre-commit hook that rejects any staged file matching a name or 13-digit-ID pattern.
- Enable GitHub's secret scanning and push protection on the repository.
- Add a line to `CONTRIBUTING.md` stating that no patient-level data may be committed, so that
  students contributing their own work know the rule before they break it.
- Strip notebook outputs on commit (`nbstripout`, or a hook of your own). Notebook outputs are
  how this class of leak most often recurs after everyone has learned to be careful with CSVs.

---

## 10. Checklist

| # | Action | Owner | Done |
|---|---|---|---|
| 1 | Review notebooks, approval letter, `Final Paper/`, `Student Proposal/` and `.pkl` files for further patient data | Supervisor | ☐ |
| 2 | Remove the datasets at the branch tip in an ordinary commit (harm reduction) | Supervisor | ☐ |
| 3 | Open a GitHub Support ticket — no data values in the ticket | Supervisor | ☐ |
| 4 | Install `git-filter-repo` ≥ 2.47 and confirm the version | Supervisor | ☐ |
| 5 | Take a fresh `--mirror` clone and back it up | Supervisor | ☐ |
| 6 | Run the `--sensitive-data-removal --invert-paths` rewrite | Supervisor | ☐ |
| 7 | Force-push all refs; expect the `refs/pull/` failure | Supervisor | ☐ |
| 8 | Verify: grep the whole object store for identifier patterns; keep the output | Supervisor | ☐ |
| 9 | Contact all 9 fork owners; record responses | Supervisor | ☐ |
| 10 | Disclose to the ethics committee / IRB and to the data custodian | Supervisor | ☐ |
| 11 | Write the incident record and file it with the project | Supervisor | ☐ |
| 12 | Decide on repository visibility, on Support's advice | Supervisor | ☐ |
| 13 | Commit the de-identification script; publish only de-identified or synthetic data | Student + supervisor | ☐ |
| 14 | Add `.gitignore` rules, pre-commit hook, secret scanning, `nbstripout`, `CONTRIBUTING.md` rule | Student | ☐ |

---

## Sources

All quoted wording is taken verbatim from GitHub's own documentation, read on 3 December 2026:

- [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
  — the recommended tool, the `--sensitive-data-removal` flag and minimum version, the
  `refs/pull/` push failure, the limits on what removal achieves, and what Support requires.
- [Setting repository visibility](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility)
  — *"Current forks will remain public and will be detached from this repository."*
- [Deleting a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/deleting-a-repository)
  — *"Deleting a public repository will not delete any forks of the repository."*
- [About forks](https://docs.github.com/en/pull-requests/reference/forks)
  — fork promotion when a public repository is deleted, and cross-network data access after a
  fork is deleted.
- [`newren/git-filter-repo`](https://github.com/newren/git-filter-repo) — prerequisites, the
  fresh-clone guard, and installation.

> This note summarises publicly documented GitHub behaviour and general research-ethics
> practice. It is not legal advice. Your institution's data-protection officer and ethics
> committee are the authorities on your notification obligations.
