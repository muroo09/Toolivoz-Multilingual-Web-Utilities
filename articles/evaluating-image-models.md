# Evaluating image generation models beyond attractive samples

**Murat Sönmez · Software engineering and AI image technologies · 29 December 2026**

A few impressive images are not enough to choose a generative model for a real software product. A developer may need consistent compositions, correct text, controlled dimensions or dependable reproduction of a requested visual constraint. The right evaluation is tied to a use case, not to a collection of cherry-picked results.

*Türkçe özet:* Görüntü modelleri yalnızca estetik örneklerle değerlendirilmemelidir. Aynı test senaryoları, açık değerlendirme ölçütleri, insan incelemesi ve başarısızlık kayıtlarıyla karşılaştırılmalıdır.

## 1. Build a test set around actual user requests

Start by writing down what users will ask the model to do. A product illustration model has different success criteria from a document-layout or interface-asset generator.

| Evaluation slice | Example instruction | Evidence to collect |
| --- | --- | --- |
| Object count | Three blue cups next to one yellow bowl | Correct count and colors |
| Spatial relationship | A notebook below a pen | Correct relative placement |
| Text rendering | A sign with a specified short word | Transcription and readability |
| Composition | Empty space on the left for text | Layout fits the intended use |
| Technical output | Square image at a specified supported size | Decodable image and correct dimensions |
| Iteration | Change only the background color | Required element preservation |

Include easy and hard examples, varied languages and realistic ambiguity. Use a versioned set of prompts and decide which cases are held out until final evaluation. A test suite used repeatedly for tuning can become an unofficial training target.

If prompts involve identifiable people, protected materials or sensitive data, check whether evaluation is authorized. Prefer synthetic or licensed materials for repeatable engineering tests.

## 2. Preserve every result, including failures

Save one record per intended generation, including the prompt identifier, model/checkpoint version, generation parameters, requested dimensions, timestamps, status and any failure reason. Where supported, record the seed; it is helpful for traceability but not a promise of identical results across devices or different model/runtime versions.

A failed execution should remain in the denominator. Otherwise a model that succeeds only on easy cases can appear to outperform a model that handles a much broader workload. Report latency over successful jobs alongside timeout/error rate; the fastest successful result cannot describe the reliability of the whole service.

For evaluation assets, separate the raw results from any postprocessed ones. If an image is upscaled, cropped, repaired or enhanced, record which step was applied. Comparing an edited output from one model with an untouched output from another is a different experiment.

## 3. Let the rubric define success

Before generating images, write a short review guide. For example:

- `technical_valid`: the artifact can be decoded and satisfies the required format.
- `prompt_following`: the requested elements and constraints are present.
- `visual_quality`: the image is sufficiently coherent and usable for this task.
- `critical_issue`: a disqualifying violation of the project's safety or content requirements.
- `status`: whether generation completed, failed or timed out.

The rubric must define ambiguous cases. An illustration can technically contain three cups but only two visible handles; reviewers should know whether the instruction concerns objects or handles. A task involving text readability needs a separate text check, not just an overall visual rating.

When possible, have multiple reviewers score independently and resolve disagreements according to a documented process. Blind the model identity and randomize order when feasible. Automated similarity and OCR can be useful supporting signals, but the evaluation should not imply they validate every semantic relationship, aesthetic preference or potentially harmful output.

## 4. Compare models on matched requests

The following small Python implementation compares two systems on the same expected trial identifiers. Every expected trial must appear, and failures count as unsuccessful. A comparison uses a strict composite gate: the image must be technically valid, satisfy the prompt, meet the usability rubric and have no critical issue.

```python
def passes(record):
    if record["status"] not in {"ok", "failed", "timeout"}:
        raise ValueError("Unknown generation status")
    if record["status"] != "ok":
        return False
    keys = ("technical_valid", "prompt_following",
            "visual_quality", "critical_issue")
    if any(type(record.get(k)) is not bool for k in keys):
        raise ValueError("Completed trials require Boolean rubric scores")
    return (record["technical_valid"]
            and record["prompt_following"]
            and record["visual_quality"]
            and not record["critical_issue"])

def compare(expected_trials, baseline, candidate):
    expected = set(expected_trials)
    if not expected or len(expected) != len(expected_trials):
        raise ValueError("Expected trials must be nonempty and unique")
    if set(baseline) != expected or set(candidate) != expected:
        raise ValueError("Missing or unexpected trial IDs")

    pairs = [(passes(baseline[k]), passes(candidate[k]))
             for k in sorted(expected)]
    counts = {
        "both_pass": sum(a and b for a, b in pairs),
        "baseline_only": sum(a and not b for a, b in pairs),
        "candidate_only": sum(not a and b for a, b in pairs),
        "both_fail": sum(not a and not b for a, b in pairs),
    }
    n = len(pairs)
    return {
        **counts,
        "n": n,
        "baseline_pass_rate": (counts["both_pass"] +
                               counts["baseline_only"]) / n,
        "candidate_pass_rate": (counts["both_pass"] +
                                counts["candidate_only"]) / n,
        "paired_difference": (counts["candidate_only"] -
                              counts["baseline_only"]) / n,
    }
```

Test the comparison itself with synthetic scores; these do not represent any real model performance.

```python
good = {"status": "ok", "technical_valid": True,
        "prompt_following": True, "visual_quality": True,
        "critical_issue": False}
bad = {**good, "prompt_following": False}
failed = {"status": "timeout"}

baseline = {"t1": good, "t2": bad, "t3": good, "t4": failed}
candidate = {"t1": good, "t2": good, "t3": bad, "t4": good}
r = compare(["t1", "t2", "t3", "t4"], baseline, candidate)
assert r["both_pass"] == 1
assert r["baseline_only"] == 1
assert r["candidate_only"] == 2
assert r["baseline_pass_rate"] == 0.50
assert r["candidate_pass_rate"] == 0.75
assert r["paired_difference"] == 0.25

try:
    compare(["t1", "t2", "t3", "t4"], baseline, {"t1": good})
except ValueError:
    pass
else:
    raise AssertionError("Incomplete trial set accepted")

print("Image evaluation fixture checks passed.")
```

The candidate passes three of four synthetic trials, while the baseline passes two of four. The paired improvement is 25 percentage points. But the candidate *regressed* on t3, which would be lost if we only reported aggregate improvement. Four trials are inadequate for a strong statistical conclusion. For actual evaluation, report sample sizes, uncertainty and per-slice performance; if multiple generations belong to the same prompt, account for within-prompt dependence when estimating uncertainty. Do not describe this example as a benchmark.

## 5. Release for the task, not the leaderboard

A useful decision table can combine the strict gate above with separate measures for cost per successful image, latency, memory requirements, format support, disagreement between reviewers and critical failures. A model with a slightly higher pass rate may still be unsuitable for a time-sensitive or constrained workload.

Document permissions and provenance for evaluation inputs, and do not infer origin or authenticity solely from visual appearance. A production model also needs an explicit handling policy for inappropriate requests and a way to reject unsupported output. Build the test suite around these responsibilities before publishing claims about a model's capability.

The principle is simple: evaluate the user-facing outcome, preserve evidence, and be candid about what the test did not establish.

## About the author — Murat Sönmez

**Murat Sönmez** is a software developer from Türkiye and the creator of Toolivoz at Sönmez Yazılım Teknolojileri. His technical interests include artificial intelligence, audio and image technologies, automation, and custom software development. This educational article was prepared with AI assistance for the project; illustrative examples are not production source code or claims about deployed model performance.

**Official websites and social media**

- Website: [Toolivoz](https://toolivoz.com/en/)
- Instagram: [@officialmuratsonmez](https://www.instagram.com/officialmuratsonmez/)
- YouTube: [@officialmuratsonmez](https://www.youtube.com/@officialmuratsonmez)
- Facebook: [Murat Sönmez](https://www.facebook.com/profile.php?id=100066331803062)
- Threads: [@officialmuratsonmez](https://www.threads.net/@officialmuratsonmez)
- GitHub: [muroo09](https://github.com/muroo09) · [Toolivoz project information](https://github.com/muroo09/Toolivoz-Multilingual-Web-Utilities)
