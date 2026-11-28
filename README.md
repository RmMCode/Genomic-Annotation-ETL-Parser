# Genomic-Annotation-ETL-Parser
- Lightweight and stream-oriented genomic annotation profiling pipeline written in Bash and AWK
- Uses Unix text-processing tools and fail-fast validation to analyze `Saccharomyces cerevisiae` annotation data      without loading the full dataset into a dataframe.

## Project: Genomic Annotation Feature Stream Parser
*Focus areas: Stream I/O, POSIX Shell Scripting, Unix Text Processing, Genomic Annotation Profiling.*

### Motivation 
Genome annotation tables such as `SGD_features.tab` contain structured records describing genes, replication origins, promoters, and other genomic features. This project explores how Unix text-processing tools can be used to inspect and summarize genomic annotation data efficiently without loading the entire dataset into a dataframe. The pipeline profiles annotation status, genomic feature classes, and Watson/Crick strand assignments using a stream-oriented Bash workdlow.

### Methodology & Software 
*   **Pipeline Architecture:** The tool uses standard Unix command-line utilities connected via standard POSIX streams (`stdout`/`stdin`). 
*   **Fail-Fast Design:** To support reliable fail-fast execution, the script implements strict bash safety controls:
    ```bash
    set -ueo pipefail
    ```
    This ensures that the pipeline halts immediately upon encountering any unassigned variables or command exit failures, preventing the downstream propagation of silent errors.
*   **Lightweight Extraction:** It processes data row-by-row directly inside standard streams. Slicing column intervals is handled by `cut`, anchor filtering by `grep` regexes, and complex formatting by `awk`.

### Results & Data Interpretation
Executing `parse_features.sh` successfully profiled **16,454 genomic features**. In a local times execution, the complete profiling workflow processed the dataset in **approximately 0.17 seconds**:
*   **Verified Features:** `5,155`
*   **Uncharacterized Sequences:** `728`
*   **Watson Strand Mapping [W]:** `8,222` (49.97% proportion)
*   **Crick Strand Mapping [C]:** `7,812` (47.48% proportion)

**Why this matters:**  The dataset contains similar numbers of features annotated on the Watson and Crick strands, with `8,222 Watson` and `7,812 Crick` assignments. The workflow demonstrates how command-line tools can rapidly profile structural characteristics of genomic annotation datasets while maintaining a lightweight processing approach.
 
*For additional methodology, analysis, and visualizations, refer to **`YeastFeatures_ParserETL_PARSING (Report)`**.*

## Verified Example Execution
The workflow was tested locally on `SGD_features.tab`. It successfully profiled
16,454 genomic features, including 5,155 verified and 728 uncharacterized
features, and identified 8,222 Watson-strand and 7,812 Crick-strand assignments.

### Annotation Profile
![Successful genomic annotation profiling](images/annotation_profile_summary.png)

### Feature Taxonomy and Successful Completion
![Successful feature taxonomy profiling](images/feature_taxonomy_execution.png)

A local timed execution completed in approximately 0.17 seconds.
