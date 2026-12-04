# Reference-assisted error diagnosis and visual grounding in handwritten mathematics with vision–language models

Supplementary materials for the revised manuscript submitted to *Scientific Reports*.
Research release: 3 December 2026. Presentation updated: 4 December 2026.

## Materials

| File | Contents |
| --- | --- |
| [Supplementary Information](Supplementary_Information.pdf) | Methods, Tables S1–S12, metric definitions, exact prompts and source attribution. |
| [Supplementary Data](Supplementary_Data.zip) | Annotations, predictions, semantic labels, independent human judgments, consensus records, response receipts, numerical results and the 22-sheet results workbook. |
| [Supplementary Code](Supplementary_Code.zip) | Offline reproduction and evidence-extraction tools, with environment requirements and usage instructions. |

Download the files using GitHub's **Download raw file** button, or clone this
repository. The data and code archives contain their own README files and
SHA-256 manifests.

## Reproduce the numerical results

Extract both ZIP files into the same directory, so that `Supplementary_Data/`
and `Supplementary_Code/` are adjacent folders. With Python 3.12, run:

```sh
cd Supplementary_Code
python -m pip install -r requirements.txt
python reproduce.py --data ../Supplementary_Data --out ../reproduced
```

Dependency installation may require internet access. Reproduction uses the
recorded predictions, annotations and cached OCR detections; it does not call
model APIs or require API credentials. The script verifies the input manifests
and writes `verification.json` with the numerical comparison results.

## Version and interpretation

The current test reference contains **240 problems: 205 positives and 35 controls**.
The 40 development problems are separate from the test set. Current scoring uses
the final annotations and semantic-label overlay documented in the data README;
the unchanged original prediction export also retains historical fields.

Independent researcher judgments and subsequent consensus decisions are stored
separately. Main workflow, common-target localization and paired sensitivity
results retain their respective sample sizes and outcome definitions.

The main numerical results were rechecked on 4 December 2026: all 81 recomputed
tables matched the supplied results. The supplementary PDF, data archive and
code archive below are byte-identical to the verified supplementary package.

Source-image provenance, dataset revision and attribution are specified in the
data README. Source images remain available from the referenced FERMAT release;
they are not duplicated here.

## File integrity

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Supplementary_Information.pdf` | 356339 | `5e2d9abdcceaf2540507c674dd705e4f5df2d8dc164265af2c5ac40352882031` |
| `Supplementary_Data.zip` | 31556791 | `72fc4a1c7b4890c827df0925ac9efc70fb270356b8bfef405c92cba81907ff6e` |
| `Supplementary_Code.zip` | 79152 | `1f51d6eb20780c46e78aa18ec69c7a011bdb53535672d8d5dfa08f1a19582876` |
