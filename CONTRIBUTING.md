# Contributing to Awesome PFN

Help a reader decide which paper to read, which assumption to check or which implementation to use. [Suggest a resource or report a correction](https://github.com/Erkennenden/awesome-pfn/issues/new/choose) or open a focused pull request.

## Ways to help

- **Suggest a paper.** Use the [resource form](https://github.com/Erkennenden/awesome-pfn/issues/new?template=suggest.yml). Identify the closest entry and explain what a reader would learn by reading both.
- **Check a claim.** Use the [correction form](https://github.com/Erkennenden/awesome-pfn/issues/new?template=correction.yml). Include a source location and the wording you would change.
- **Review a reading path.** Pick one [research question](docs/reading.md) and try the suggested comparison. If two methods need different inputs or estimate different quantities, show where the comparison breaks down.

For example, the [spillover comparison](docs/priors.md#causal-effects) separates the focal unit’s treatment from the neighbors’ assignment policy. A reviewer can check both columns directly against the definitions in each paper.

## What belongs here

A resource should pass all three checks.

| Check | Include when | Leave out when |
| --- | --- | --- |
| Relevance | It develops PFN theory, priors, models or inference, studies a meaningful limitation, or provides a reusable evaluation or implementation. | PFN is an unrelated acronym or TabPFN appears only as a routine baseline. |
| Evidence | A public paper, official release or documented repository supports the description. | The claim relies on a repost, an unverifiable result or a placeholder repository. |
| Added value | It changes what readers can learn, compare or reproduce. | It duplicates an existing entry, advertises a product or repeats a result without a new contribution. |

A preprint can qualify. Code availability is valuable but optional for papers. We welcome negative results and careful replications. Venue prestige, citation counts and GitHub stars do not determine inclusion.

**Start here** is a short reading sequence. A candidate should teach a distinct step in understanding or implementing a PFN. Explain which step it adds and whether another entry could move to a topical section.

**The [prior guide](docs/priors.md)** is for comparisons that depend on assumptions. Cite the paper for the generator and architecture. Phrase a proposed stress test as a question and distinguish it from a reported result.

## How to add an entry

1. Search the index for the title, authors, project name, arXiv identifier and DOI. Update an existing entry when the same work is revised, renamed or published.
2. Choose one primary section. Place related approaches together so that readers can compare them. Use the paper title or an unambiguous model name.
3. Link to the proceedings, publisher or stable abstract page. Use a venue and year only when a public venue record or decision confirms them. A submission is not an acceptance. For arXiv, use the first posting year and the versionless URL.
4. Explain the specific contribution in one original English sentence. Name what the method changes or what the evaluation tests. Avoid rankings without a stated dataset, metric and budget.
5. Add direct links to documented author code and weights when available. Check for migrations, access conditions and archive notices. Label independent implementations. Omit placeholder links.
6. In the issue or pull request, include the source section supporting the description. Disclose if you authored or maintain the resource. The same criteria apply to self-submissions.

### Entry format

```markdown
- [Paper title or model](paper-url) (Venue YYYY) - One sentence describing the contribution. [Code](repository-url) · [Weights](model-url)
```

Omit unavailable links and separators. For a preprint use `(arXiv YYYY)`. For a report use `(technical report, YYYY)`.

## Corrections and maintenance

- Give the affected entry, the proposed correction and a primary source. Retractions or disputed claims warrant a review of the description and its inclusion.
- Keep a paper when its code moves. Prefer the new canonical location. If the original implementation is useful only for reproduction, document its status under [original research code](docs/priors.md#original-research-code).
- Check relative links, section anchors, duplicate entries and the rendered diff. Keep unrelated formatting changes out of a submission.
- From a Git checkout, run `npx --yes --ignore-scripts awesome-lint@2.3.0 README.md` to check the index. Maintainers handle repository settings such as topics.
- If a site times out, blocks automated requests or requires sign-in, verify the destination before removing a link. Prefer a stable paper page over a temporary download URL.
- An AI-assisted daily search checks for new work and revisions. Only substantive updates warrant a commit. The public source takes precedence over an automatically drafted summary. A listed implementation has not necessarily been run or independently reproduced.

Contribute original descriptions and links. The list uses [CC0](LICENSE). Linked papers, code and model weights retain their own terms.
