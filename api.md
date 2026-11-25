# API Reference

This page contains the API reference for the Project Lighthouse Anonymize package.

## Main Functions

These are the main functions exported by the top-level `project_lighthouse_anonymize` module.

### project_lighthouse_anonymize.k_anonymize(logger: Logger, input_df: DataFrame, qids: list[str], k: int, qid_to_gtree: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], id_col: str, exclude_qids: Optional[list[str]] = None, rnd_mode: bool = False, dq_metric_to_minimum_dq: Optional[dict[str, float]] = None, rilm_score_epsilon: float = 0.05, rilm_score_epsilon_partition_size_cutoff: float = 0.9, complex_numerical_cut_points_modes: bool = False, dynamic_breakout_rilm_multiplier: Optional[float] = None, parallelism: Optional[int] = 10, anonymize_callbacks: Optional[[AnonymizeCallbacks](#project_lighthouse_anonymize.utils.AnonymizeCallbacks)] = None, timeout_s: Optional[int] = None, use_original_mondrian: bool = False, recursive_partition_size_cutoff: int = 1000)

Apply k-anonymity to an input dataframe.

This function creates a k-anonymity implementation and applies it to the data.
It handles configuration of the anonymization process and validation of the results.

IMPORTANT: When use_original_mondrian=True, the OriginalMondrian implementation
is used, which is intended for research and development purposes only. For
production use cases, please use the default CoreMondrian implementation.

* **Parameters:**
  * **logger** (`Logger`) – Logger for recording the anonymization process
  * **input_df** (`DataFrame`) – Input dataframe to anonymize; the index may be discarded
  * **qids** (`list`[`str`]) – List of column names representing quasi-identifiers
  * **k** (`int`) – Target k value (minimum number of records per equivalence class)
  * **qid_to_gtree** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from column name to generalization tree; note that the
    GTrees may be modified during processing
  * **id_col** (`str`) – Unique identifier column; the index from input_df is ignored
    and may be discarded
  * **exclude_qids** (`Optional`[`list`[`str`]]) – Optional list of QIDs to exclude from computing overall data
    quality metric minimum scores
  * **rnd_mode** (`bool`) – If True, extra debugging information for R&D is enabled
  * **dq_metric_to_minimum_dq** (`Optional`[`dict`[`str`, `float`]]) – Target data quality metric thresholds; if None, defaults from
    default_dq_metric_to_minimum_dq() will be used
  * **rilm_score_epsilon** (`float`) – Threshold for considering multiple cut choices in the Core Mondrian
    algorithm; -1.0 means only the first appropriate cut choice will
    be considered
  * **rilm_score_epsilon_partition_size_cutoff** (`float`) – Multiple appropriate cut choices will only be considered if within
    rilm_score_epsilon AND the partition size is >= input size \*
    this cutoff value
  * **complex_numerical_cut_points_modes** (`bool`) – Whether to use a simple (single cut point) or complex (multiple cut
    points) approach for numerical cuts
  * **dynamic_breakout_rilm_multiplier** (`Optional`[`float`]) – RILM score multiplier for dynamic cut point selection; None disables
    this feature
  * **parallelism** (`Optional`[`int`]) – Number of concurrent processes to use; None means no parallelism
  * **anonymize_callbacks** (`Optional`[[`AnonymizeCallbacks`](#project_lighthouse_anonymize.utils.AnonymizeCallbacks)]) – Optional callback object for tracking performance metrics
  * **timeout_s** (`Optional`[`int`]) – Optional timeout in seconds; when hit, no further cuts will be
    pursued by the Core Mondrian algorithm
  * **use_original_mondrian** (`bool`) – Whether to use the OriginalMondrian implementation; if True, only
    numerical QIDs are supported and microaggregation is used instead
    of range-based generalization
  * **recursive_partition_size_cutoff** (`int`) – Size cutoff for recursive partitioning in the Core Mondrian algorithm.
    This parameter should only be modified for research and development purposes.
* **Returns:**
  A tuple containing:
  1. A k-anonymous dataframe
  2. A dictionary of data quality metrics
  3. A dictionary of disclosure risk metrics
* **Return type:**
  Tuple[pd.DataFrame, Dict[str, float], Dict[str, float]]
* **Raises:**
  **Exception** – If an error occurs or the implementation cannot meet the target k value

### Notes

When use_original_mondrian=True, the OriginalMondrian implementation will be used
instead of the standard Mondrian implementation. Note that OriginalMondrian only
supports numerical QIDs and uses microaggregation (averaging) instead of range-based
generalization.

### project_lighthouse_anonymize.p_sensitize(logger: Logger, input_df: DataFrame, qids: list[str], sens_attr_col: str, target_p: int, target_k: int, sens_attr_value_to_prob: dict[str, float], seed: Optional[int] = None, parallelism: Optional[int] = 10, id_col: Optional[str] = None, rnd_metrics: bool = False)

Apply p-sensitive k-anonymity to an input dataframe.

This function transforms an already k-anonymous dataframe to satisfy
p-sensitive k-anonymity by ensuring each equivalence class contains at
least p distinct sensitive attribute values. It employs a perturbation
approach that modifies sensitive values while preserving the k-anonymity
property of the dataset.

* **Parameters:**
  * **logger** (`Logger`) – Logger for recording the sensitization process
  * **input_df** (`DataFrame`) – Input dataframe to p-sensitize (should already be k-anonymous)
  * **qids** (`list`[`str`]) – List of column names representing quasi-identifiers
  * **sens_attr_col** (`str`) – Sensitive attribute column name (currently only a single sensitive
    attribute is supported)
  * **target_p** (`int`) – Target p value (minimum number of distinct sensitive values in any
    equivalence class)
  * **target_k** (`int`) – Target k value (minimum number of records in any equivalence class)
  * **sens_attr_value_to_prob** (`dict`[`str`, `float`]) – Probability distribution for sampling sensitive attribute values
    during perturbation
  * **seed** (`Optional`[`int`]) – Seed for random number generator; None makes the process non-deterministic
  * **parallelism** (`Optional`[`int`]) – Number of concurrent processes to use for computing metrics
  * **id_col** (`Optional`[`str`]) – Optional unique identifier column for computing metrics
  * **rnd_metrics** (`bool`) – If True, computes additional research-oriented metrics
* **Returns:**
  A tuple containing:
  1. A p-sensitive k-anonymous dataframe
  2. A dictionary of data quality metrics including perturbation statistics
  3. A dictionary of disclosure risk metrics including actual p and k values
* **Return type:**
  Tuple[pd.DataFrame, Dict[str, float], Dict[str, float]]
* **Raises:**
  **RuntimeError** – If the resulting p-sensitive k-anonymous dataframe does not meet the
      target_p or target_k requirements (actual_p < target_p or actual_k < target_k)

### Notes

The function works by modifying sensitive attribute values in equivalence
classes that don’t meet the p requirement, using a controlled perturbation
approach that maintains statistical properties based on the provided
probability distribution.

### project_lighthouse_anonymize.check_dq_meets_minimum_thresholds(dq_metrics: dict[str, float], dq_metric_to_minimum_dq: Optional[dict[str, float]] = None)

Check if data quality metrics meet minimum threshold requirements.

This function determines whether a single set of data quality metrics meets
all specified minimum thresholds. It uses the same logic as select_best_run
but focuses only on threshold validation for a single metric set.

* **Parameters:**
  * **dq_metrics** (`dict`[`str`, `float`]) – Dictionary of data quality metrics to validate
  * **dq_metric_to_minimum_dq** (`Optional`[`dict`[`str`, `float`]]) – Optional mapping from data quality metric names to minimum thresholds;
    if not provided, uses the output from default_dq_metric_to_minimum_dq()
* **Returns:**
  A tuple containing two elements. The first element is a boolean indicating
  if all thresholds are met. The second element is a list of tuples for failing
  metrics, where each tuple contains the failing metric name and a descriptive
  error message.
* **Return type:**
  Tuple[bool, List[Tuple[str, str]]]

### Notes

Missing data quality metrics are considered as passing the threshold check.
NaN values in metrics fail if the corresponding threshold is not NaN.
When a threshold is NaN, that check is effectively disabled.

TODO(Later): Improve error messages to show original metric names instead of
aggregated names like “rilm_categorical_\_minimum” when possible.

### project_lighthouse_anonymize.compute_score(dq_metrics: dict[str, float], dq_metric_to_minimum_dq: Optional[dict[str, float]] = None)

Calculate a quality score for an anonymization result.

This function evaluates the quality of a candidate anonymization solution by
comparing its data quality metrics against threshold values. It produces a
composite score that represents how well the solution preserves data utility.

* **Parameters:**
  * **dq_metrics** (`dict`[`str`, `float`]) – Dictionary of data quality metrics for the candidate solution
  * **dq_metric_to_minimum_dq** (`Optional`[`dict`[`str`, `float`]]) – Target data quality metric thresholds; if None, defaults from
    default_dq_metric_to_minimum_dq() will be used
* **Returns:**
  A composite score where higher values indicate better data quality
* **Return type:**
  float

### Notes

The scoring uses a piecewise sigmoid function to:
1. Penalize solutions that don’t meet minimum thresholds
2. Reward solutions that exceed thresholds, with diminishing returns
3. Balance the importance of different metrics in the final score

The sigmoid parameters have been tuned to provide appropriate sensitivity
at different threshold levels.

A NaN threshold disables its metric (consistent with
check_dq_meets_minimum_thresholds). A NaN metric value against a non-NaN
threshold contributes -2 \* minimum_dq, strictly worse than any measurable
value for that metric, so the total score stays comparable across runs
instead of becoming NaN, which would make selection among runs
order-dependent.

### project_lighthouse_anonymize.select_best_run(dq_metrics_arr: list[dict[str, float]], dq_metric_to_minimum_dq: Optional[dict[str, float]] = None)

Select the best anonymization run from multiple candidates based on data quality.

This function compares multiple anonymization results and selects the one that
best preserves data utility while meeting quality thresholds. It first filters
runs that meet all minimum thresholds, then scores the remaining candidates to
find the optimal one.

* **Parameters:**
  * **dq_metrics_arr** (`list`[`dict`[`str`, `float`]]) – List of data quality metric dictionaries, each representing the metrics
    from one anonymization run (the second output from k_anonymize calls)
  * **dq_metric_to_minimum_dq** (`Optional`[`dict`[`str`, `float`]]) – Optional mapping from data quality metric names to minimum thresholds;
    if not provided, uses the output from default_dq_metric_to_minimum_dq()
* **Returns:**
  A tuple containing two elements. The first element is the index of the best
  run in the input array (0-based). The second element is a boolean indicating
  whether the selected run meets all minimum data quality thresholds (True) or
  not (False).
* **Return type:**
  Tuple[int, bool]

### Notes

The scoring function uses a piecewise sigmoid approach to prioritize runs
that exceed the minimum thresholds by appropriate margins. When no runs meet
all thresholds, the function will select the best available option and
return False for minimum_dq_met.

### project_lighthouse_anonymize.prepare_gtrees(logger: Logger, input_df: DataFrame, qids: list[str], qid_to_gtree: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Prepare and validate generalization trees for anonymization.

This function processes the input gtrees by dropping unneeded ones, adding
default gtrees for object columns that don’t have explicit gtrees, ensuring
geometric sizes are set, and updating internal maps for efficient gtree use.

* **Parameters:**
  * **logger** (`Logger`) – Logger for recording gtree preparation process
  * **input_df** (`DataFrame`) – Input dataframe to analyze for gtree creation
  * **qids** (`list`[`str`]) – List of quasi-identifier column names
  * **qid_to_gtree** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from column names to generalization trees
* **Returns:**
  Processed and validated generalization trees ready for anonymization
* **Return type:**
  Dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)]

### project_lighthouse_anonymize.default_dq_metric_to_minimum_dq()

Provide default recommended thresholds for data quality metrics.

This function returns a dictionary mapping data quality metric names to their
recommended minimum threshold values. These thresholds represent baseline
quality standards that anonymized data should meet to maintain utility.

* **Returns:**
  Dictionary mapping metric names to threshold values
* **Return type:**
  Dict[str, float]

## Constants

Shared constants for Project Lighthouse anonymization utilities.

This module defines constants used across Project Lighthouse anonymization components
for consistency in operations like equality comparisons, random number generation,
and data processing.

## Data Quality Metrics

### Miscellaneous Metrics

Miscellaneous data quality metrics for Project Lighthouse anonymization evaluation.

This module contains additional data quality metrics that support the analysis
of anonymized data but don’t fit into the other specialized metric modules.

Functions:
- compute_suppression_metrics: Record suppression counts and percentages
- compute_average_equivalence_class_metric: Average equivalence class size
- compute_discernibility_metric: Discernibility penalty metric

### project_lighthouse_anonymize.data_quality_metrics.misc.compute_average_equivalence_class_metric(non_suppressed_records: DataFrame, qids: list[str], join_suffix_anon: str)

Compute the average equivalence class metric for anonymized data.

This metric measures the average size of equivalence classes in the anonymized data,
which is defined as the ratio of the total number of records to the number of
equivalence classes. Higher values indicate larger equivalence classes and greater
information loss.

* **Parameters:**
  * **non_suppressed_records** (`DataFrame`) – Output of get_non_suppressed_records containing non-suppressed records with
    both original and anonymized values.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names that define the equivalence classes.
  * **join_suffix_anon** (`str`) – Suffix that was added to anonymized column names during the join operation.
* **Returns:**
  The average equivalence class size. Note that unlike most metrics in this
  module, this metric doesn’t follow the convention of being in [0, 1] with
  higher values meaning higher data quality. Also note it isn’t normalized by k.
* **Return type:**
  float

### Notes

The average equivalence class metric is calculated as:
$|D*|$/$|E*|$ where $|D*|$ is the number of non-suppressed records and $|E*|$ is the
number of equivalence classes in the anonymized dataset.

A higher value indicates larger equivalence classes and thus more information loss.
In an ideally anonymized dataset with minimal information loss, each equivalence
class would have exactly k records.

### References

LeFevre, K., Dewitt, D. J. & Ramakrishnan, R.
Mondrian Multidimensional K-Anonymity. 22nd Int Conf Data Eng Icde’06 1-11 (2006)
doi:10.1109/icde.2006.101.

### project_lighthouse_anonymize.data_quality_metrics.misc.compute_discernibility_metric(non_suppressed_records: DataFrame, suppressed_records: DataFrame, qids: list[str], id_col: str, join_suffix_orig: str, join_suffix_anon: str)

Compute the discernibility metric that penalizes generalization and suppression.

This metric assigns a penalty to each record in the dataset based on how many other
records are indistinguishable from it after anonymization. It captures both the cost
of generalization (by squaring the size of each equivalence class) and the cost of
suppression (by giving suppressed records a maximum penalty).

* **Parameters:**
  * **non_suppressed_records** (`DataFrame`) – Output of get_non_suppressed_records containing non-suppressed records with
    both original and anonymized values.
  * **suppressed_records** (`DataFrame`) – Output of get_suppressed_records containing records that were suppressed
    during the anonymization process.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names that define the equivalence classes.
  * **id_col** (`str`) – Column name of the unique identifier for records.
  * **join_suffix_orig** (`str`) – Suffix that was added to original column names during the join operation.
  * **join_suffix_anon** (`str`) – Suffix that was added to anonymized column names during the join operation.
* **Returns:**
  The discernibility metric value. Note that unlike most metrics in this module,
  this metric doesn’t follow the convention of being in [0, 1] with higher values
  meaning higher data quality. Lower values indicate better data quality.
* **Return type:**
  float

### Notes

The discernibility metric (DM) penalizes each record r as follows. If r is in an
equivalence class E of size ≥ k, the penalty is $|E|$ (the number of records in
the equivalence class). If r is suppressed, the penalty is $|D|$ (the total number
of records in the dataset).

The total DM is the sum of penalties for all records. The smaller the DM value,
the better the quality of the anonymized data.

### References

Bayardo, R. J. & Agrawal, R. Data Privacy through Optimal k-Anonymization.
21st Int Conf Data Eng Icde’05 217-228 (2005) doi:10.1109/icde.2005.42.

### project_lighthouse_anonymize.data_quality_metrics.misc.compute_suppression_metrics(input_df: DataFrame, anon_df: DataFrame)

Compute suppression metrics for records after anonymization.

This function calculates counts and percentages of records that were preserved
and suppressed during the anonymization process. These metrics serve as
secondary data quality indicators that measure record preservation.

* **Parameters:**
  * **input_df** (`DataFrame`) – Original input dataframe before anonymization.
  * **anon_df** (`DataFrame`) – Anonymized output dataframe.
* **Returns:**
  Dictionary containing four metrics:
  - “n_non_suppressed”: Count of records preserved in the anonymized data
  - “pct_non_suppressed”: Percentage of original records preserved
  - “n_suppressed”: Count of records suppressed during anonymization
  - “pct_suppressed”: Percentage of original records suppressed
* **Return type:**
  Dict[str, float]

### Notes

The percentage metrics will sum to 1.0 when the input dataframe is not empty.
If the input dataframe is empty, percentage metrics will be np.nan.

#### SEE ALSO
`get_suppressed_records`
: Function to identify which specific records were suppressed

### NMI (Normalized Mutual Information)

Normalized Mutual Information (NMI) functions for measuring data quality preservation.

This module implements NMI-based data quality metrics for Project Lighthouse anonymization.
NMI measures the preservation of minimal entropy under anonymization, providing a more
general measure than Pearson’s correlation that doesn’t assume linear relationships.

The module implements two versions:
1. NMIv1 = MI(X; Y) / H(X) - measures how much of the original data’s information is preserved
2. NMIv2 = MI(X; Y) / H(Y) - measures how much of the anonymized data’s information comes from original data

Functions:
- compute_normalized_mutual_information_sampled_scaled: Main NMI computation function
- nmi_unscaled_to_scaled: Scaling transformation for entropy adjustment
- Helper functions for data preprocessing and utility calculations

### project_lighthouse_anonymize.data_quality_metrics.nmi.compute_normalized_mutual_information_sampled_scaled(non_suppressed_records: DataFrame, qids: list[str], join_suffix_orig: str, join_suffix_anon: str, sample_size: int = 10000, number_runs: int = 10, scale: bool = True)

Compute Normalized Mutual Information v1 (NMIv1) and v2 (NMIv2), sampled and scaled.

The function computes two versions:
1. NMIv1 = MI(X; Y) / H(X) - measures how much of the original data’s information is preserved
2. NMIv2 = MI(X; Y) / H(Y) - measures how much of the anonymized data’s information comes from original data

* **Parameters:**
  * **non_suppressed_records** (`DataFrame`) – Output of get_non_suppressed_records containing non-suppressed records with
    both original and anonymized values.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names to analyze. Only numerical QIDs will be
    processed; categorical QIDs are ignored.
  * **join_suffix_orig** (`str`) – Suffix that was added to original column names during the join operation.
  * **join_suffix_anon** (`str`) – Suffix that was added to anonymized column names during the join operation.
  * **sample_size** (`int`) – Maximum number of records to use when computing NMI. For larger datasets,
    random sampling is used to improve efficiency.
  * **number_runs** (`int`) – Number of sampling runs to average when sample_size is less than the
    total number of records, to ensure consistent measurements.
  * **scale** (`bool`) – Whether to scale NMI values based on input entropy. When True, the metric
    applies a decreasing penalty to each successive unit of entropy, useful
    when high-entropy inputs don’t require perfect information preservation.
* **Returns:**
  A tuple of two dictionaries:
  1. Dictionary mapping QIDs to their NMIv1 values
  2. Dictionary mapping QIDs to their NMIv2 values
* **Return type:**
  Tuple[Dict[str, float], Dict[str, float]]

### Notes

NMIv1 measures the preservation of minimal entropy under anonymization. In contrast to
Pearson’s correlation, NMIv1 provides a more general measure that doesn’t assume a linear
relationship between variables.

NMIv1 is preferred for Project Lighthouse as it better measures the impact of entropy suppression,
which is more critical for statistical analysis than entropy injection.

When the number of records exceeds the sample_size, we sample the data multiple times to ensure
consistent measurements across datasets of different sizes.

Scale parameter adjusts the NMI value based on input entropy - higher entropy inputs have
relaxed thresholds since not all original entropy is needed for analysis.

The function attempts to determine whether each QID is discrete or continuous
based on its data type, which affects the mutual information computation method.

#### SEE ALSO
[`nmi_unscaled_to_scaled`](#project_lighthouse_anonymize.data_quality_metrics.nmi.nmi_unscaled_to_scaled)
: Function that applies the scaling transformation

### project_lighthouse_anonymize.data_quality_metrics.nmi.nmi_unscaled_to_scaled(unscaled_value: float, input_entropy: float)

Convert from unscaled to scaled NMI by applying an exponential penalty.

As the input entropy increases, less of the total entropy is necessary for successful analysis.
This scaling function applies a decreasing penalty to each successive unit of entropy (nat),
where the first nat has penalty of (1-n), the second nat has (1/2)(1-n), the third nat has
(1/4)(1-n), and so on.

* **Parameters:**
  * **unscaled_value** (`float`) – Raw NMI value before scaling, typically between 0 and 1.
  * **input_entropy** (`float`) – Original entropy H(X) of the data, measured in nats.
* **Returns:**
  Scaled NMI value where higher input entropy has a relaxed threshold.
  The scaling ensures that data with higher entropy doesn’t need to preserve
  as much of its original information to achieve a high score.
* **Return type:**
  float

### Notes

This implements the formula from the Project Lighthouse technical paper:
NMIv1(O, A, i) = 1 - ∫(0->e)(1-n)2^(-x)dx

Where:
- n is the unscaled NMI value
- e is the input entropy
- x is the integration variable

Edge cases handled:
- If unscaled_value is effectively zero: Returns zero
- If input_entropy is effectively zero: Returns NaN (undefined)

The function applies a decreasing penalty to each successive unit of entropy,
reflecting the principle that high-entropy data can tolerate more information
loss while still remaining useful for analysis.

#### SEE ALSO
`__scaled_indefinite_integral`
: Helper function for the integration in the formula

[`compute_normalized_mutual_information_sampled_scaled`](#project_lighthouse_anonymize.data_quality_metrics.nmi.compute_normalized_mutual_information_sampled_scaled)
: Function that uses this scaling

### Pearson Correlation

Pearson’s correlation coefficient metrics for Project Lighthouse data quality evaluation.

This module implements Pearson’s correlation coefficient computation for measuring
the preservation of linear relationships between original and anonymized numerical
quasi-identifiers.

### project_lighthouse_anonymize.data_quality_metrics.pearson.compute_pearsons_correlation_coefficients(non_suppressed_records: DataFrame, qids: list[str], join_suffix_orig: str, join_suffix_anon: str)

Compute Pearson’s correlation coefficient for numerical quasi-identifiers.

This function calculates the Pearson’s correlation coefficient between original and
anonymized values for each numerical QID, floored to be in [0, 1]. This metric
measures the preservation of linear relationships under anonymization.

As described in the Project Lighthouse paper, a value of 1.0 indicates a perfect
positive linear relationship between original and anonymized data, while 0.0 indicates
either no linear relationship or a negative relationship. Negative correlations are
floored to 0 because they represent a complete loss of the original relationship.

* **Parameters:**
  * **non_suppressed_records** (`DataFrame`) – Output of get_non_suppressed_records containing non-suppressed records with
    both original and anonymized values.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names to analyze. Only numerical QIDs will be
    processed; categorical QIDs are ignored.
  * **join_suffix_orig** (`str`) – Suffix that was added to original column names during the join operation.
  * **join_suffix_anon** (`str`) – Suffix that was added to anonymized column names during the join operation.
* **Returns:**
  A dictionary mapping QID names to their Pearson’s correlation coefficients (max(0, rho)).
* **Return type:**
  Dict[str, float]

### Notes

This implementation handles multiple edge cases not explicitly addressed in the literature:

- When all values are identical and unchanged: Returns 1.0 (perfect preservation)
- When all values are identical but changed: Returns 0.0 (complete information loss)
- When original values vary but all anonymized values are identical: Returns 0.0
- When there are insufficient unique values: Returns NOT_DEFINED_NA

A preprocessing step replaces locally suppressed values with the mean of
non-NaN values, where a value is “locally suppressed” if its original value
is non-NaN but its anonymized value is NaN.

### References

Originally used in:
Kim, Y., Ngai, E. C.-H. & Srivastava, M. B.
Cooperative state estimation for preserving privacy of user behaviors in smart grid.
2011 Ieee Int Conf Smart Grid Commun Smartgridcomm 178-183 (2011)
doi:10.1109/smartgridcomm.2011.6102313.

### RILM/ILM

Revised Information Loss Metric (RILM) and Information Loss Metric (ILM) implementations.

This module contains the RILM and ILM metrics extracted from the main data_quality_metrics module
for better organization and modularity. RILM is a revision and extension of ILM adapted specifically
for Project Lighthouse.

RILM measures the preservation of “geometric size” under anonymization:
- For numerical QIDs: Based on how much of the original data’s range (max-min) is preserved
- For categorical QIDs: Based on how far up the generalization hierarchy values are moved

A value of 1.0 indicates perfect information preservation (no loss), while 0.0 indicates
maximum information loss.

Main functions:
- compute_revised_information_loss_metric(): Main RILM entry point
- compute_average_information_loss_metric(): ILM implementation

Helper functions:
- \_compute_il(): Helper for ILM calculation
- \_compute_revised_information_loss_metric_numericals(): RILM for numerical QIDs
- compute_revised_information_loss_metric_categoricals(): RILM for categorical QIDs
- compute_revised_information_loss_metric_value_for_numerical(): Single RILM value for numerical
- compute_revised_information_loss_metric_value_for_categorical(): Single RILM value for categorical

### project_lighthouse_anonymize.data_quality_metrics.rilm_ilm.compute_average_information_loss_metric(non_suppressed_records: DataFrame, qids: list[str], join_suffix_orig: str, join_suffix_anon: str)

Compute the average Information Loss Metric (ILM) for numerical attributes.

This metric measures the information loss due to generalization by comparing the
ranges of attribute values in each equivalence class to the ranges of those
attributes in the original data.

* **Parameters:**
  * **non_suppressed_records** (`DataFrame`) – Output of get_non_suppressed_records containing non-suppressed records with
    both original and anonymized values.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names to analyze. Only numerical QIDs will be
    processed; categorical QIDs are ignored.
  * **join_suffix_orig** (`str`) – Suffix that was added to original column names during the join operation.
  * **join_suffix_anon** (`str`) – Suffix that was added to anonymized column names during the join operation.
* **Returns:**
  The average ILM value, referred to as “the average cost of IL metric” in the
  original paper. Note that this metric doesn’t follow the convention of being
  in [0, 1] with higher values meaning higher data quality. Lower values indicate
  better data quality.
* **Return type:**
  float

### Notes

For each numerical QID and each equivalence class, ILM computes the ratio of the
attribute’s range in the equivalence class to its range in the entire dataset.
These ratios are summed across all QIDs for each equivalence class, multiplied
by the size of the equivalence class, and then averaged across all records.

Edge cases:

- If an attribute has zero width in the original data, no information loss is
  assigned for that attribute.
- If a QID value is NaN in an equivalence class, that attribute is skipped.

### References

Byun, J.-W., Sohn, Y., Bertino, E. & Li, N.
Secure Anonymization for Incremental Datasets. in Workshop on secure data management (2006).

### project_lighthouse_anonymize.data_quality_metrics.rilm_ilm.compute_revised_information_loss_metric(non_suppressed_records: DataFrame, qids: list[str], qid_to_gtree: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], join_suffix_orig: str, join_suffix_anon: str)

Compute the Revised Information Loss Metric (RILM).

RILM is a revision and extension of the Information Loss Metric (ILM) from Byun et al. 2006,
adapted specifically for Project Lighthouse. This metric measures the preservation of
“geometric size” under anonymization:

- For numerical QIDs: Based on how much of the original data’s range (max-min) is preserved
- For categorical QIDs: Based on how far up the generalization hierarchy values are moved

A value of 1.0 indicates perfect information preservation (no loss), while 0.0 indicates
maximum information loss. RILM is modified from ILM to be a column-level metric with values
constrained to [0,1], making it more interpretable and comparable across columns.

* **Parameters:**
  * **non_suppressed_records** (`DataFrame`) – Output of get_non_suppressed_records containing non-suppressed records with
    both original and anonymized values.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names to analyze.
  * **qid_to_gtree** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from QID names to their associated generalization trees (GTrees)
    for categorical QIDs.
  * **join_suffix_orig** (`str`) – Suffix that was added to original column names during the join operation.
  * **join_suffix_anon** (`str`) – Suffix that was added to anonymized column names during the join operation.
* **Returns:**
  A tuple of two dictionaries mapping QIDs to their RILM scores:
  1. Dictionary for numerical QIDs
  2. Dictionary for categorical QIDs
* **Return type:**
  Tuple[Dict[str, float], Dict[str, float]]

### Notes

A numerical QID whose original values are all NaN in the non-suppressed
records has an undefined perimeter (range), so RILM is undefined for it.
Such QIDs are omitted from the numerical result dictionary entirely rather
than mapped to NaN: the QID carries no information to lose, and downstream
threshold checks treat a missing metric as passing while treating a NaN
metric as failing.

#### SEE ALSO
[`compute_revised_information_loss_metric_categoricals`](#project_lighthouse_anonymize.data_quality_metrics.rilm_ilm.compute_revised_information_loss_metric_categoricals)
: Compute RILM for categorical QIDs

[`compute_revised_information_loss_metric_value_for_numerical`](#project_lighthouse_anonymize.data_quality_metrics.rilm_ilm.compute_revised_information_loss_metric_value_for_numerical)
: Compute RILM for numerical values

### project_lighthouse_anonymize.data_quality_metrics.rilm_ilm.compute_revised_information_loss_metric_categoricals(non_suppressed_records: DataFrame, qids: list[str], categorical_qids: list[str], qid_to_gtree: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], join_suffix_anon: str)

Compute the Revised Information Loss Metric (RILM) for categorical QIDs.

This function calculates RILM for categorical columns by measuring how far up the
generalization hierarchy (g-tree) values have been moved during anonymization.
Each node in the g-tree has a “geometric size” that increases as you move up the tree.

* **Parameters:**
  * **non_suppressed_records** (`DataFrame`) – Output of get_non_suppressed_records containing non-suppressed records with
    both original and anonymized values.
  * **qids** (`list`[`str`]) – List of all quasi-identifier column names.
  * **categorical_qids** (`list`[`str`]) – List of categorical quasi-identifier column names (filtered subset of qids).
  * **qid_to_gtree** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID names to their associated generalization trees (GTrees).
    These trees define the generalization hierarchy for each categorical attribute.
  * **join_suffix_anon** (`str`) – Suffix that was added to anonymized column names during the join operation.
* **Returns:**
  Dictionary mapping categorical QID names to their RILM scores. Values range
  from 0.0 (maximum information loss) to 1.0 (no information loss).
* **Return type:**
  Dict[str, float]

### Notes

For each categorical QID, this function:

1. Groups records by equivalence class
2. Calculates the RILM score for each equivalence class based on how far up the
   generalization hierarchy the values have been moved and the “geometric size”
3. Computes a weighted average of RILM scores across all equivalence classes

The calculation handles special cases such as:

- Empty dataframes or no categorical QIDs
- Missing generalization trees for certain QIDs
- QID values that are NaN (Not-a-Number)

#### SEE ALSO
[`compute_revised_information_loss_metric_value_for_categorical`](#project_lighthouse_anonymize.data_quality_metrics.rilm_ilm.compute_revised_information_loss_metric_value_for_categorical)
: Calculates the RILM value for a single categorical attribute value.

`_compute_revised_information_loss_metric_numericals`
: Computes RILM for numerical QIDs.

### project_lighthouse_anonymize.data_quality_metrics.rilm_ilm.compute_revised_information_loss_metric_value_for_categorical(qid: str, gtree: [GTree](#project_lighthouse_anonymize.gtrees.GTree), qid_value: Any)

Compute a single RILM value for a categorical QID value.

RILM for categoricals measures information loss based on the generalization hierarchy (g-tree).
Each node in the g-tree has an associated “geometric size” which increases as you move up the tree.
Leaf nodes have size 0, and the root has the maximum size.

The RILM formula is: 1.0 - (geometric_size_of_node/geometric_size_of_root)

* **Parameters:**
  * **qid** (`str`) – QID name (used only for error messages).
  * **gtree** ([`GTree`](#project_lighthouse_anonymize.gtrees.GTree)) – Generalization tree for this QID, defining the hierarchy of generalization
    levels from specific values (leaves) to the most general value (root).
  * **qid_value** (`Any`) – Anonymized QID value to compute RILM for.
* **Returns:**
  RILM score for this categorical value. Higher values (closer to 1.0)
  indicate better information preservation.
* **Return type:**
  float

### Notes

The RILM score interpretations for categorical values:

- For leaf nodes (original values): RILM = 1.0 (no information loss)
- For root node (\*): RILM = 0.0 (maximum information loss)
- For intermediate nodes: RILM between 0 and 1 based on the proportion of
  geometric size of the node relative to the root’s geometric size

Special cases handled:

- If the QID value is NaN: Returns NOT_DEFINED_NA
- If the root geometric size is NaN: Returns NOT_DEFINED_NA
- If the root geometric size is 0: Returns 1.0 (a zero-perimeter domain has
  no information to lose; this also avoids division by zero)

The function raises a ValueError if the QID value cannot be found in the
generalization tree.

### project_lighthouse_anonymize.data_quality_metrics.rilm_ilm.compute_revised_information_loss_metric_value_for_numerical(perim_oi: float, perim_ec: float)

Compute a single RILM value for a numerical QID in an equivalence class.

For numerical QIDs, RILM measures how much of the original data’s range (perimeter)
is preserved after anonymization. The formula is:

RILM = 1.0 - (perimeter_of_equivalence_class / perimeter_of_original_data)

* **Parameters:**
  * **perim_oi** (`float`) – The “domain size” from the original ILM paper, calculated as max - min
    of the QID’s original values for the entire dataset. For QIDs with
    heavy tails, callers may modify this definition dynamically to better
    accommodate those tails.
  * **perim_ec** (`float`) – The max - min range for the QID’s original values within the
    equivalence class in question.
* **Returns:**
  RILM score for this numerical QID in this equivalence class. Higher values
  (closer to 1.0) indicate better information preservation.
* **Return type:**
  float

### Notes

The RILM calculation inverts the ILM approach to create a metric where:
- 1.0 means perfect information preservation (no generalization)
- 0.0 means maximum information loss (complete generalization)
- NaN is returned when perimeter values are NaN

The formula is designed so that smaller equivalence classes (with less range/generalization)
receive higher scores, reflecting better preservation of the original data distribution.

## Disclosure Risk Metrics

### L-Diversity

L-diversity disclosure risk metrics for Project Lighthouse anonymization evaluation.

This module contains disclosure risk metrics based on l-diversity analysis.
L-diversity measures attribute disclosure risk by evaluating whether sensitive
attribute values within each equivalence class have sufficient diversity to
prevent attribute inference attacks.

Functions:
- compute_entropy_log_l_diversity: Calculate entropy l-diversity disclosure risk across equivalence classes

### project_lighthouse_anonymize.disclosure_risk_metrics.l_diversity.compute_entropy_log_l_diversity(sensitive_df: DataFrame, qids: list[str], sens_attr_col: str)

Compute entropy l-diversity disclosure risk across all equivalence classes.

This function calculates the entropy l-diversity measure based on Definition 4.1 from
Machanavajjhala et al. Entropy l-diversity measures attribute disclosure risk by
computing the entropy of sensitive attribute distributions within each equivalence class.
Lower l-diversity values indicate higher disclosure risk.

* **Parameters:**
  * **sensitive_df** (`DataFrame`) – DataFrame containing the data with sensitive attributes to analyze.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names that define the equivalence classes.
  * **sens_attr_col** (`str`) – Column name of the sensitive attribute to measure diversity for.
    Currently only a single sensitive attribute is supported.
* **Returns:**
  A tuple containing:
  - Average l-diversity across all equivalence classes
  - Minimum l-diversity (lowest value across all equivalence classes)
  - Maximum l-diversity (highest value across all equivalence classes)
* **Return type:**
  Tuple[float, float, float]

### Notes

Unlike other metrics in the project, the l-diversity value isn’t constrained
to [0, 1]. Higher values indicate greater diversity of sensitive values within
equivalence classes, which provides stronger privacy protection and lower
disclosure risk.

The value computed for an equivalence class is the entropy of its sensitive
attribute distribution:
-sum(p_i \* log(p_i))
where p_i is the proportion of records having the ith value of the sensitive
attribute, summed over the values present in the class. Per Definition 4.1
a table is entropy l-diverse when this entropy is >= log(l) for every
equivalence class, so the returned quantity is log(l), not l.

If no QIDs are provided, the entire dataframe is treated as a single
equivalence class, consistent with calculate_p_k.

Records with a NaN sensitive value are excluded from the proportions. An
equivalence class with no non-NaN sensitive values has undefined entropy and
is excluded from the aggregation; if every class is excluded, all three
return values are NaN.

* **Raises:**
  **ValueError** – If any QID or sensitive attribute column has a categorical dtype.
      Use project_lighthouse_anonymize.wrappers.dtype_conversion.
      convert_categorical_to_object() to convert categorical columns first.

### References

A. Machanavajjhala, J. Gehrke, D. Kifer, and M. Venkitasubramaniam,
“L-diversity: privacy beyond k-anonymity,” in 22nd International Conference
on Data Engineering (ICDE’06), Atlanta, GA, USA: IEEE, 2006, pp. 24-24.
doi: 10.1109/ICDE.2006.1.

### P-Sensitive K-Anonymity

P-sensitive k-anonymity disclosure risk validation for Project Lighthouse.

This module provides tools to measure disclosure risk through privacy model validation.
P-sensitive k-anonymity validation directly quantifies re-identification and attribute
disclosure risks by ensuring that anonymized datasets meet specified privacy requirements.

The main functionality includes:
- Calculating k-anonymity and p-sensitive k-anonymity compliance metrics
- Measuring disclosure risk through privacy model validation

### project_lighthouse_anonymize.disclosure_risk_metrics.p_sensitive_k_anonymity.calculate_p_k(input_df: DataFrame, qids: Optional[list[str]] = None, sens_attr: Optional[str] = None)

Calculate the p and k values for p-sensitive k-anonymity disclosure risk assessment.

This function analyzes a dataframe to determine the level of p-sensitive
k-anonymity it provides, which directly measures disclosure risk. K-anonymity
ensures that each combination of quasi-identifier values appears at least k times
(measuring re-identification risk), while p-sensitive k-anonymity additionally
ensures that each such group contains at least p distinct values for the sensitive
attribute (measuring attribute disclosure risk).

* **Parameters:**
  * **input_df** (`DataFrame`) – The dataframe to analyze for disclosure risk.
  * **qids** (`Optional`[`list`[`str`]]) – List of column names to treat as quasi-identifiers. If None, all columns
    except sens_attr are treated as QIDs.
  * **sens_attr** (`Optional`[`str`]) – Name of the sensitive attribute column. If None, only k-anonymity is
    calculated and p will be returned as None.
* **Returns:**
  A tuple containing (p, k) values that measure disclosure risk:
  - p: The minimum number of distinct sensitive values in any equivalence class.
    : Lower p values indicate higher attribute disclosure risk.
      None if sens_attr is not provided.
  - k: The minimum number of records in any equivalence class. Lower k values
    : indicate higher re-identification disclosure risk. Typed Optional for
      API compatibility, but always an int for the non-empty input this
      function requires.
* **Return type:**
  Tuple[Optional[int], Optional[int]]
* **Raises:**
  **ValueError** – If input_df is empty, if any provided column names don’t exist in input_df,
      or if any QID or sensitive attribute column has a categorical dtype.
      Use project_lighthouse_anonymize.wrappers.dtype_conversion.
      convert_categorical_to_object() to convert categorical columns first.

### Notes

- If there are no QIDs provided, the entire dataframe is treated as a single
  equivalence class.
- This function directly measures disclosure risk: lower p,k values indicate
  higher disclosure risk, while higher values indicate better privacy protection.

### Examples

```pycon
>>> df = pd.DataFrame({
...     'zipcode': [12345, 12345, 54321, 54321],
...     'age': [30, 30, 40, 40],
...     'hobby': ['hiking', 'reading', 'hiking', 'reading']
... })
>>> p, k = calculate_p_k(df, qids=['zipcode', 'age'], sens_attr='hobby')
>>> print(f"p={p}, k={k}")
p=2, k=2
```

## Futures

Utility functions for concurrent.futures.

This module provides utilities to work with Python’s concurrent.futures module
for parallel and deferred execution.

### *class* project_lighthouse_anonymize.futures.InProcessResult(func: Callable[..., Any], args: tuple[Any, ...], kwargs: dict[str, Any])

Bases: `object`

A simplified implementation of concurrent.futures.Future interface.

This class provides a minimal implementation of the Future interface
that executes the function in-process when result() is first called,
rather than executing in a separate process or thread.

* **Parameters:**
  * **func** (`Callable`[`...`, `Any`]) – The function to execute
  * **args** (`tuple`[`Any`, `...`]) – Positional arguments to pass to the function
  * **kwargs** (`dict`[`str`, `Any`]) – Keyword arguments to pass to the function

#### cancel()

Placeholder implementation of Future.cancel().

* **Returns:**
  Always returns True as there’s nothing to cancel
* **Return type:**
  bool

#### result()

Execute the function on the first call and return its (cached) result.

Like concurrent.futures.Future, the function is executed exactly once:
subsequent calls return the cached result, and an exception raised by
the first call is cached and re-raised by subsequent calls. Re-executing
would evaluate against the current state of shared arguments, which may
have been mutated since the first call.

* **Returns:**
  The result of calling the function with the provided arguments
* **Return type:**
  Any
* **Raises:**
  **Exception** – The exception raised by the function, on every call

### project_lighthouse_anonymize.futures.make_future(executor: Optional[ProcessPoolExecutor], func: Callable[..., Any], \*args: Any, \*\*kwargs: Any)

Create a Future-like object for concurrent or deferred execution.

This function creates either a real Future (if an executor is provided)
or a placeholder that mimics the Future interface (if no executor).
The latter executes synchronously when its result() method is called.

* **Parameters:**
  * **executor** (`Optional`[`ProcessPoolExecutor`]) – If not None, the function will execute concurrently using this executor.
    If None, the function will execute in the current process when future.result() is called.
  * **func** (`Callable`[`...`, `Any`]) – The function to execute.
  * **\*args** (`Any`) – Positional arguments to pass to the function.
  * **\*\*kwargs** (`Any`) – Keyword arguments to pass to the function.
* **Returns:**
  A Future-like object that will execute the function when its result() method is called.
* **Return type:**
  Union[Future, [InProcessResult](#project_lighthouse_anonymize.futures.InProcessResult)]

## Generalization Trees

Classes and functions to represent and use generalization trees.

This module provides tools for creating, manipulating, and using generalization
trees, which are hierarchical structures used for data anonymization and
generalization. These trees define how specific values can be generalized into
broader categories.

### *class* project_lighthouse_anonymize.gtrees.GTree(tree: Optional[[GTree](#project_lighthouse_anonymize.gtrees.GTree)] = None, json_obj: Optional[dict[str, Any]] = None, identifier: Optional[str] = None, deep: bool = True)

Bases: `Tree`

Generalization tree for hierarchical data representation.

A generalization tree represents hierarchical relationships between values,
with more specific values positioned as leaf nodes and increasingly generalized
values positioned higher in the tree. This structure supports operations for
privacy-preserving data transformations by enabling the replacement of specific
values with more general ones.

This class extends the treelib.Tree class with additional functionality for
efficient lookups and manipulation of generalization hierarchies.

#### value_to_highest_node_nid

Maps values to the highest node ID containing that value

* **Type:**
  dict

#### nid_to_descendant_leaf_values

Maps node IDs to their descendant leaf values

* **Type:**
  dict

#### value_to_leaf_node_nid

Maps values to leaf node IDs

* **Type:**
  dict

#### add_default_geometric_sizes()

Compute and set default geometric sizes for all nodes in the tree.

For each node, the geometric size is computed as 10^i - 1, where i is the
maximum number of unique values from the node to all of its leaves.
This reflects the information loss when generalizing from specific values
to more general categories.

### Notes

This method modifies the tree in place by updating the geometric_size
attribute of each node’s data.

TODO(Later) no longer mutate in place

#### create_node(value: Any, parent: Optional[Node] = None, geometric_size: float = nan, identifier: Optional[str] = None)

Create a new node in the generalization tree.

* **Parameters:**
  * **value** (`Any`) – Value of the node, typically a string. This is what is present in the
    input/output dataframes to/from anonymization. Must be hashable since
    it’s used as a dictionary key.
  * **parent** (`Optional`[`Node`]) – Parent node to which this node will be attached, by default None
  * **geometric_size** (`float`) – Geometric size, used for computing RILM (Relative Information Loss Measure),
    by default NOT_DEFINED_NA
  * **identifier** (`Optional`[`str`]) – Unique identifier for the node, by default None
* **Returns:**
  The newly created Node object
* **Return type:**
  Node

### Notes

This method resets the internal mapping dictionaries since the tree structure
has changed. These mappings will be rebuilt when needed.

#### descendant_leaf_values(node: Node)

Get all values from leaf nodes that are descendants of the given node.

* **Parameters:**
  **node** (`Node`) – The node whose descendant leaf values should be returned
* **Returns:**
  A tuple containing all values from the leaf nodes that are
  descendants of the given node
* **Return type:**
  Tuple[Any, …]

### Notes

This method uses a cached mapping of node IDs to descendant leaf values
for efficiency. The mapping is built if it doesn’t exist.

#### from_config_json(json_obj: dict[str, Any])

Load the tree structure from a JSON dictionary representation.

Populates this GTree instance using the structure and data from a dictionary
that was previously generated by to_config_json(). This enables tree
deserialization from saved configurations.

* **Parameters:**
  **json_obj** (`dict`[`str`, `Any`]) – Dictionary containing the GTree representation

### Notes

This method completely replaces the current tree structure with the one
defined in the input dictionary. The input dictionary is not modified, so
it can be used to construct multiple trees.

All lookup maps are rebuilt from the loaded nodes rather than loaded
directly from the serialized maps in the dictionary. The node structure
in the dictionary is the authoritative source of truth; the serialized
maps are present only as a performance hint and are not read back. This
also avoids a JSON limitation: JSON stringifies all dict keys, so
value-keyed maps serialized with non-string node values (e.g., integer
zip codes) would lose lookup semantics if loaded directly.

* **Raises:**
  **ValueError** – If two leaves share the same value (see
      update_lowest_node_with_descendant_leaves_if).

#### get_geometric_size(node: Node)

Get the geometric size of a node.

* **Parameters:**
  **node** (`Node`) – The node from which to retrieve the geometric size
* **Returns:**
  The geometric size of the node, which may be NaN if undefined
* **Return type:**
  float

### Notes

Geometric size is used for computing Relative Information Loss Measure (RILM)
during anonymization operations.

#### get_highest_node_with_value(value: Any)

Get the highest node in the tree with a given value.

Finds the highest node (closest to the root) in the generalization tree
that has the specified value. If multiple nodes at the same level have
the same value, the one returned is arbitrary.

* **Parameters:**
  **value** (`Any`) – The value to search for
* **Returns:**
  The highest node with the specified value, or None if not found
* **Return type:**
  Node or None

#### get_lowest_node_with_descendant_leaves(values: set[Any], start_value: Optional[Any] = None)

Find the lowest common ancestor node for a set of leaf values.

Locates the lowest node in the generalization tree where all the provided
leaf values are descendants of that node. This is essentially finding the
lowest common ancestor in the tree for the specified leaf values.

* **Parameters:**
  * **values** (`set`[`Any`]) – Set of leaf values whose common ancestor is being sought
  * **start_value** (`Optional`[`Any`]) – Value to find node to start the search from; if None, starts from root,
    by default None
* **Returns:**
  The lowest node that has all specified leaf values as descendants,
  or None if no such node exists
* **Return type:**
  Node or None
* **Raises:**
  **ValueError** – If the values parameter is empty

#### get_value(node: Node)

Get the value stored in a node.

* **Parameters:**
  **node** (`Node`) – The node from which to retrieve the value
* **Returns:**
  The value stored in the node (accessed via the tag attribute)
* **Return type:**
  Any

#### pprint()

Return a pretty (multi-line) string representation of the generalization tree.

* **Returns:**
  String representation of the tree structure
* **Return type:**
  str

#### pprint_geometric_sizes()

Return a pretty (multi-line) string showing the tree’s geometric sizes.

* **Returns:**
  String representation of the tree with geometric size values
* **Return type:**
  str

#### remove_node(identifier: str)

Remove a node from the tree.

* **Parameters:**
  **identifier** (`str`) – The identifier of the node to remove

### Notes

This method resets the internal mapping dictionaries since the tree
structure has changed. These mappings will be rebuilt when needed.

#### remove_subtree(nid: str, identifier: Optional[str] = None)

Remove the subtree starting at node with given ID.

* **Parameters:**
  * **nid** (`str`) – The identifier of the root node of the subtree to remove
  * **identifier** (`Optional`[`str`]) – If provided, only remove the subtree if the node has this identifier,
    by default None

### Notes

This method resets the internal mapping dictionaries since the tree
structure has changed. These mappings will be rebuilt when needed.

#### to_config_json()

Convert the tree to a JSON serializable dictionary.

Creates a JSON-compatible dictionary representation of the GTree, including
its structure, node values, geometric sizes, and internal mappings. This can
be used to persist the tree or transmit it across services.

* **Returns:**
  A dictionary representation of the tree suitable for JSON serialization
* **Return type:**
  Dict[str, Any]

### Notes

This method also updates all internal mappings to ensure the serialized
tree includes the most up-to-date information.

* **Raises:**
  **ValueError** – If two leaves share the same value (see
      update_lowest_node_with_descendant_leaves_if).

#### trim_to_values_needed(values: set[Any])

Create a new tree containing only nodes needed for the specified values.

Produces a pruned copy of the original tree that contains only the paths
and nodes necessary to represent the provided set of values. This is useful
for optimizing tree size when only a subset of values are relevant.

* **Parameters:**
  **values** (`set`[`Any`]) – Set of values that need to be represented in the trimmed tree
* **Returns:**
  A new GTree instance containing only the nodes needed to represent
  the specified values
* **Return type:**
  [GTree](#project_lighthouse_anonymize.gtrees.GTree)

### Notes

The method performs a breadth-first search of the tree and removes subtrees
that don’t contain any of the specified values.

#### update_descendant_leaf_values_if()

Update the internal mapping of nodes to their descendant leaf values.

This method builds the mapping of node IDs to their descendant leaf values
if the mapping doesn’t already exist. This optimizes subsequent calls to
descendant_leaf_values().

* **Returns:**
  True if the mapping was updated, False if it was already populated
* **Return type:**
  bool

### Notes

The method works bottom-up, first processing leaves and then moving up
the tree, ensuring that a node is only processed after all its children
have been processed.

#### update_highest_node_with_value_if()

Update the internal mapping for efficient value-to-node lookups.

This method builds the mapping of values to their highest nodes in the tree
if the mapping doesn’t already exist. This optimizes subsequent calls to
get_highest_node_with_value().

* **Returns:**
  True if the mapping was updated, False if it was already populated
* **Return type:**
  bool

#### update_lowest_node_with_descendant_leaves_if()

Update the internal mapping of leaf values to their corresponding nodes.

This method builds the mapping of leaf values to their node IDs if the
mapping doesn’t already exist. This optimizes subsequent calls to
get_lowest_node_with_descendant_leaves().

* **Returns:**
  True if the mapping was updated, False if it was already populated
* **Return type:**
  bool
* **Raises:**
  **ValueError** – If two leaves share the same value. The value-to-leaf mapping must
      be a function: a silent last-one-wins collision would produce wrong
      lowest-common-ancestor results and overlapping partitions when
      cutting on the gtree.

### *class* project_lighthouse_anonymize.gtrees.GTreeData(geometric_size)

Bases: `tuple`

#### geometric_size

Alias for field number 0

### *class* project_lighthouse_anonymize.gtrees.ReadOnlyGTree(tree: Optional[[GTree](#project_lighthouse_anonymize.gtrees.GTree)] = None, json_obj: Optional[dict[str, Any]] = None)

Bases: [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)

A read-only version of the generalization tree.

This class extends GTree but prevents modifications to the tree structure
after initialization. It raises assertions if any methods that would modify
the tree are called after the tree is locked.

#### locked

Flag indicating whether the tree is in read-only mode

* **Type:**
  bool

### Notes

The tree starts in an unlocked state during initialization to allow for
setup, then becomes locked when initialization is complete.

TODO: Replace assertions with a specific error type for read-only violations

#### add_default_geometric_sizes()

Compute and set default geometric sizes for all nodes in the tree.

For each node, the geometric size is computed as 10^i - 1, where i is the
maximum number of unique values from the node to all of its leaves.
This reflects the information loss when generalizing from specific values
to more general categories.

### Notes

This method modifies the tree in place by updating the geometric_size
attribute of each node’s data.

TODO(Later) no longer mutate in place

#### create_node(value: Any, parent: Optional[Node] = None, geometric_size: float = nan, identifier: Optional[str] = None)

Create a new node in the generalization tree.

* **Parameters:**
  * **value** (`Any`) – Value of the node, typically a string. This is what is present in the
    input/output dataframes to/from anonymization. Must be hashable since
    it’s used as a dictionary key.
  * **parent** (`Optional`[`Node`]) – Parent node to which this node will be attached, by default None
  * **geometric_size** (`float`) – Geometric size, used for computing RILM (Relative Information Loss Measure),
    by default NOT_DEFINED_NA
  * **identifier** (`Optional`[`str`]) – Unique identifier for the node, by default None
* **Returns:**
  The newly created Node object
* **Return type:**
  Node

### Notes

This method resets the internal mapping dictionaries since the tree structure
has changed. These mappings will be rebuilt when needed.

#### from_config_json(json_obj: dict[str, Any])

Load the tree structure from a JSON dictionary representation.

Populates this GTree instance using the structure and data from a dictionary
that was previously generated by to_config_json(). This enables tree
deserialization from saved configurations.

* **Parameters:**
  **json_obj** (`dict`[`str`, `Any`]) – Dictionary containing the GTree representation

### Notes

This method completely replaces the current tree structure with the one
defined in the input dictionary. The input dictionary is not modified, so
it can be used to construct multiple trees.

All lookup maps are rebuilt from the loaded nodes rather than loaded
directly from the serialized maps in the dictionary. The node structure
in the dictionary is the authoritative source of truth; the serialized
maps are present only as a performance hint and are not read back. This
also avoids a JSON limitation: JSON stringifies all dict keys, so
value-keyed maps serialized with non-string node values (e.g., integer
zip codes) would lose lookup semantics if loaded directly.

* **Raises:**
  **ValueError** – If two leaves share the same value (see
      update_lowest_node_with_descendant_leaves_if).

#### remove_node(identifier: str)

Remove a node from the tree.

* **Parameters:**
  **identifier** (`str`) – The identifier of the node to remove

### Notes

This method resets the internal mapping dictionaries since the tree
structure has changed. These mappings will be rebuilt when needed.

#### remove_subtree(nid: str, identifier: Optional[str] = None)

Remove the subtree starting at node with given ID.

* **Parameters:**
  * **nid** (`str`) – The identifier of the root node of the subtree to remove
  * **identifier** (`Optional`[`str`]) – If provided, only remove the subtree if the node has this identifier,
    by default None

### Notes

This method resets the internal mapping dictionaries since the tree
structure has changed. These mappings will be rebuilt when needed.

#### update_descendant_leaf_values_if()

Update the internal mapping of nodes to their descendant leaf values.

This method builds the mapping of node IDs to their descendant leaf values
if the mapping doesn’t already exist. This optimizes subsequent calls to
descendant_leaf_values().

* **Returns:**
  True if the mapping was updated, False if it was already populated
* **Return type:**
  bool

### Notes

The method works bottom-up, first processing leaves and then moving up
the tree, ensuring that a node is only processed after all its children
have been processed.

#### update_highest_node_with_value_if()

Update the internal mapping for efficient value-to-node lookups.

This method builds the mapping of values to their highest nodes in the tree
if the mapping doesn’t already exist. This optimizes subsequent calls to
get_highest_node_with_value().

* **Returns:**
  True if the mapping was updated, False if it was already populated
* **Return type:**
  bool

#### update_lowest_node_with_descendant_leaves_if()

Update the internal mapping of leaf values to their corresponding nodes.

This method builds the mapping of leaf values to their node IDs if the
mapping doesn’t already exist. This optimizes subsequent calls to
get_lowest_node_with_descendant_leaves().

* **Returns:**
  True if the mapping was updated, False if it was already populated
* **Return type:**
  bool
* **Raises:**
  **ValueError** – If two leaves share the same value. The value-to-leaf mapping must
      be a function: a silent last-one-wins collision would produce wrong
      lowest-common-ancestor results and overlapping partitions when
      cutting on the gtree.

### project_lighthouse_anonymize.gtrees.generate_config_file(gtree: [GTree](#project_lighthouse_anonymize.gtrees.GTree), filename: Optional[str] = None)

Serialize a generalization tree to a JSON configuration file.

* **Parameters:**
  * **gtree** ([`GTree`](#project_lighthouse_anonymize.gtrees.GTree)) – The generalization tree to serialize
  * **filename** (`Optional`[`str`]) – Path where the configuration should be written. If None, a temporary
    file will be created, by default None
* **Returns:**
  The path to the written configuration file
* **Return type:**
  str

### Notes

The generated file can be loaded back using the load_from_config_file function.
If no filename is provided, a temporary file with a .json extension will be created.

### project_lighthouse_anonymize.gtrees.load_from_config_file(filename: str)

Load a generalization tree from a JSON configuration file.

* **Parameters:**
  **filename** (`str`) – Path to the JSON configuration file that was created by generate_config_file
* **Returns:**
  A generalization tree reconstructed from the configuration file
* **Return type:**
  [GTree](#project_lighthouse_anonymize.gtrees.GTree)

### Notes

The configuration file should have been created using the generate_config_file
function to ensure proper format.

### project_lighthouse_anonymize.gtrees.make_flat_default_gtree(uniq_values: set[Any])

Create a simple two-level generalization tree with default geometric sizes.

Constructs a flat generalization tree with “\*” as the root node and all unique
values from the input set as direct children (leaf nodes). Geometric sizes are
automatically calculated using the default algorithm.

* **Parameters:**
  **uniq_values** (`set`[`Any`]) – Set of unique values to include as leaves in the tree
* **Returns:**
  A new generalization tree with a flat structure
* **Return type:**
  [GTree](#project_lighthouse_anonymize.gtrees.GTree)

## Mondrian Algorithm

### Core

Core Mondrian algorithm.

This module implements an extension of the Mondrian algorithm [[LeFevre2006]](#lefevre2006) for multidimensional
data anonymization. The algorithm recursively partitions the data space and applies
domain-specific generalization strategies to achieve anonymity. The implementation
is designed to be extensible through different implementation classes that define
behaviors for different technical privacy models [[Bloomston2025a]](#bloomston2025a).

#### Key Enhancements Over Original Mondrian Algorithm:

1. Strategy Pattern Architecture: Uses an implementation interface that allows different
   privacy models to share core functionality while customizing key behaviors.
2. Hybrid Execution Model: Combines both recursive and queue-based processing with
   parallel execution capabilities for improved scalability.
3. Sophisticated Missing Value Handling: Creates separate initial partitions for records
   with missing values in different attribute combinations.
4. Dynamic Suppression Budget Allocation: Proportionally distributes suppression budget
   across partitions based on their sizes.
5. Configurable Cut Selection: Supports multiple methods for numerical cut point selection
   (median, histogram bins) and customizable scoring.
6. Timeout-Based Early Termination: Graceful handling of timeouts while still ensuring
   completed partitions meet privacy requirements.
7. Detailed Statistics Tracking: Optional collection of partition statistics for algorithm
   tuning and quality assessment.

### References

### *class* project_lighthouse_anonymize.mondrian.core.CoreMondrian(logger: Logger, implementation: [Implementation_Base](#project_lighthouse_anonymize.mondrian.implementation.Implementation_Base), recursive_partition_size_cutoff: int, parallelism: Optional[int], deterministic_identifiers: bool = False, track_stats: bool = False)

Bases: `object`

Core Mondrian algorithm implementation for recursive data partitioning and anonymization.

This class orchestrates the anonymization process through recursive partitioning
of the data according to the specified implementation strategy. It manages both
the core algorithm flow and optional parallelization of the partitioning process.

#### Extensions Beyond Original Mondrian:

While the original Mondrian algorithm focused specifically on k-anonymity with a
straightforward recursive implementation, CoreMondrian offers:

1. Strategy-Based Design: Delegates privacy model-specific logic to implementation
   classes, allowing support for k-anonymity, u-anonymity, and other models.
2. Performance Optimizations:
   - Hybrid recursive/queue-based processing for better memory efficiency
   - Optional parallelization for large datasets using process pools
   - Optimized handling of partitions based on size thresholds
3. Enhanced Suppression Management:
   - Sophisticated suppression budget allocation across partitions
   - Proportional distribution of suppression budget based on partition size
   - Proper tracking and accounting of suppression across the partition hierarchy
4. Practical Usability Features:
   - Configurable timeout with graceful termination
   - Optional statistics tracking for algorithm performance analysis
   - Support for deterministic execution for testing and validation

The high-level process is as follows:

```default
# Create objects
implementation = Implementation_Base(..)  # A concrete implementation
mondrian = CoreMondrian(implementation, ..)

# Main anonymization function
anonymized_df = mondrian.anonymize(input_df, qids, gtrees, ..)
  self.implementation.setup(..)

  # Core recursive function that processes each partition
  self.make_cut(partition_data, node_id)

    # Try to find valid cuts for this partition
    for cut, further_cuts, final_cuts in self.make_cut_generate_final_cut():

      # Check if cuts are possible and find the best ones
      if self.implementation.are_cuts_possible():
        for cut_choice in self.implementation.cut_choices():
          for proposed_cut in self.implementation.propose_cuts():
            if self.implementation.is_proposed_cut_appropriate():
              # Keep valid proposed cut

      # Process the best proposed cuts
      self.make_cut_generate_final_cut_from_proposed_cuts():
        self.implementation.score_proposed_cut()
        self.implementation.generate_final_cuts()

      # Recursive processing of smaller partitions
      for partition in recursive_cuts:
        self.make_cut()  # Recursive call

  return tree.candidate_solution()
```

* **param logger:**
  Logger for recording the anonymization process.
* **type logger:**
  `Logger`
* **param implementation:**
  Concrete implementation of anonymization strategy.
* **type implementation:**
  [`Implementation_Base`](#project_lighthouse_anonymize.mondrian.implementation.Implementation_Base)
* **param recursive_partition_size_cutoff:**
  Threshold for partition size to determine whether to process recursively.
* **type recursive_partition_size_cutoff:**
  `int`
* **param parallelism:**
  Number of parallel workers to use, None disables parallelism.
* **type parallelism:**
  `Optional`[`int`]
* **param deterministic_identifiers:**
  If True, generates deterministic node identifiers.
* **type deterministic_identifiers:**
  `bool`
* **param track_stats:**
  If True, tracks detailed statistics about the anonymization process.
* **type track_stats:**
  `bool`

### Notes

The algorithm uses a hybrid recursive/queue-based approach for processing data partitions,
with optional parallelization for larger datasets. The implementation
determines specific behaviors related to the technical privacy model being enforced.

#### anonymize(input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], exclude_qids: list[str], dq_metric_to_minimum_dq: dict[str, float], max_suppression_multiplier: float = 1.0, timeout_s: Optional[int] = None, track_qid_cuts: bool = False, node_identifier_col: Optional[str] = None)

Anonymize a dataset using the Core Mondrian algorithm.

This is the main entry point for anonymization. It orchestrates the complete
anonymization process, including setting up the implementation, creating the initial
partitioning, processing partitions (potentially in parallel), and assembling
the final anonymized dataset.

* **Parameters:**
  * **input_df** (`DataFrame`) – The input DataFrame to anonymize.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names in the input DataFrame.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from QID column names to generalization trees.
  * **exclude_qids** (`list`[`str`]) – QIDs to exclude from computing overall data quality metric minimum scores.
  * **dq_metric_to_minimum_dq** (`dict`[`str`, `float`]) – Mapping from data quality metric names to minimum acceptable values.
  * **max_suppression_multiplier** (`float`) – Multiplier for the maximum suppression budget.
  * **timeout_s** (`Optional`[`int`]) – Optional timeout in seconds. If specified, the algorithm will finish early
    if this time is reached.
  * **track_qid_cuts** (`bool`) – If True, tracks and includes QID cut information in the output.
  * **node_identifier_col** (`Optional`[`str`]) – If provided, adds a column with this name to the output containing node identifiers.
* **Returns:**
  The anonymized DataFrame.
* **Return type:**
  pd.DataFrame

### Notes

The anonymization process:
1. Sets up the implementation with the input data
2. Calculates the suppression budget based on minimum data quality requirements
3. Creates initial partitioning based on missing values in QIDs
4. Processes partitions recursively and/or in parallel
5. Assembles the final anonymized dataset

The algorithm respects the suppression budget to ensure that the specified
minimum data quality metrics can be achieved.

#### debug_logging_enabled()

Check if debug logging is enabled.

* **Returns:**
  True if the logger is configured for DEBUG level logging, False otherwise.
* **Return type:**
  bool

### Notes

This is used throughout the code to conditionally execute debug logging
statements which can significantly impact performance when enabled.

#### make_cut(data: [Node_DeferredCutData](#project_lighthouse_anonymize.mondrian.tree.Node_DeferredCutData), nid: str)

Process a partition node and create a subtree representing cuts for anonymization.

This method is the core recursive function that processes each partition.
It attempts to find valid cuts for the partition, creates a tree structure
representing the anonymization decisions, and handles the suppression budget
allocation for child partitions.

* **Parameters:**
  * **data** ([`Node_DeferredCutData`](#project_lighthouse_anonymize.mondrian.tree.Node_DeferredCutData)) – Data for the partition node to process, including the DataFrame and suppression budget.
  * **nid** (`str`) – Node identifier for the current partition.
* **Returns:**
  - The node identifier of the processed partition
  - A MondrianTree representing the anonymization structure for this partition
* **Return type:**
  Tuple[str, [MondrianTree](#project_lighthouse_anonymize.mondrian.tree.MondrianTree)]

### Notes

This method:
1. Attempts to find valid cuts that stay within the suppression budget
2. Creates a tree structure with the chosen cut as the root
3. Handles final cuts (leaf nodes) directly
4. Divides remaining partitions into deferred (large) and recursive (small)
5. Processes recursive partitions immediately, allocating suppression budget
6. Creates deferred cut nodes for larger partitions to be processed later

The suppression budget is carefully managed across the partitioning to ensure
that the total suppression doesn’t exceed the maximum allowed.

#### make_cut_generate_final_cut(input_df: DataFrame, max_suppression_n: int, nid: str, gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], stats: Optional[[FunnelStats](#project_lighthouse_anonymize.mondrian.funnel_stats.FunnelStats)])

Generate a final cut for a partition by considering possible cut choices.

This method examines a partition to determine if cuts are possible, evaluates
potential cut choices, and proposes specific cuts. It ultimately generates
final cuts for the best proposals, or returns a base case cut if no suitable
cuts can be made.

* **Parameters:**
  * **input_df** (`DataFrame`) – The input DataFrame partition to be considered for cutting.
  * **max_suppression_n** (`int`) – Maximum number of records that can be suppressed.
  * **nid** (`str`) – Node identifier for logging purposes.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from QID column names to generalization trees.
  * **stats** (`Optional`[[`FunnelStats`](#project_lighthouse_anonymize.mondrian.funnel_stats.FunnelStats)]) – If provided, tracks statistics about the cut process.
* **Yields:**
  *Tuple[Node_Cut, List[pd.DataFrame], List[pd.DataFrame]]* – For each acceptable cut:
  - The Node_Cut representing the cut
  - A list of DataFrames for further partitioning
  - A list of DataFrames that are final cuts, i.e., will not be further partitioned

### Notes

This method first determines if cuts are possible using the implementation’s
are_cuts_possible method. If cuts are possible, it considers QIDs with at least
two unique values for cutting, examines cut choices, proposes specific cuts,
and evaluates their appropriateness. If no suitable cuts are found, or if cuts
are not possible, a base case cut is generated.

#### make_cut_generate_final_cut_from_proposed_cuts(input_df: DataFrame, max_suppression_n: int, nid: str, gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], proposed_cuts: list[[ProposedCut](#project_lighthouse_anonymize.mondrian.tree.ProposedCut)], stats: Optional[[FunnelStats](#project_lighthouse_anonymize.mondrian.funnel_stats.FunnelStats)])

Generate final cuts from a list of proposed cuts.

This method processes a list of proposed cuts, scores them (if there are multiple),
and generates final cuts for each proposal. It yields those final cuts that stay
within the suppression budget.

* **Parameters:**
  * **input_df** (`DataFrame`) – The input DataFrame to be partitioned.
  * **max_suppression_n** (`int`) – Maximum number of records that can be suppressed.
  * **nid** (`str`) – Node identifier for logging purposes.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from QID column names to generalization trees.
  * **proposed_cuts** (`list`[[`ProposedCut`](#project_lighthouse_anonymize.mondrian.tree.ProposedCut)]) – List of proposed cuts to consider.
  * **stats** (`Optional`[[`FunnelStats`](#project_lighthouse_anonymize.mondrian.funnel_stats.FunnelStats)]) – If provided, tracks statistics about the cut process.
* **Yields:**
  *Tuple[Node_Cut, List[pd.DataFrame], List[pd.DataFrame]]* – For each acceptable proposed cut:
  - The Node_Cut representing the cut
  - A list of DataFrames for further partitioning
  - A list of DataFrames that are final cuts, i.e., will not be further partitioned

### Notes

This method first scores and sorts multiple proposed cuts if there are more than one.
For each proposed cut, it generates final cuts and checks if they meet the suppression
budget. Only acceptable cuts (those that don’t exceed the suppression budget) are yielded.

#### make_node_cut(proposed_cut: [ProposedCut](#project_lighthouse_anonymize.mondrian.tree.ProposedCut), input_df: DataFrame, max_suppression_n: int, further_cuts: list[DataFrame], final_cuts: list[DataFrame], n_suppressed: int)

Create a Node_Cut object from a proposed cut.

* **Parameters:**
  * **proposed_cut** ([`ProposedCut`](#project_lighthouse_anonymize.mondrian.tree.ProposedCut)) – The proposed cut to convert to a Node_Cut.
  * **input_df** (`DataFrame`) – The input DataFrame being partitioned.
  * **max_suppression_n** (`int`) – Maximum number of records that can be suppressed.
  * **further_cuts** (`list`[`DataFrame`]) – List of DataFrames for further partitioning.
  * **final_cuts** (`list`[`DataFrame`]) – List of DataFrames that are final cuts.
  * **n_suppressed** (`int`) – Number of records suppressed by this cut.
* **Returns:**
  A Node_Cut object representing this cut in the Mondrian tree.
* **Return type:**
  [Node_Cut](#project_lighthouse_anonymize.mondrian.tree.Node_Cut)

#### make_node_deferred_cut(input_df: DataFrame, max_suppression_n: int)

Create a standard deferred cut node.

This method creates a node that represents a partition in the Mondrian tree
that will be processed later (typically by the parallel processing machinery).

* **Parameters:**
  * **input_df** (`DataFrame`) – The DataFrame for this partition.
  * **max_suppression_n** (`int`) – Maximum number of records that can be suppressed in this partition.
* **Returns:**
  A deferred cut node representing this partition.
* **Return type:**
  [Node_DeferredCutData](#project_lighthouse_anonymize.mondrian.tree.Node_DeferredCutData)

#### make_node_deferred_cut_\_partition_root(input_df: DataFrame, max_suppression_n: int)

Create a special deferred cut node for an initial partition root.

This method creates a node that represents an initial partition in the Mondrian
tree that will be processed later. It differs from regular deferred cut nodes
in that it specifically tracks that it’s a partition root.

* **Parameters:**
  * **input_df** (`DataFrame`) – The DataFrame for this partition.
  * **max_suppression_n** (`int`) – Maximum number of records that can be suppressed in this partition.
* **Returns:**
  A deferred cut node marked as a partition root.
* **Return type:**
  [Node_DeferredCutData](#project_lighthouse_anonymize.mondrian.tree.Node_DeferredCutData)

### Notes

If track_stats is enabled, this method also attaches a new FunnelStats object
to the node to track statistics for this partition.

#### make_node_final_cut(output_df: DataFrame)

Make a final cut Data object.

This method creates a final cut node containing a DataFrame that will not be
further partitioned. It represents a leaf node in the Mondrian tree.

* **Parameters:**
  **output_df** (`DataFrame`) – The DataFrame representing the final partition.
* **Returns:**
  A final cut node containing this partition.
* **Return type:**
  [Node_FinalCutData](#project_lighthouse_anonymize.mondrian.tree.Node_FinalCutData)

### Notes

Implementations that added columns by overriding setup\* methods
should remove them by overriding this method.

#### signal_anonymize_timeout(timeout_s: int)

Monitor and enforce a timeout for the anonymization process.

This method runs in a separate thread and sets the timeout_hit flag
after the specified timeout period if the anonymization is still running.

* **Parameters:**
  **timeout_s** (`int`) – Timeout period in seconds.

### Notes

This method is called in a separate thread from the anonymize method.
When the timeout is reached, it sets the timeout_hit flag which causes
the algorithm to finish its current processing and return the best
anonymization achieved so far, rather than continuing to optimize.

### Funnel Stats

Statistics tracking for Mondrian funnel analysis.

This module provides tools for collecting and analyzing performance metrics during
the Mondrian algorithm’s execution. It tracks the progression of cut choices through
various stages of the algorithm (examination, consideration, proposal, finalization,
and acceptance), breaking down statistics by quasi-identifier and data type
(categorical vs. numerical).

These statistics help with analyzing algorithm efficiency, identifying bottlenecks,
and understanding how different attributes contribute to the anonymization process.

### *class* project_lighthouse_anonymize.mondrian.funnel_stats.FunnelStats

Bases: `object`

Tracks statistics about the Mondrian cut processing funnel.

This class collects and aggregates statistics about the Mondrian algorithm’s
execution, tracking how many cut choices progress through each stage of
the processing pipeline:

1. Examination: All potential cut choices considered
2. Consideration: Cut choices selected for further evaluation
3. Proposal: Cut choices that generate concrete proposed partitions
4. Finalization: Proposed cuts that result in final partitions
5. Acceptance: Final cuts that are actually accepted into the solution

Statistics are tracked across three dimensions:
- Overall totals across all QIDs
- Per-QID breakdowns showing how each attribute performs
- Categorical vs numerical QID comparisons

The class provides methods to increment counters, merge statistics from
different execution branches, and generate detailed reports.

#### copy()

Create a deep copy of this FunnelStats object.

Returns:
: A new FunnelStats instance with the same statistics as this one,
  but with independent counter objects that can be modified separately.

#### increment_accepted(qid: str, is_categorical: bool = False)

Increment counter for accepted cuts.

Called when a final cut is accepted as part of the solution.
This is the final stage in the funnel process.

Args:
: qid: The quasi-identifier name used in the accepted cut
  is_categorical: Whether this QID is categorical (True) or numerical (False)

#### increment_examined(qid: str, is_categorical: bool = False)

Increment counter for examined cut choices.

Called when the algorithm examines a potential attribute to cut on.
This is the first stage in the funnel process.

Args:
: qid: The quasi-identifier name being examined
  is_categorical: Whether this QID is categorical (True) or numerical (False)

#### increment_final(qid: str, is_categorical: bool = False)

Increment counter for final cuts generated.

Called when a proposed cut has been processed and results in
final partitions. This is the fourth stage in the funnel process.

Args:
: qid: The quasi-identifier name used for the final cut
  is_categorical: Whether this QID is categorical (True) or numerical (False)

#### increment_proposed(qid: str, is_categorical: bool = False)

Increment counter for proposed cuts.

Called when a cut under consideration is fully evaluated and
proposed as a candidate partition. This is the third stage in the funnel.

Args:
: qid: The quasi-identifier name being proposed for partitioning
  is_categorical: Whether this QID is categorical (True) or numerical (False)

#### increment_under_consideration(qid: str, is_categorical: bool = False)

Increment counter for proposed cuts under consideration.

Called when a cut choice passes initial filtering and is selected
for further evaluation. This is the second stage in the funnel process.

Args:
: qid: The quasi-identifier name under consideration
  is_categorical: Whether this QID is categorical (True) or numerical (False)

#### merge(other: Optional[[FunnelStats](#project_lighthouse_anonymize.mondrian.funnel_stats.FunnelStats)])

Merge another FunnelStats object into this one.

This method combines the statistics from another FunnelStats instance
with this one, which is useful when aggregating results from parallel
processing or from subtrees in the Mondrian algorithm.

Args:
: other: Another FunnelStats object to merge into this one.
  : If None, this method does nothing.

#### summary()

Return a brief summary of statistics suitable for concise logging.

This method provides a compact representation of the key statistics
for use in log messages or when a full report would be too verbose.

Returns:
: A concise string representation with the main funnel stage counts

### Implementation

Base implementation for privacy-preserving data anonymization.

This module defines the abstract base class and shared logic for implementing
different technical privacy models using the Core Mondrian algorithm. It provides
the foundation for various anonymization strategies like k-anonymity and u-anonymity
by defining the common functionality while allowing specific implementations to
override key methods.

The Implementation_Base class encapsulates:
1. Core data partitioning logic for both numerical and categorical attributes
2. Cut selection and scoring mechanics
3. Abstract methods that specific privacy models must implement
4. Generalization and suppression mechanisms

#### Key Architectural Differences from Original Mondrian:

The original Mondrian algorithm was specifically designed for k-anonymity, whereas
this implementation uses a strategy pattern through the Implementation_Base class
that allows for multiple privacy models (k-anonymity, u-anonymity, etc.) with
different behaviors. This architecture enables:

1. Pluggable Privacy Models: Different technical privacy models can be implemented
   by extending the base class and overriding specific abstract methods.
2. Customizable Cut Selection: The implementation allows different strategies for
   selecting attributes to cut and evaluating those cuts based on data quality metrics.
3. Flexible Partition Validation: Each implementation can define its own criteria
   for when partitions can be further cut and when they should become final cuts.
4. Separation of Concerns: The base implementation handles common operations like
   generalization and suppression mechanics, while concrete implementations focus
   on the specific requirements of each privacy model.

Implementations derived from this base class can customize the anonymization behavior
by defining how cuts are chosen, validated, and scored according to the specific
technical privacy model being enforced.

### *class* project_lighthouse_anonymize.mondrian.implementation.Implementation_Base(logger: Logger, cut_choice_score_epsilon: Optional[float], cut_score_epsilon_partition_size_cutoff: Optional[float], numerical_cut_points_modes: tuple[[NumericalCutPointsMode](#project_lighthouse_anonymize.mondrian.implementation.NumericalCutPointsMode), ...])

Bases: `object`

Abstract base class for Core Mondrian algorithm implementations.

This class defines the interface and common functionality for different
implementations of the Mondrian algorithm, each enforcing different technical
privacy models such as k-anonymity or u-anonymity.

#### Design Differences from Original Mondrian:

The original Mondrian algorithm (LeFevre et al., 2006) implemented a monolithic
approach specifically for k-anonymity with fixed cut selection mechanics. In contrast,
this Implementation_Base class:

1. Uses the Strategy Pattern: Separates the algorithm structure (in CoreMondrian)
   from the privacy model-specific behaviors defined in concrete implementations.
2. Provides Extension Points:

   Defines abstract methods that subclasses must implement
   to specify their privacy model’s unique requirements:
   - validate(): Checks if a partition meets the specific privacy model requirements
   - are_cuts_possible(): Determines if further splitting a partition is feasible
   - cut_choices(): Generates and ranks potential attributes to cut on
   - propose_cuts_numerical_impl() and propose_cuts_categorical_impl(): Implement
     type-specific cutting logic
3. Shares Common Functionality:

   Implements reusable mechanisms applicable across
   different privacy models:
   - QID setup and validation
   - Cut proposal generation and scoring
   - Generalization and suppression logic
   - Partition classification and merging

The base implementation provides mechanisms for:
- Setting up and processing both categorical and numerical quasi-identifiers (QIDs)
- Proposing and evaluating different partition cuts
- Scoring proposed cuts to optimize for data utility
- Generalizing and potentially suppressing values to meet privacy requirements

Concrete implementations must override abstract methods to define specific behaviors
related to their technical privacy model, such as determining when cuts are possible
or when a partition meets the privacy requirements.

#### are_cuts_possible(input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Check if further cuts are possible while maintaining privacy requirements.

This method determines whether additional cuts can be made to the DataFrame
while still satisfying the technical privacy model. It is a preliminary check
before attempting to identify specific cut choices.

* **Parameters:**
  * **input_df** (`DataFrame`) – The DataFrame partition to evaluate for potential further cuts.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  True if further cuts are possible while maintaining privacy requirements,
  False otherwise.
* **Return type:**
  bool

### Notes

The base implementation always returns True, but concrete implementations
should override this method to reflect the specific constraints of their
privacy model.

This method is called before attempting to identify specific cut choices,
allowing for an early exit if no valid cuts are possible.

#### classify_and_merge_partitions(partition_dfs: list[DataFrame], qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], force_output_df: bool = False)

Classify partitions and merge intermediate ones that don’t meet cut criteria.

This function takes a list of partition DataFrames and classifies each as:
1. Further cut candidates - partitions that can be further subdivided
2. Final cut candidates - partitions that should become final cuts
3. Intermediate partitions - partitions that don’t clearly fit either category

* **Parameters:**
  * **partition_dfs** (`list`[`DataFrame`]) – List of partition DataFrames to classify
  * **qids** (`list`[`str`]) – List of quasi-identifier column names
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Dictionary mapping QID column names to their GTree objects
  * **force_output_df** (`bool`) – If True, move all further_dfs to output_dfs, effectively preventing further cuts

### Notes

Intermediate partitions are merged into a single DataFrame and then
reclassified. This helps reduce the number of proposed cuts by treating
related intermediate partitions as a unified group.

Note: Some intermediate partitions may be discarded if, even after merging,
they cannot meet the criteria for either further or final cuts.

* **Returns:**
  A tuple of (output_dfs, further_dfs) where:
  - output_dfs: List of DataFrames that should become final cuts
  - further_dfs: List of DataFrames that can be further subdivided

#### could_be_a_final_cut(partition_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Check if a partition could become a valid final cut.

This method determines whether a partition could potentially satisfy the technical
privacy model requirements after generalization and thus become a valid final cut.
It is used to identify partitions that should be kept versus those that must be suppressed.

* **Parameters:**
  * **partition_df** (`DataFrame`) – The DataFrame partition to evaluate.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  True if the partition could become a valid final cut after generalization,
  False otherwise.
* **Return type:**
  bool

### Notes

The default implementation simply delegates to is_a_further_cut, which is often
a conservative but correct approach. However, implementations may override this
method to implement more precise criteria specific to their privacy model.

This method is used in both classify_and_merge_partitions and generalize_and_suppress
to determine which partitions should be kept versus suppressed.

#### *abstractmethod* cut_choices(nid: str, input_df: DataFrame, gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], qids_to_consider: list[str])

Generate potential cut choices for partitioning the data.

This abstract method must be implemented by concrete classes to determine
which QIDs should be considered for cutting and how they should be scored.
It generates a sequence of CutChoice objects that represent possible ways
to partition the data, in order of preference.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be considered for cutting.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
  * **qids_to_consider** (`list`[`str`]) – List of QID column names that have at least two unique values and
    should be considered for cutting.
* **Yields:**
  *CutChoice* – Potential cut choices for partitioning the data, each specifying:
  - The QID column to cut on
  - A score to compare cuts (lower is better)
  - Whether the QID is categorical

### Notes

Implementations should yield CutChoice objects in order of preference.
The Core Mondrian algorithm will consider these choices in the yielded order,
possibly grouping similar-scoring choices together based on the
cut_choice_score_epsilon parameter.

#### debug_logging_enabled()

#### generalize_and_suppress(nid: str, input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Transform a partition into a final cut through generalization and suppression.

This method applies generalization to QID values in a partition and potentially
suppresses records that cannot be adequately anonymized. It converts a raw
partition into an anonymized final cut that meets the privacy requirements.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to generalize and potentially suppress.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  The generalized DataFrame if it meets privacy requirements, or
  None if the partition cannot be adequately anonymized and should
  be entirely suppressed.
* **Return type:**
  pd.DataFrame or None

### Notes

The method performs these steps:

1. First checks if the partition could be a valid final cut
2. For each categorical QID, generalizes values to the lowest common ancestor
   in the generalization tree
3. For each numerical QID, applies micro-aggregation by replacing values with
   the mean if there are multiple distinct values
4. Optionally suppresses records with excessive generalization
5. Performs a final validation to ensure privacy requirements are met

Implementations that add columns during setup should override this method
to remove those columns before calling super().

#### generate_final_cuts(nid: str, proposed_cut: [ProposedCut](#project_lighthouse_anonymize.mondrian.tree.ProposedCut), input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Generate final cuts for a proposed cut and apply generalization.

This method processes a proposed cut, applies generalization to all output
partitions that should become final cuts, and calculates the number of
records suppressed in the process.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **proposed_cut** ([`ProposedCut`](#project_lighthouse_anonymize.mondrian.tree.ProposedCut)) – The proposed cut to finalize.
  * **input_df** (`DataFrame`) – The original DataFrame partition that was cut.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  A tuple containing:
  - further_cuts: List of DataFrames for further partitioning
  - final_cuts: List of generalized DataFrames that are final cuts
  - n_suppressed: Number of records that were suppressed
* **Return type:**
  Tuple[List[pd.DataFrame], List[pd.DataFrame], int]

### Notes

The method:
1. Takes the proposed cut’s further_cuts directly
2. Processes each output_df through generalize_and_suppress
3. Collects valid final cuts (those that meet privacy requirements)
4. Calculates the number of records suppressed during the process

Records are considered suppressed if they are not included in any further_cuts
or final_cuts DataFrame.

#### is_a_further_cut(partition_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Check if a partition can be further cut while maintaining privacy.

This method determines whether a specific partition could be cut further
while still satisfying the technical privacy model requirements. It is used
to classify partitions during the anonymization process.

* **Parameters:**
  * **partition_df** (`DataFrame`) – The DataFrame partition to evaluate.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  True if the partition can be further cut while maintaining privacy requirements,
  False otherwise.
* **Return type:**
  bool

### Notes

The base implementation always returns False, but concrete implementations
should override this method to reflect the specific constraints of their
privacy model.

This method is used by classify_and_merge_partitions to determine which
partitions should be processed further versus which are ready for final
generalization.

#### is_cut_choice_close(x: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), y: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice))

Check if two cut choices have scores close enough to be considered together.

This method determines whether two cut choices have similar enough scores
that both should be evaluated for their impact on data quality. It uses the
cut_choice_score_epsilon parameter to establish a threshold for similarity.

* **Parameters:**
  * **x** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – First cut choice to compare.
  * **y** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – Second cut choice to compare.
* **Returns:**
  True if the scores are close enough to consider both cut choices,
  False otherwise.
* **Return type:**
  bool

### Notes

If cut_choice_score_epsilon is None, this method always returns True,
indicating that all cut choices should be considered regardless of their
score differences.

#### is_proposed_cut_appropriate(proposed_cut: [ProposedCut](#project_lighthouse_anonymize.mondrian.tree.ProposedCut), input_df: DataFrame, max_suppression_n: int, gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Determine if a proposed cut is appropriate for further consideration.

This method evaluates whether a proposed cut is suitable for further processing.
The base implementation simply checks if the cut produces more than one partition,
but subclasses may override this to implement more complex validation logic.

* **Parameters:**
  * **proposed_cut** ([`ProposedCut`](#project_lighthouse_anonymize.mondrian.tree.ProposedCut)) – The proposed cut to evaluate.
  * **input_df** (`DataFrame`) – The original DataFrame partition that the cut would be applied to.
  * **max_suppression_n** (`int`) – Maximum number of records that can be suppressed.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  True if the proposed cut is appropriate for further consideration,
  False otherwise.
* **Return type:**
  bool

### Notes

The base implementation only checks if the cut produces multiple partitions
(i.e., if it actually divides the data) OR produces one partition and
suppresses some rows. Subclasses may implement more complex validation
logic based on the specific privacy model requirements.

#### keep_examining_cut_choices(nid: str, prior_cut_choice: Optional[[CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice)], cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), input_df: DataFrame)

Determine whether to continue examining additional cut choices.

This method decides whether the algorithm should continue examining more
cut choices after already finding some viable options. It implements an
optimization that stops examining cut choices when:
1. We’ve already found a cut choice, AND
2. Either:

> 1. The new cut choice’s score is not close to the prior one’s score, OR
> 2. The partition is small enough that we want to limit processing time
* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **prior_cut_choice** (`Optional`[[`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)]) – The previously examined cut choice that was found viable, if any.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The current cut choice being considered.
  * **input_df** (`DataFrame`) – The DataFrame partition being considered for cutting.
* **Returns:**
  True if the algorithm should continue examining more cut choices,
  False if it should stop and use the cut choices already found.
* **Return type:**
  bool

#### make_base_case_proposed_cut(input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Create a base case proposed cut when no other cuts are possible.

This method creates a special proposed cut for the base case in the Mondrian
algorithm, which occurs when no further partitioning is possible or beneficial.
The base case cut effectively marks the partition as a leaf node in the
partitioning tree.

* **Parameters:**
  * **input_df** (`DataFrame`) – The DataFrame partition that cannot be further partitioned.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from QID column names to generalization trees.
* **Returns:**
  A special ProposedCut object representing the base case, with:
  - A placeholder CutChoice with an empty QID identifier
  - The input_df as both input and the sole element of further_cuts
  - An empty list for output_dfs
* **Return type:**
  [ProposedCut](#project_lighthouse_anonymize.mondrian.tree.ProposedCut)

### Notes

The base case occurs when:
1. No further cuts are possible (e.g., all QIDs have only one unique value)
2. No suitable cut can be found that meets privacy requirements
3. The partition is too small to be further divided

#### propose_cuts(nid: str, input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), stats: Optional[[FunnelStats](#project_lighthouse_anonymize.mondrian.funnel_stats.FunnelStats)])

Generate proposed cuts for a given cut choice and select the best one.

This method evaluates different ways to implement a cut choice (e.g., different
cut points for a numerical QID or different partition strategies for a categorical
QID). It generates multiple candidate cuts, evaluates them, and yields only the
best candidate based on scoring.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be considered for cutting.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from QID column names to generalization trees.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The cut choice being evaluated, specifying which QID to cut on.
  * **stats** (`Optional`[[`FunnelStats`](#project_lighthouse_anonymize.mondrian.funnel_stats.FunnelStats)]) – If provided, tracks statistics about the cut process.
* **Yields:**
  *ProposedCut* – At most one ProposedCut representing the best way to implement the given
  cut_choice. If multiple cuts are possible, only the one with the best
  score according to score_proposed_cut is yielded.

### Notes

The method delegates to propose_cuts_numerical or propose_cuts_categorical
based on whether the QID has a generalization tree, then evaluates and scores
all potential cuts to find the best one.

#### propose_cuts_categorical(nid: str, input_df: DataFrame, cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), gtree: [GTree](#project_lighthouse_anonymize.gtrees.GTree))

Generate proposed cuts for a categorical QID.

This method delegates to the implementation-specific propose_cuts_categorical_impl
method to create partitions based on a categorical quasi-identifier using its
generalization tree.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be considered for cutting.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The cut choice specifying which categorical QID to cut on.
  * **gtree** ([`GTree`](#project_lighthouse_anonymize.gtrees.GTree)) – The generalization tree for this categorical QID.
* **Yields:**
  *List[pd.DataFrame]* – Lists of DataFrames representing the partitions created by each proposed cut,
  for cuts that were deemed valid by the implementation.

### Notes

Unlike numerical QIDs which can have multiple possible cut points,
categorical QIDs typically have one natural partitioning strategy based on
the generalization tree structure. The method yields any valid partition
returned by the implementation’s propose_cuts_categorical_impl method.

#### *abstractmethod* propose_cuts_categorical_impl(nid: str, input_df: DataFrame, cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), gtree: [GTree](#project_lighthouse_anonymize.gtrees.GTree))

Create partitions using a categorical QID’s generalization tree.

This abstract method must be implemented by concrete classes to create partitions
based on a categorical quasi-identifier using its generalization tree. It partitions
the data according to the generalization hierarchy.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be considered for cutting.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The cut choice specifying which categorical QID to cut on.
  * **gtree** ([`GTree`](#project_lighthouse_anonymize.gtrees.GTree)) – The generalization tree for this categorical QID.
* **Returns:**
  If a valid partitioning can be created, returns a list of the partitioned
  DataFrames. If no valid partitioning can be created (e.g., because the
  resulting partitions would not meet privacy requirements), returns None.
* **Return type:**
  List[pd.DataFrame] or None

### Notes

Implementations of this method should:
1. Use the generalization tree structure to create a logical partitioning
2. Validate that the resulting partitions meet the privacy model requirements
3. Return either the list of partitions or None if no valid partitioning is possible

The implementation should be specific to the privacy model being enforced.

#### propose_cuts_numerical(nid: str, input_df: DataFrame, cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice))

Generate proposed cuts for a numerical QID.

This method identifies potential cut points for a numerical quasi-identifier
and creates partitions based on those cut points. It first calls a preparation
method that can be overridden by implementations, then proposes cuts at various
numerical values, and finally processes those cuts using an implementation-specific
method.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be considered for cutting.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The cut choice specifying which numerical QID to cut on.
* **Yields:**
  *List[pd.DataFrame]* – Lists of DataFrames representing the partitions created by each proposed cut,
  for cuts that were deemed valid by the implementation.

### Notes

The method delegates to propose_cuts_numerical_cut_points to identify potential
cut points, and then to propose_cuts_numerical_impl to apply those cuts to create
partitions. It skips any cuts that produce None from the implementation method,
which indicates an invalid cut.

#### propose_cuts_numerical_cut_points(nid: str, input_df: DataFrame, cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice))

Generate potential cut points for a numerical QID.

This method identifies specific numerical values that could be used as cut points
for partitioning the data based on a numerical quasi-identifier. It implements
several strategies for finding cut points depending on the numerical_cut_points_modes
configuration.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be considered for cutting.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The cut choice specifying which numerical QID to cut on.
* **Yields:**
  *float* – Numerical values that could be used as cut points for partitioning the data.

### Notes

The method implements two main strategies for finding cut points:

1. MEDIAN: Uses the median value (or second maximum if median equals maximum)
2. BIN_EDGES: For larger partitions, uses histogram bin edges to find multiple
   potential cut points that reflect the data distribution

The BIN_EDGES approach is only used for larger partitions (based on
complex_numerical_cut_points_size_cutoff) and when the data has enough
unique values to make this approach meaningful.

#### *abstractmethod* propose_cuts_numerical_impl(nid: str, input_df: DataFrame, cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), cut: float, context: Optional[Any])

Create partitions using a numerical cut point.

This abstract method must be implemented by concrete classes to create partitions
based on a numerical cut point for a specific QID. It applies the cut to the data
and creates partitions accordingly.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be considered for cutting.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The cut choice specifying which numerical QID to cut on.
  * **cut** (`float`) – The specific numerical value to use as the cut point.
  * **context** (`Optional`[`Any`]) – Optional context data from propose_cuts_numerical_impl_before.
* **Returns:**
  If the cut is valid and produces acceptable partitions, returns a list of
  the partitioned DataFrames. If the cut is invalid or doesn’t meet the
  implementation’s criteria, returns None.
* **Return type:**
  List[pd.DataFrame] or None

### Notes

Implementations of this method should:
1. Apply the specified cut to partition the data
2. Validate that the resulting partitions meet the privacy model requirements
3. Return either the list of partitions or None if the cut is invalid

The implementation should be specific to the privacy model being enforced.

#### propose_cuts_numerical_impl_before(nid: str, input_df: DataFrame, cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice))

Perform preparation work before proposing numerical cuts.

This method is called once before any calls to propose_cuts_numerical_impl
for a specific cut_choice. It allows implementations to perform setup or
preprocessing that will be used by all proposed numerical cuts.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be considered for cutting.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The cut choice specifying which numerical QID to cut on.
* **Returns:**
  An optional context object that will be passed to each call of
  propose_cuts_numerical_impl. This can contain any data or state
  needed for efficient cut proposal processing.
* **Return type:**
  Any or None

### Notes

Implementations may override this method to do preprocessing work before
proposing numerical cuts. There is no equivalent \_after method because
we cannot easily guarantee it will always be called due to the generator
pattern being employed in implementation.py and core.py.

#### score_proposed_cut(proposed_cut: [ProposedCut](#project_lighthouse_anonymize.mondrian.tree.ProposedCut), input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Score a proposed cut to evaluate its quality. Lower scores are better.

This method calculates a quality score for a proposed cut to determine how well
it preserves data utility while meeting privacy requirements. Scores are used to
select the best cut among multiple possibilities.

* **Parameters:**
  * **proposed_cut** ([`ProposedCut`](#project_lighthouse_anonymize.mondrian.tree.ProposedCut)) – The proposed cut to score.
  * **input_df** (`DataFrame`) – The original DataFrame partition that the cut would be applied to.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  A tuple of two scores:
  - score_1: Primary score based on data utility preservation (lower is better)
  - score_2: Secondary score/tiebreaker based on % records not suppressed (lower is oddly better)
* **Return type:**
  Tuple[float, float]

### Notes

The method performs these steps:
1. Computes a tiebreaker score based on relative partition size
2. Samples the data (if large) to efficiently compute utility metrics
3. Delegates to specific scoring functions for numerical or categorical QIDs
4. Returns the utility score and tiebreaker as a tuple

For two cuts with the same utility score, we prefer to select cuts that will
suppress data earlier in the Mondrian cut tree, as this makes better use of
the suppression budget.

#### score_proposed_cut_categorical(qid: str, gtree: [GTree](#project_lighthouse_anonymize.gtrees.GTree), input_df: DataFrame, output_dfs: list[DataFrame], further_cuts: list[DataFrame])

Score a proposed cut for a categorical QID.

This method calculates a quality score for a proposed cut based on a categorical
quasi-identifier. The score is derived from the standard deviation of the values
before and after the cut, measuring how well the cut preserves data distribution.

* **Parameters:**
  * **qid** (`str`) – The categorical QID column name that the cut is based on.
  * **gtree** ([`GTree`](#project_lighthouse_anonymize.gtrees.GTree)) – The generalization tree for this categorical QID.
  * **input_df** (`DataFrame`) – The original DataFrame partition before the cut.
  * **output_dfs** (`list`[`DataFrame`]) – List of final cut DataFrames resulting from the proposed cut.
  * **further_cuts** (`list`[`DataFrame`]) – List of DataFrames for further partitioning from the proposed cut.
* **Returns:**
  A score in the range [-1.0, 1.0], where lower values indicate better cuts.
  Returns np.nan if the original data has no variance (standard deviation = 0).
* **Return type:**
  float

### Notes

The score is calculated as:
(new_distance / original_distance) - 1.0

Where:
- original_distance is the standard deviation of the QID values in the input DataFrame
- new_distance is the standard deviation across all resulting partitions

This produces a score where:
- Negative values indicate the cut reduces variation within partitions (good)
- Zero indicates no change in variation
- Positive values indicate increased variation within partitions (bad)

#### score_proposed_cut_numerical(qid: str, input_df: DataFrame, output_dfs: list[DataFrame], further_cuts: list[DataFrame])

Score a proposed cut for a numerical QID.

This method calculates a quality score for a proposed cut based on a numerical
quasi-identifier. The score is derived from the standard deviation of the values
before and after the cut, measuring how well the cut preserves data distribution.

* **Parameters:**
  * **qid** (`str`) – The numerical QID column name that the cut is based on.
  * **input_df** (`DataFrame`) – The original DataFrame partition before the cut.
  * **output_dfs** (`list`[`DataFrame`]) – List of final cut DataFrames resulting from the proposed cut.
  * **further_cuts** (`list`[`DataFrame`]) – List of DataFrames for further partitioning from the proposed cut.
* **Returns:**
  A score in the range [-1.0, 1.0], where lower values indicate better cuts.
  Returns np.nan if the original data has no variance (standard deviation = 0).
* **Return type:**
  float

### Notes

The score is calculated as:
(new_distance / original_distance) - 1.0

Where:
- original_distance is the standard deviation of the QID values in the input DataFrame
- new_distance is the standard deviation across all resulting partitions

This produces a score where:
- Negative values indicate the cut reduces variation within partitions (good)
- Zero indicates no change in variation
- Positive values indicate increased variation within partitions (bad)

For numerical QIDs, the standard deviation is calculated directly on the numeric values,
unlike categorical QIDs which require special handling.

#### setup(input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], exclude_qids: list[str])

Set up the implementation for running the Core Mondrian algorithm.

This method performs initial setup for the anonymization process, including
validating and preparing each QID for processing. It determines how to handle
numerical versus categorical QIDs and calculates thresholds for optimization
decisions during the anonymization process.

* **Parameters:**
  * **input_df** (`DataFrame`) – The input DataFrame to be anonymized.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names in the input DataFrame.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to their generalization trees.
    QIDs without entries in this dictionary are treated as numerical.
  * **exclude_qids** (`list`[`str`]) – QIDs to exclude from computing overall data quality metric minimum scores.

### Notes

Implementations may override this method to add columns to input_df to
optimize processing, but they are responsible for removing these columns
by also overriding the generalize_and_suppress method.

Implementations should *not* save gtrees as instance attributes. The gtrees
will be provided by core.py during processing in a manner that minimizes
pickling overhead when parallel processing is enabled.

#### setup_categorical_qid(input_df: DataFrame, qid: str, gtree: [GTree](#project_lighthouse_anonymize.gtrees.GTree))

Set up a categorical QID for Core Mondrian anonymization.

This method validates and prepares a categorical quasi-identifier column for
processing. It ensures the column has a supported data type, validates that
all values in the column are represented in the generalization tree as leaf nodes,
and prepares the generalization tree for efficient processing.

* **Parameters:**
  * **input_df** (`DataFrame`) – The input DataFrame containing the data to be anonymized.
  * **qid** (`str`) – The column name of the categorical quasi-identifier.
  * **gtree** ([`GTree`](#project_lighthouse_anonymize.gtrees.GTree)) – The generalization tree for this categorical QID.
* **Raises:**
  **ValueError** – If the column data type is not supported or if any value in the column
      is not represented as a leaf node in the generalization tree.

### Notes

Implementations may override this method to add columns to input_df to
optimize processing, but they are responsible for removing these columns
by also overriding the generalize_and_suppress method.

Implementations should *not* save gtree as an instance attribute. The gtrees
will be provided by core.py during processing in a manner that minimizes
pickling overhead when parallel processing is enabled.

#### setup_numerical_qid(input_df: DataFrame, qid: str)

Set up a numerical QID for Core Mondrian anonymization.

This method validates and prepares a numerical quasi-identifier column for
processing. It ensures the column has a supported numeric data type and performs
any necessary preparations for anonymization.

* **Parameters:**
  * **input_df** (`DataFrame`) – The input DataFrame containing the data to be anonymized.
  * **qid** (`str`) – The column name of the numerical quasi-identifier.
* **Raises:**
  **AssertionError** – If the column data type is not a supported numerical type.

### Notes

Implementations may override this method to add columns to input_df to
optimize processing, but they are responsible for removing these columns
by also overriding the generalize_and_suppress method.

Unlike categorical QIDs, numerical QIDs do not require a generalization tree.

#### validate(input_df: DataFrame, qids: list[str])

Validate if a DataFrame meets the technical privacy model requirements.

This method checks whether a DataFrame satisfies the privacy requirements
of the technical model being implemented (e.g., k-anonymity, u-anonymity).
Concrete implementation classes must override this method.

* **Parameters:**
  * **input_df** (`DataFrame`) – The DataFrame to validate against the privacy model.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
* **Returns:**
  True if the DataFrame meets the technical privacy model requirements,
  False otherwise.
* **Return type:**
  bool

### Notes

The base implementation always returns True, but concrete implementations
should override this method to implement the specific checks required by
their privacy model.

### *class* project_lighthouse_anonymize.mondrian.implementation.NumericalCutPointsMode(\*values)

Bases: `Enum`

#### BIN_EDGES *= 2*

#### MEDIAN *= 1*

### K-Anonymity

Core Mondrian Implementation for k-anonymity.

This module implements the Core Mondrian algorithm for k-anonymity [[Sweeney2002]](#sweeney2002), a privacy
protection model that ensures each record in a dataset is indistinguishable from at least k-1
other records based on quasi-identifier values.

The implementation extends the Revised Information Loss Metric (RILM) implementation
with k-anonymity-specific logic for:
- Determining when cuts are possible while maintaining k-anonymity
- Validating partitions against the k-anonymity property
- Implementing appropriate cut strategies for both numerical and categorical QIDs

K-anonymity is achieved by ensuring that, for each partition of data, there are at least
k records with the same quasi-identifier values. The algorithm uses Mondrian
multidimensional partitioning [[LeFevreMondrian]](#lefevremondrian) to recursively partition the data until
further partitioning would violate this property.

### References

### *class* project_lighthouse_anonymize.mondrian.k_anonymity.Implementation_KAnonymity(logger: Logger, k: int, cut_choice_score_epsilon: Optional[float], cut_score_epsilon_partition_size_cutoff: float, numerical_cut_points_modes: tuple[[NumericalCutPointsMode](#project_lighthouse_anonymize.mondrian.implementation.NumericalCutPointsMode), ...], dq_metric_to_minimum_dq: dict[str, float], dynamic_breakout_rilm_multiplier: Optional[float])

Bases: [`Implementation_RILM`](#project_lighthouse_anonymize.mondrian.rilm.Implementation_RILM)

Implementation of Core Mondrian algorithm for k-anonymity.

This class extends the Revised Information Loss Metric (RILM) implementation
to specifically enforce k-anonymity privacy guarantees. It ensures that
each partition in the anonymized dataset contains at least k records with the
same quasi-identifier (QID) values.

K-anonymity is achieved by:
1. Only allowing cuts that maintain the k-anonymity property
2. Validating that final partitions have at least k records
3. Implementing partition strategies that respect the minimum k threshold

The implementation optimizes for data utility while maintaining the k-anonymity
privacy guarantee by using the RILM scoring mechanism from the parent class
to choose cuts that minimize information loss.

#### are_cuts_possible(input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Determine if further cuts are possible while maintaining k-anonymity.

This method checks whether further partitioning of the data could potentially
yield valid partitions that satisfy k-anonymity. For k-anonymity, this means
checking if the partition size is greater than k (the minimum requirement for
a valid partition).

* **Parameters:**
  * **input_df** (`DataFrame`) – The DataFrame partition to evaluate.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  True if further cuts are possible while maintaining k-anonymity,
  False otherwise.
* **Return type:**
  bool

### Notes

This is a simple size check - if the partition has more than k records,
then further cuts might be possible. The actual viability of specific
cuts is evaluated elsewhere in the algorithm.

#### could_be_a_final_cut(partition_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Check if a partition could be a valid final cut under k-anonymity.

This method determines whether a partition could potentially satisfy
the k-anonymity requirement after generalization. For k-anonymity, this
simply requires checking if the partition has at least k records.

* **Parameters:**
  * **partition_df** (`DataFrame`) – The DataFrame partition to evaluate.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  True if the partition could satisfy k-anonymity after generalization,
  False otherwise.
* **Return type:**
  bool

### Notes

This method performs a simple size check - a partition can only satisfy
k-anonymity if it has at least k records. This is a basic requirement
that must be met before generalization or suppression is attempted.

#### is_a_further_cut(partition_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Check if a partition can be further cut while maintaining k-anonymity.

This method determines whether a specific partition could be cut further
while still satisfying k-anonymity. It applies a stricter requirement than
just checking if the partition could be a valid final cut - it checks if
the partition is large enough to be split into at least two valid partitions.

* **Parameters:**
  * **partition_df** (`DataFrame`) – The DataFrame partition to evaluate.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from categorical QID column names to generalization trees.
* **Returns:**
  True if the partition can be further cut while maintaining k-anonymity,
  False otherwise.
* **Return type:**
  bool

### Notes

The method requires the partition to have at least 2\*k records to ensure
that it could potentially be split into at least two partitions, each with
at least k records. This is a conservative approach that ensures there are
enough records to make a meaningful cut.

#### propose_cuts_categorical_impl(nid: str, input_df: DataFrame, cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), gtree: [GTree](#project_lighthouse_anonymize.gtrees.GTree))

Implement categorical cuts for k-anonymity using a generalization tree.

This method creates partitions based on a categorical QID using its generalization
tree structure. It finds the lowest common ancestor node in the tree that contains
all unique values in the partition, then creates child partitions based on the
children of that node.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be cut.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The cut choice specifying which categorical QID to cut on.
  * **gtree** ([`GTree`](#project_lighthouse_anonymize.gtrees.GTree)) – The generalization tree for this categorical QID.
* **Returns:**
  If the lowest common ancestor node has children, returns a list of DataFrames
  with one DataFrame per child node, each containing records whose QID values
  are descendants of that child. If the node has no children (is a leaf),
  returns a list containing just the input DataFrame.
* **Return type:**
  List[pd.DataFrame] or None

### Notes

This implementation leverages the hierarchical structure of the generalization tree
to naturally partition the data according to the taxonomy.

#### propose_cuts_numerical_impl(nid: str, input_df: DataFrame, cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), cut: float, context: Optional[Any])

Implement numerical cuts for k-anonymity.

This method creates partitions based on a numerical cut point for a specific QID.
For k-anonymity, this simply divides the data into two partitions: records with
values less than or equal to the cut point, and records with values greater than it.

* **Parameters:**
  * **nid** (`str`) – Node identifier for logging purposes.
  * **input_df** (`DataFrame`) – The DataFrame partition to be cut.
  * **cut_choice** ([`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)) – The cut choice specifying which numerical QID to cut on.
  * **cut** (`float`) – The numerical value to use as the cut point.
  * **context** (`Optional`[`Any`]) – Optional context data from propose_cuts_numerical_impl_before.
* **Returns:**
  A list containing two DataFrames:
  - The first with records where QID value <= cut
  - The second with records where QID value > cut
* **Return type:**
  List[pd.DataFrame]

### Notes

This implementation performs a simple binary split on the numerical QID.

#### validate(input_df: DataFrame, qids: list[str])

Validate whether a DataFrame satisfies k-anonymity.

This method checks if the given DataFrame meets the k-anonymity requirement,
which requires that each combination of quasi-identifier values appears at
least k times in the dataset.

* **Parameters:**
  * **input_df** (`DataFrame`) – The DataFrame to validate against the k-anonymity requirement.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
* **Returns:**
  True if the DataFrame is k-anonymous (all equivalence classes have at least
  k records), False otherwise. Returns True for empty DataFrames.
* **Return type:**
  bool

### Notes

The method uses the calculate_p_k function from the validate module to determine
the actual k value achieved in the DataFrame. This function groups records by
their QID values and finds the size of the smallest group, which represents
the achieved k value.

### Original

Implementation of the Original Mondrian algorithm for k-anonymity.

IMPORTANT: This implementation is intended for research and development purposes only.
: For production use cases, please use Core Mondrian from the mondrian/ module.

This implementation differs from the algorithm described in MONDRIAN.md in the following key ways:

1. **Processing Strategy (Iterative vs. Recursive)**: This implementation uses an iterative,
   queue-based approach to manage partitions, which is functionally identical to the recursive
   partitioning strategy detailed in MONDRIAN.md. The iterative approach was chosen to avoid
   Python’s recursion depth limitations, making the implementation more robust for large datasets
   and preventing potential stack overflow errors.
2. **Quasi-Identifier (QID) Support (Numerical Only)**: This implementation exclusively
   supports numerical QIDs. MONDRIAN.md, on the other hand, describes handling for
   both numerical and categorical QIDs, including specific generalization techniques
   (e.g., using value generalization hierarchies or taxonomies) for categorical attributes.
   Attempting to use categorical QIDs with this implementation will result in a ValueError.
3. **Generalization Method for Numerical QIDs (Microaggregation vs. Range)**: For numerical
   QIDs, values within a final partition are generalized by replacing them with their
   arithmetic mean (a form of microaggregation). In contrast, MONDRIAN.md specifies
   generalizing numerical QIDs to the [min, max] range of values observed within
   that partition.
4. **Input Data Pre-condition (No NaN Values in QIDs)**: This implementation strictly
   requires that QID columns in the input DataFrame contain no NaN (Not a Number) values.
   The algorithm described in MONDRIAN.md does not explicitly detail procedures for
   handling missing or NaN values, often assuming pre-cleaned data. Processing data
   containing NaNs in QID columns with this implementation will likely lead to errors
   during numerical calculations or data processing steps.

Standard Mondrian principles that this implementation *does* follow include:

- **Dimension Selection**: Choosing the dimension (QID) with the widest normalized range for splitting.
- **Split Point**: Splitting partitions at the median value of the selected dimension.

API:

```default
class OriginalMondrian:
    __init__(self, logger: logging.Logger, k: int)
    anonymize(self, input_df: pd.DataFrame, qids: List[str]) -> pd.DataFrame
    validate(self, df: pd.DataFrame, qids: List[str]) -> bool
```

Integration:

- Use through the k_anonymize wrapper function with use_original_mondrian=True

### *class* project_lighthouse_anonymize.mondrian.original.OriginalMondrian(logger: Logger, k: int)

Bases: `object`

Implements the original Mondrian algorithm for multidimensional k-anonymity (numerical QIDs only).

#### anonymize(input_df: DataFrame, qids: list[str], \*args: object, \*\*kwargs: object)

Anonymize the input dataframe using the Mondrian algorithm on the specified QIDs.
Only numerical QIDs are supported.

Additional parameters are ignored to maintain compatibility with CoreMondrian interface.

* **Parameters:**
  * **input_df** (`DataFrame`) – The input data to anonymize.
  * **qids** (`list`[`str`]) – The columns to use as quasi-identifiers (must be numerical).
  * **\*args** (`object`) – Additional arguments are ignored (for compatibility with CoreMondrian)
  * **\*\*kwargs** (`object`) – Additional arguments are ignored (for compatibility with CoreMondrian)
* **Returns:**
  The k-anonymized, generalized dataframe (same columns as input).
  In each final group, QID values are replaced with the average value of that QI.
* **Return type:**
  pd.DataFrame

#### validate(df: DataFrame, qids: list[str])

Validate that the dataframe satisfies k-anonymity with respect to given QID columns.

* **Returns:**
  True if the dataframe satisfies k-anonymity, False otherwise
* **Return type:**
  bool

### RILM

Shared logic for Mondrian Implementations that utilize RILM for scoring cut choices and dynamic breakout.

This module encapsulates a balanced framework for scoring partitioning decisions across
both categorical and numerical attributes, based on RILM. It does so by:

1. Creating appropriate domains for numerical attributes using percentile-based boundaries
2. Using specialized approaches for categorical and numerical attributes for RILM calculation
3. Supporting dynamic breakout strategies that optimize the partitioning process

The RILM implementation serves as a base for specific privacy models like k-anonymity
and u-anonymity, providing shared scoring logic for data utility based decisions.

### project_lighthouse_anonymize.mondrian.rilm.DEFAULT_NUMERICAL_RILM_DOMAIN_EPSILONS *: tuple[float, ...]* *= (10.0, 1.0, 0.1, 0.01, 0.001, 0.0)*

Default epsilon values used for creating NumericalRILM_Domain instances.

These values define the percentiles (0+epsilon and 100-epsilon) to establish
numerical domain boundaries. A list of domains is created using these epsilons,
allowing the selection of a domain that best fits a sub-partition’s data range
while mitigating the influence of extreme outliers. The value 0.0 corresponds
to using the true 0th and 100th percentiles (i.e., min/max of the initial data).

### *class* project_lighthouse_anonymize.mondrian.rilm.Implementation_RILM(logger: Logger, cut_choice_score_epsilon: Optional[float], cut_score_epsilon_partition_size_cutoff: float, numerical_cut_points_modes: tuple[[NumericalCutPointsMode](#project_lighthouse_anonymize.mondrian.implementation.NumericalCutPointsMode), ...], dq_metric_to_minimum_dq: dict[str, float], dynamic_breakout_rilm_multiplier: Optional[float], numerical_rilm_domain_epsilons: tuple[float, ...] = (10.0, 1.0, 0.1, 0.01, 0.001, 0.0))

Bases: [`Implementation_Base`](#project_lighthouse_anonymize.mondrian.implementation.Implementation_Base)

Mondrian implementation that uses RILM (Revised Information Loss Metric) for scoring.

This implementation creates appropriate domains for numerical
variables to balance information loss. The key features:

1. For numerical variables: Creates domains based on percentile ranges to handle
   fat-tailed distributions effectively
2. Specialized approaches: Uses dedicated methods for calculating RILM scores
   for numerical and categorical variables
3. Dynamic breakout: Optionally supports dynamic breakout strategies that allow
   early termination of the partitioning process based on RILM score calculations
4. Data quality metrics: Supports configurable minimum thresholds for various
   data quality metrics to guide the anonymization process

Note: We experimented with extending the domain-based approach to categoricals
(using a unified RILM_Domain for both numerical and categorical variables). While
this produced more balanced quality scores between variable types, it led to
significant differences in anonymization results when comparing mixed datasets
(e.g., 3 complex categoricals + 2 heavy-tailed numericals) versus separate
anonymization calls for each type. The current implementation strikes a better
balance for practical applications.

This approach helps achieve good information loss metrics for both numerical
and categorical variables, improving overall anonymization quality.
It serves as a foundation for specific privacy models like k-anonymity and
u-anonymity with enhanced utility preservation.

Attributes:
: dq_metric_to_minimum_dq (Dict[str, float]): Mapping of data quality metric
  : names to their minimum acceptable values, used for dynamic breakout.
  <br/>
  dynamic_breakout_rilm_multiplier (Optional[float]): Multiplier used to
  : calculate dynamic breakout RILM score thresholds. If None, dynamic
    breakout is disabled.
  <br/>
  numerical_rilm_domains (Dict[str, List[NumericalRILM_Domain]]): Stores
  : pre-calculated RILM domains for each numerical QID, generated during setup.
  <br/>
  numerical_rilm_domain_epsilons (Tuple[float, …]): Epsilon values used
  : to create varied NumericalRILM_Domain instances for numerical QIDs.
  <br/>
  qid_to_breakout_score (Optional[Dict[str, float]]): Pre-calculated RILM
  : score thresholds per QID for dynamic breakout. If a cut’s score
    exceeds its QID’s threshold, it may be skipped.

#### cut_choices(nid: str, input_df: DataFrame, gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], qids_to_consider: list[str])

Generates and scores potential cut choices for the current partition using RILM.

For each quasi-identifier in qids_to_consider, this method calculates
the Revised Information Loss Metric (RILM) score for the current data
in input_df (representing a partition).

- For numerical QIDs: It determines the current range (min, max) of the data.
  It then selects the smallest pre-calculated NumericalRILM_Domain
  (from self.numerical_rilm_domains) that encompasses this range.
  The RILM score is computed based on this domain and the current range.
  A NumericalRILM_CutChoice object is created.
- For categorical QIDs: It determines the current generalized value using
  self.cut_choices_\_categorical_impl and computes RILM using the GTree.
  A CutChoice object is created.

All generated cut choices are then sorted by their RILM score (lower is better).

If dynamic breakout is enabled (i.e., self.qid_to_breakout_score is not None),
the sorted cut choices are further filtered. Each CutChoice’s score is
compared against the breakout threshold of that cut choice’s QID.

Args:
: nid: Node identifier, primarily used for logging purposes.
  input_df: The pandas DataFrame representing the data within the current partition.
  gtrees: A dictionary mapping categorical QID names to their GTree objects.
  qids_to_consider: A list of QID names to evaluate for potential cuts.

Yields:
: CutChoice (or NumericalRILM_CutChoice): Potential cut choices, ordered by
  their RILM score, and filtered by dynamic breakout if enabled.

#### cut_choices_\_categorical_impl(categorical_values: Series, gtree: [GTree](#project_lighthouse_anonymize.gtrees.GTree))

Determines the generalized categorical value for a set of input values.

Given a pandas Series of categorical values (typically representing the
unique values for a QID within a specific data partition) and
its corresponding generalization hierarchy (GTree), this method finds
the lowest (i.e., most specific) node in the GTree that serves as an
ancestor to all unique values present in the input series.

* **Parameters:**
  * **categorical_values** (`Series`) – from the current partition for a specific QID.
  * **gtree** ([`GTree`](#project_lighthouse_anonymize.gtrees.GTree))
* **Returns:**
  The string representation of the generalized value from the GTree that
  covers all unique input categorical_values.
* **Return type:**
  str

#### numerical_rilm_domains *: dict[str, list[[NumericalRILM_Domain](#project_lighthouse_anonymize.mondrian.rilm.NumericalRILM_Domain)]]*

#### qid_to_breakout_score *: Optional[dict[str, float]]*

#### setup(input_df: DataFrame, qids: list[str], gtrees: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], exclude_qids: list[str])

Initializes RILM-specific settings and prepares for the anonymization process.

This method clears any existing numerical RILM domains. If dynamic
breakout is enabled (i.e., self.dynamic_breakout_rilm_multiplier is set),
it calculates the qid_to_breakout_score thresholds. These thresholds are
derived from self.dq_metric_to_minimum_dq and the multiplier. QIDs
listed in exclude_qids use specific rilm_\_<qid> entries from
dq_metric_to_minimum_dq if available; otherwise, general categorical or
numerical minimums are used.

It then calls the parent class’s setup method to complete
the general setup, which in turn calls self.setup_numerical_qid
for each numerical QID to populate self.numerical_rilm_domains.

* **Parameters:**
  * **input_df** (`DataFrame`) – The input DataFrame to be anonymized.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names.
  * **gtrees** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Dictionary mapping categorical QID names to their GTree hierarchies.
  * **exclude_qids** (`list`[`str`]) – List of QIDs that should use specific RILM threshold
    configurations (e.g., rilm_\_<qid>) from
    dq_metric_to_minimum_dq for dynamic breakout. Other
    QIDs will use general categorical/numerical minimums.

#### setup_numerical_qid(input_df: DataFrame, qid: str)

Sets up RILM domains for a given numerical quasi-identifier.

For the specified numerical QID, this method extracts its non-null values
from the input_df. It then computes a list of NumericalRILM_Domain
objects, where each domain is created with a different epsilon value from
self.numerical_rilm_domain_epsilons. This allows for different
percentile-based boundaries to be considered for RILM calculations.
These domains are stored in self.numerical_rilm_domains[qid], sorted by
epsilon in descending order.

Finally, it calls the parent class’s setup_numerical_qid method.

* **Parameters:**
  * **input_df** (`DataFrame`)
  * **qid** (`str`)

### *class* project_lighthouse_anonymize.mondrian.rilm.NumericalRILM_CutChoice(qid: str, score: float, cut_size: float, numerical_rilm_domain: [NumericalRILM_Domain](#project_lighthouse_anonymize.mondrian.rilm.NumericalRILM_Domain))

Bases: [`CutChoice`](#project_lighthouse_anonymize.mondrian.tree.CutChoice)

Extended cut choice class for numerical RILM-based Mondrian implementations.

This class extends the base CutChoice by adding RILM-specific attributes
related to the size of numerical cuts relative to their domains. These additional
attributes help in evaluating and optimizing the data quality impact
of different cut choices within the RILM framework.

Attributes:
: cut_size: The size of this cut in the attribute’s domain
  numerical_rilm_domain: Reference to the domain for this attribute
  Plus inherited attributes from CutChoice (qid, score, is_categorical)

### *class* project_lighthouse_anonymize.mondrian.rilm.NumericalRILM_Domain(numerical_values: list[float], epsilon: float)

Bases: `object`

Represents a domain for numerical RILM (Revised Information Loss Metric) calculation.

This class creates domains using percentiles from a distribution of numerical values.
By using percentile-based domains, we can effectively handle fat-tailed distributions
in numerical data (e.g., Pareto).

The domains provide appropriate boundaries for evaluating data quality
of numerical attributes. This approach helps normalize the assessment of
information loss, ensuring the anonymization process makes appropriate
tradeoffs.

Attributes:
: start_percentile: Lower percentile boundary (epsilon away from 0)
  end_percentile: Upper percentile boundary (epsilon away from 100)
  start_value: Actual value at the lower percentile boundary
  end_value: Actual value at the upper percentile boundary
  domain_size: Range of the domain (end_value - start_value)

#### contains_range(minimum: float, maximum: float)

Fast boundary check using precomputed ULP bounds.

### Tree

Tree and related classes for the Mondrian algorithm.

This module implements the tree data structure used by the Core Mondrian algorithm.
The tree represents the hierarchical partitioning of data based on quasi-identifiers (QIDs).

The key classes are:
- CutChoice: Represents a selected attribute and score for partitioning
- ProposedCut: Describes a potential partition with its input and output data
- MondrianTree: The main tree structure tracking partitioning decisions
- Various NodeData classes: Store data and metadata at different tree nodes

### *class* project_lighthouse_anonymize.mondrian.tree.CutChoice(qid: str, score: float, is_categorical: bool)

Bases: `object`

Represents a chosen quasi-identifier (QID) attribute for partitioning data.

This class stores information about which attribute was selected for a cut,
its numerical score (representing the cut’s quality), and whether the attribute
is categorical or numerical.

### *class* project_lighthouse_anonymize.mondrian.tree.MondrianTree(deterministic_identifiers: bool = False)

Bases: `Tree`

Tree tracking the Mondrian algorithm state.

This class extends treelib.Tree to represent the hierarchical partitioning
structure created by the Mondrian algorithm. It tracks the partitioning process
from the initial data through a series of cuts to the final anonymized partitions.

Each Node’s data object is a subclass of NodeDataBase, with different node types
representing different stages of processing:
- Node_DeferredCutData_\_PartitionRoot: Initial partitions by NaN values
- Node_DeferredCutData: Data awaiting further processing
- Node_Cut: Internal nodes where cuts were made
- Node_FinalCutData: Leaf nodes with fully anonymized data

#### candidate_solution(qids: list[str], all_work_should_be_done: bool, track_cuts: bool, node_identifier_col: Optional[str])

Extract the final anonymized data from the Mondrian tree.

This method traverses the tree, collects all Node_FinalCutData leaf nodes
(which contain the fully anonymized data partitions), and combines them
into a single dataframe that represents the complete anonymized dataset.

When track_cuts is True, the method also adds metadata columns showing how
many cuts were made on each quasi-identifier to reach each partition.

* **Parameters:**
  * **qids** (`list`[`str`])
  * **all_work_should_be_done** (`bool`) – and fail with an assertion error if not
  * **track_cuts** (`bool`) – in the format “{qid}_cuts”
  * **node_identifier_col** (`Optional`[`str`]) – the node identifier from which each row came
* **Returns:**
  A pandas DataFrame containing the complete anonymized dataset
* **Return type:**
  pd.DataFrame
* **Raises:**
  **AssertionError** – If all_work_should_be_done is True and there is still
      deferred work remaining in the tree

#### create_node(parent: Optional[Node], data: [NodeDataBase](#project_lighthouse_anonymize.mondrian.tree.NodeDataBase))

Create a Node in this MondrianTree and return it.

Args:
: parent: The parent node, or None if creating the root node
  data: The node data object (a subclass of NodeDataBase)

Returns:
: The newly created Node object

Notes:
: After creation, if data is a Node_Cut, its dataframe is cleared to reduce
  memory usage since it’s only needed for node ID generation.

#### generate_node_id(parent: Optional[Node], data: [NodeDataBase](#project_lighthouse_anonymize.mondrian.tree.NodeDataBase))

Generate an identifier for a new MondrianTree.Node.

Args:
: parent: The parent node, or None if creating the root node
  data: The node data object (a subclass of NodeDataBase)

Returns:
: A string identifier for the node, either deterministic (based on content hash)
  or non-deterministic (based on process ID and UUID)

#### is_deferred_cut_non_empty(nid: str)

Check if a node is a deferred work node and has a non-empty dataframe.

This method checks both that a node is marked for deferred processing
and that it contains actual data to process (non-empty dataframe).

Args:
: nid: Node identifier to check

Returns:
: True if the node is a deferred cut node with a non-empty dataframe,
  False otherwise

#### is_deferred_work_definitely_remaining(nid: str)

Check if a node definitely has deferred work remaining to be processed.

This method identifies nodes that contain data waiting to be processed by the
Core Mondrian algorithm. A node has deferred work if it’s a DeferredCutData node
and has no children (indicating it hasn’t been partitioned yet).

Args:
: nid: Node identifier to check

Returns:
: True if the node definitely has deferred work, False otherwise

Notes:
: This is a conservative check - it may return False even when there is
  still some work remaining, but will never return True when no work remains.

#### pprint()

Return a pretty-printed string representation of the tree.

This is a customized version of Tree.show() that captures the output into
a string instead of printing it directly. This is especially useful for
logging the tree structure or for debugging purposes.

Returns:
: A string containing the tree visualization with all nodes and their data

#### stitch_in_subtree(nid: str, sub_tree: [MondrianTree](#project_lighthouse_anonymize.mondrian.tree.MondrianTree))

Integrate a subtree into the main tree and track work remaining.

This is the main method for integrating results from the Core Mondrian algorithm
into the tree. It attaches a subtree to the specified node, tracks any remaining
deferred work, updates suppression counts throughout the ancestry chain, and
cleans up intermediate dataframes to reduce memory usage.

Args:
: nid: Node identifier whose node should be parent to the sub-tree
  sub_tree: The MondrianTree to stitch in

Returns:
: A tuple containing:
  1. A deque of nodes within the subtree that have deferred work remaining
  2. Total records suppressed in this subtree (a lower bound if deferred work remains)

#### stitch_in_subtree_recursive(nid: str, sub_tree: [MondrianTree](#project_lighthouse_anonymize.mondrian.tree.MondrianTree))

Integrate a subtree into the main tree with optimized performance.

This method pastes a subtree and calculates the total suppression count, but
without tracking deferred work or updating ancestor node suppression counts.
It’s an optimized version used specifically for recursive calls from make_cut
to avoid expensive tracking operations when building the tree.

Args:
: nid: Node identifier whose node should be parent to the sub-tree
  sub_tree: The MondrianTree to stitch in

Returns:
: Total records suppressed in this sub-tree

### *class* project_lighthouse_anonymize.mondrian.tree.NodeDataBase

Bases: `object`

Base class for all node data objects in the Mondrian tree.

This abstract base class provides common functionality shared by all node
types in the tree, including statistics tracking and string representation.
All concrete node classes should inherit from this class.

#### attach_stats(stats: [FunnelStats](#project_lighthouse_anonymize.mondrian.funnel_stats.FunnelStats))

Attach funnel statistics to this node.

Args:
: stats: The funnel statistics to attach

Raises:
: AssertionError: If statistics are already attached to this node

#### get_stats()

Get funnel statistics attached to this node.

Returns:
: The attached funnel statistics or None if no statistics are attached

#### to_str(base_repr: str)

Create a string representation of the node, optionally including statistics.

Args:
: base_repr: The base string representation without statistics

Returns:
: String representation with statistics appended if available

### *class* project_lighthouse_anonymize.mondrian.tree.Node_Cut(cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), df: DataFrame, max_suppression_n: int, suppression_n: int)

Bases: [`NodeDataBase`](#project_lighthouse_anonymize.mondrian.tree.NodeDataBase)

Data associated with a Tree.Node that represents a Mondrian cut.

This class represents an internal node in the Mondrian tree where a specific
attribute (quasi-identifier) was chosen to partition the data. It tracks
the cut choice, original data, and suppression statistics.

### *class* project_lighthouse_anonymize.mondrian.tree.Node_DeferredCutData(df: DataFrame, max_suppression_n: int)

Bases: [`NodeDataBase`](#project_lighthouse_anonymize.mondrian.tree.NodeDataBase)

Data associated with a Tree.Node that represents data to be processed.

This class represents data that needs further partitioning.
It tracks the dataframe waiting to be processed and suppression constraints.
These nodes are typically expanded further as the algorithm progresses.

### *class* project_lighthouse_anonymize.mondrian.tree.Node_DeferredCutData_\_PartitionRoot(df: DataFrame, max_suppression_n: int)

Bases: [`Node_DeferredCutData`](#project_lighthouse_anonymize.mondrian.tree.Node_DeferredCutData)

Data associated with a Tree.Node that represents data to be processed.

This is a special case of Node_DeferredCutData which represents one of the original
input data partitions on QID nan values. These nodes are created during the initial
partitioning of data with missing QID values. See core.py’s use of nan_generator
for more context on how these partition roots are created.

### *class* project_lighthouse_anonymize.mondrian.tree.Node_FinalCutData(df: DataFrame)

Bases: [`NodeDataBase`](#project_lighthouse_anonymize.mondrian.tree.NodeDataBase)

Data associated with a Tree.Node that represents processed data.

This class represents a leaf node in the Mondrian tree where data has been
fully processed (generalized and suppressed as needed). These nodes contain
the final anonymized data partitions.

### *class* project_lighthouse_anonymize.mondrian.tree.ProposedCut(cut_choice: [CutChoice](#project_lighthouse_anonymize.mondrian.tree.CutChoice), input_df: DataFrame, output_dfs: list[DataFrame], further_cuts: list[DataFrame])

Bases: `object`

Represents a potential data partitioning based on a specific CutChoice.

This class contains the input dataframe, resulting output dataframes after
the cut, and dataframes requiring further cuts to meet anonymity constraints.

## P-Sensitize

Functions for making a dataset p-sensitive k-anonymous.

This module provides tools to transform a k-anonymous dataset into one that
also satisfies p-sensitive k-anonymity. P-sensitive k-anonymity extends
traditional k-anonymity by ensuring that within each equivalence class,
there are at least p different values for the sensitive attribute.

The implementation assumes the input dataset is already k-anonymous and
focuses on adding the p-sensitivity property through controlled data
modification techniques that preserve privacy while minimizing information loss.

### project_lighthouse_anonymize.p_sensitize.p_sensitize(logger: Any, input_df: DataFrame, qids: list[str], sens_attr_col: str, target_p: int, target_k: int, sens_attr_value_to_prob: dict[str, float], seed: Optional[int] = None)

Transform a k-anonymous dataset into a p-sensitive k-anonymous dataset.

This function modifies a k-anonymous dataset to ensure each equivalence class
contains at least p distinct values for the sensitive attribute, creating
a p-sensitive k-anonymous dataset. It achieves this through controlled
perturbation of sensitive attribute values.

* **Parameters:**
  * **logger** (`Any`) – Logger for recording operation information and warnings.
  * **input_df** (`DataFrame`) – Input dataframe to be p-sensitized. Must already be k-anonymous.
  * **qids** (`list`[`str`]) – List of quasi-identifier column names. May be empty if there are no
    quasi-identifiers.
  * **sens_attr_col** (`str`) – Column name of the sensitive attribute. Currently only a single
    sensitive attribute is supported.
  * **target_p** (`int`) – The minimum number of distinct sensitive attribute values required
    in each equivalence class.
  * **target_k** (`int`) – The minimum number of records required in each equivalence class.
    Must be >= target_p.
  * **sens_attr_value_to_prob** (`dict`[`str`, `float`]) – Dictionary mapping allowable sensitive attribute values to their
    selection probabilities during perturbation.
  * **seed** (`Optional`[`int`]) – Random seed for deterministic perturbation.
* **Returns:**
  A tuple containing:
  1. A p-sensitive k-anonymous version of the input dataframe
  2. The number of records that were perturbated
* **Return type:**
  Tuple[pd.DataFrame, int]
* **Raises:**
  **ValueError** – If input requirements are not met (e.g., empty dataframe, invalid column
      names, target_k < target_p, etc.)

### Notes

This is an internal implementation function. For external use, please use
project_lighthouse_anonymize.wrappers.p_sensitize instead.

The function first checks if the dataset is already p-sensitive k-anonymous,
returning early if so. If not, it processes each equivalence class to ensure
it has at least p distinct sensitive values by replacing some values with
alternatives from the sens_attr_value_to_prob dictionary.

## Pandas Utilities

Pandas utility functions.

We call this pandas_utils instead of pandas to avoid mistakes in import statements.

### project_lighthouse_anonymize.pandas_utils.get_temp_col(input_df: DataFrame, col_prefix: str = 'id_col_', random_seed: int = 42, max_attempts: int = 10000)

Get a unique temporary column name not in the given dataframe.

* **Parameters:**
  * **input_df** (`DataFrame`) – DataFrame to check for column name conflicts.
  * **col_prefix** (`str`) – Prefix for column name, defaults to `id_col_`.
  * **random_seed** (`int`) – Random seed for reproducible column names, defaults to 42.
  * **max_attempts** (`int`) – Maximum number of attempts to find a unique name, defaults to 10,000.
* **Returns:**
  Unique column name not present in input_df.
* **Return type:**
  str
* **Raises:**
  **RuntimeError** – If unable to generate a unique column name after max_attempts.

### project_lighthouse_anonymize.pandas_utils.hash_df(df: DataFrame)

Generate a deterministic hash value for a DataFrame.

This approach using SHA256 is deterministic across Python runs, unlike hash()
which uses random seeding for security purposes.

* **Parameters:**
  **df** (`DataFrame`) – DataFrame to hash
* **Returns:**
  Deterministic hash value for the DataFrame
* **Return type:**
  int

### project_lighthouse_anonymize.pandas_utils.make_temp_id_col(input_df: DataFrame)

Insert a temporary column with row numbers (0-indexed) to the dataframe.

* **Parameters:**
  **input_df** (`DataFrame`) – DataFrame to modify in-place.
* **Returns:**
  Name of the inserted column.
* **Return type:**
  str

## Utilities

Shared utility functions for anonymization and data processing.

This module provides utility functions that support the core anonymization
functionality in Project Lighthouse. It includes functions for:

- Statistical calculations (standard deviation, min/max, etc.)
- Record manipulation (generalization, suppression)
- Parallel processing helpers
- Data partitioning and preprocessing

These utilities are designed to work with pandas DataFrames and numpy arrays
to facilitate efficient data processing while handling special cases like
NaN values and categorical data.

### *class* project_lighthouse_anonymize.utils.AnonymizeCallbacks

Bases: `object`

Callback mechanism for tracking and instrumentation of anonymization operations.

This class provides a simple way to track timing and execution flow during the
anonymization process. It enables performance measurement and debugging by
recording timestamps at key points in the process.

Users can extend this class to add custom tracking or instrumentation by
overriding the callback methods.

#### timestamps

Dictionary storing timestamps for different stages of the anonymization process.
Keys include ‘anonymize_bm’, ‘anonymize_am’, ‘compute_metrics_bm’, and
‘compute_metrics_am’, where ‘bm’ stands for “before method” and ‘am’ for
“after method”.

* **Type:**
  dict

### Notes

This is primarily used by the anonymization functions in this package to
provide timing information. Custom callbacks can be used for logging,
monitoring, or gathering additional statistics.

### Examples

```pycon
>>> class CustomCallbacks(AnonymizeCallbacks):
...     def anonymize_bm(self):
...         super().anonymize_bm()
...         print("Starting anonymization...")
...
...     def anonymize_am(self):
...         super().anonymize_am()
...         duration = self.timestamps["anonymize_am"] - self.timestamps["anonymize_bm"]
...         print(f"Anonymization completed in {duration:.2f} seconds")
```

#### anonymize_am()

#### anonymize_bm()

#### compute_metrics_am()

#### compute_metrics_bm()

### *class* project_lighthouse_anonymize.utils.BlockingQueueHandler(queue)

Bases: `QueueHandler`

Custom QueueHandler that uses blocking put operations to prevent queue.Full exceptions.

This handler extends the standard logging.handlers.QueueHandler but uses
put(block=True, timeout=None) instead of put_nowait() to ensure log records
are always delivered to the queue, even under high log volume.

#### enqueue(record: LogRecord)

Enqueue a record using blocking put to prevent queue.Full exceptions.

* **Parameters:**
  **record** (`LogRecord`) – The log record to enqueue.

### project_lighthouse_anonymize.utils.atleast_nunique(x: ndarray, n: int)

Check if an array contains at least n unique elements.

This function efficiently determines whether an array has at least
the specified number of unique values, without computing the full set
of unique values. It ignores NaN values in the calculation.

* **Parameters:**
  * **x** (`ndarray`) – Input array to check for unique elements.
  * **n** (`int`) – Threshold number of unique elements to check for.
* **Returns:**
  True if the array contains at least n unique elements, False otherwise.
* **Return type:**
  bool

### Notes

This implementation is optimized to stop counting once n unique elements
are found, which is more efficient than computing all unique values when
only checking against a threshold.

### Examples

```pycon
>>> atleast_nunique(np.array([1, 2, 3, 4, 5]), 3)
True
>>> atleast_nunique(np.array([1, 1, 2, 2, np.nan]), 3)
False
```

### project_lighthouse_anonymize.utils.atleast_nunique_categorical(x: Series, n: int)

Check if a pandas Series contains at least n unique elements.

This function is similar to atleast_nunique but works specifically with pandas Series
objects, particularly for categorical data. It efficiently determines whether a Series
has at least the specified number of unique values, without computing the full set
of unique values. It ignores NaN values in the calculation.

* **Parameters:**
  * **x** (`Series`) – Input Series to check for unique elements.
  * **n** (`int`) – Threshold number of unique elements to check for.
* **Returns:**
  True if the Series contains at least n unique elements, False otherwise.
* **Return type:**
  bool

### Notes

This implementation is optimized to stop counting once n unique elements
are found, which can be more efficient than calling pd.Series.nunique()
when only checking against a threshold.

#### SEE ALSO
[`atleast_nunique`](#project_lighthouse_anonymize.utils.atleast_nunique)
: Similar function for NumPy arrays

### Examples

```pycon
>>> atleast_nunique_categorical(pd.Series(['a', 'b', 'c', 'd']), 3)
True
>>> atleast_nunique_categorical(pd.Series(['a', 'a', 'b', None]), 3)
False
```

### project_lighthouse_anonymize.utils.get_generalized_records(df_orig: DataFrame, df_anon: DataFrame, id_col: str, non_qid_cols: set[str], join_suffix_orig: str, join_suffix_anon: str)

Return only the records that were generalized during anonymization.

This function identifies records where the values of quasi-identifiers (QIDs) were
modified but not suppressed during anonymization. These are records where at least
one QID value in the anonymized dataframe differs from its original value.

* **Parameters:**
  * **df_orig** (`DataFrame`) – Original dataframe before anonymization.
  * **df_anon** (`DataFrame`) – Anonymized dataframe.
  * **id_col** (`str`) – Name of the unique identifier column present in both dataframes.
  * **non_qid_cols** (`set`[`str`]) – Set of column names that are NOT quasi-identifiers and were passed
    through unchanged by the anonymization process.
  * **join_suffix_orig** (`str`) – Suffix to append to column names from the original dataframe.
  * **join_suffix_anon** (`str`) – Suffix to append to column names from the anonymized dataframe.
* **Returns:**
  A dataframe containing only records that were generalized, with columns from
  both original and anonymized dataframes. Column names are suffixed with
  join_suffix_orig and join_suffix_anon respectively.
* **Return type:**
  pd.DataFrame

### Notes

- QID columns are determined as all columns except those in non_qid_cols
- A record is considered generalized if any of its QID values differ between
  df_orig and df_anon
- If there are no QID columns, an empty dataframe is returned as no generalization
  could have occurred

#### SEE ALSO
[`get_non_suppressed_records`](#project_lighthouse_anonymize.utils.get_non_suppressed_records)
: Function to get all non-suppressed records

[`get_suppressed_records`](#project_lighthouse_anonymize.utils.get_suppressed_records)
: Function to get only suppressed records

### project_lighthouse_anonymize.utils.get_non_suppressed_records(df_orig: DataFrame, df_anon: DataFrame, id_col: str, join_suffix_orig: str, join_suffix_anon: str)

Return the records not suppressed (generalized or unchanged) by anonymization.

This function identifies records that were preserved (not suppressed) during
the anonymization process by performing an inner join between the original and
anonymized dataframes. The result includes both the original and anonymized
values for each record.

* **Parameters:**
  * **df_orig** (`DataFrame`) – Original dataframe before anonymization.
  * **df_anon** (`DataFrame`) – Anonymized dataframe, potentially with some records suppressed.
  * **id_col** (`str`) – Name of the unique identifier column present in both dataframes.
  * **join_suffix_orig** (`str`) – Suffix to append to column names from the original dataframe.
  * **join_suffix_anon** (`str`) – Suffix to append to column names from the anonymized dataframe.
* **Returns:**
  A dataframe containing all non-suppressed records with columns from both
  original and anonymized dataframes. Column names are suffixed with
  join_suffix_orig and join_suffix_anon respectively.
* **Return type:**
  pd.DataFrame

### Notes

If a record is present in df_orig but not in df_anon, it is considered
suppressed and will not appear in the output.

#### SEE ALSO
[`get_suppressed_records`](#project_lighthouse_anonymize.utils.get_suppressed_records)
: Complementary function that returns only suppressed records

[`get_generalized_records`](#project_lighthouse_anonymize.utils.get_generalized_records)
: Function to get only records that were generalized

### project_lighthouse_anonymize.utils.get_suppressed_records(df_orig: DataFrame, df_anon: DataFrame, id_col: str, non_qid_cols: set[str], join_suffix_orig: str, join_suffix_anon: str)

Return only the records that were suppressed during anonymization.

This function identifies records that were completely removed (suppressed) during
anonymization by finding records present in the original dataframe but missing
from the anonymized dataframe.

* **Parameters:**
  * **df_orig** (`DataFrame`) – Original dataframe before anonymization.
  * **df_anon** (`DataFrame`) – Anonymized dataframe.
  * **id_col** (`str`) – Name of the unique identifier column present in both dataframes.
  * **non_qid_cols** (`set`[`str`]) – Set of column names that are NOT quasi-identifiers.
    (This parameter is included for API consistency but not used in this function).
  * **join_suffix_orig** (`str`) – Suffix to append to column names from the original dataframe.
  * **join_suffix_anon** (`str`) – Suffix to append to column names from the anonymized dataframe.
* **Returns:**
  A dataframe containing only suppressed records with columns from both original
  and anonymized dataframes. Column names are suffixed with join_suffix_orig
  and join_suffix_anon respectively. The anonymized columns (with join_suffix_anon)
  will contain NaN values since these records were suppressed.
* **Return type:**
  pd.DataFrame

### Notes

Suppression is identified by comparing the set of record IDs in the original
and anonymized dataframes. Records with IDs present in df_orig but not in df_anon
are considered suppressed.

#### SEE ALSO
[`get_non_suppressed_records`](#project_lighthouse_anonymize.utils.get_non_suppressed_records)
: Function to get all non-suppressed records

[`get_generalized_records`](#project_lighthouse_anonymize.utils.get_generalized_records)
: Function to get only generalized records

### project_lighthouse_anonymize.utils.max_minus_min(x: ndarray)

Calculate the range (max-min) of an array, ignoring NaN values.

This function computes the difference between the maximum and minimum values
in an array by iterating over it only once, making it more efficient than
separate max and min operations.

* **Parameters:**
  **x** (`ndarray`) – Input array of numerical values.
* **Returns:**
  The difference between maximum and minimum values (x.max() - x.min()).
  Returns np.nan if the array is empty or contains only NaN values.
* **Return type:**
  float

### Notes

Implementation based on [https://stackoverflow.com/a/33919126](https://stackoverflow.com/a/33919126) (CC BY-SA 3.0)

### Examples

```pycon
>>> max_minus_min(np.array([1, 2, 3, 4, 5]))
4.0
>>> max_minus_min(np.array([1, 2, np.nan, 4, 5]))
4.0
>>> max_minus_min(np.array([np.nan, np.nan]))
nan
```

### project_lighthouse_anonymize.utils.median_max_second_max(x: ndarray)

Calculate the median, maximum, and second maximum values of an array.

This function computes three statistical measures in a single operation:
- The median value
- The maximum value
- The second largest value (if any)

All calculations ignore NaN values.

* **Parameters:**
  **x** (`ndarray`) – Input array of numerical values.
* **Returns:**
  A tuple containing (median, maximum, second_maximum) values.

  Special cases:
  - If array has no non-NaN values, returns (np.nan, np.nan, np.nan)
  - If array has only one unique non-NaN value t, returns (t, t, np.nan)
* **Return type:**
  Tuple[float, float, float]

### Examples

```pycon
>>> median_max_second_max(np.array([1, 2, 3, 4, 5]))
(3.0, 5.0, 4.0)
>>> median_max_second_max(np.array([1, 1, 1]))
(1.0, 1.0, nan)
>>> median_max_second_max(np.array([np.nan, np.nan]))
(nan, nan, nan)
```

### project_lighthouse_anonymize.utils.min_max(x: ndarray)

Find the minimum and maximum values of an array, ignoring NaN values.

This optimized function computes both minimum and maximum values in a single pass
through the array, which is more efficient than separate calculations.

* **Parameters:**
  **x** (`ndarray`) – Input array of numerical values.
* **Returns:**
  A tuple containing (minimum, maximum) values from the array.
  Returns (np.nan, np.nan) if the array is empty or contains only NaN values.
* **Return type:**
  Tuple[float, float]

### Examples

```pycon
>>> min_max(np.array([1, 2, 3, 4, 5]))
(1.0, 5.0)
>>> min_max(np.array([1, 2, np.nan, 4, 5]))
(1.0, 5.0)
>>> min_max(np.array([np.nan, np.nan]))
(nan, nan)
```

### project_lighthouse_anonymize.utils.nan_generator(df: DataFrame, cols: list[str])

Generate partitions of a dataframe based on NaN value patterns in specified columns.

This function splits the input dataframe into multiple partitions based on whether each
record has NaN values in the specified columns. Each unique pattern of NaN values
forms a separate partition.

* **Parameters:**
  * **df** (`DataFrame`) – Input dataframe to partition.
  * **cols** (`list`[`str`]) – List of column names to consider for NaN-based partitioning.
* **Yields:**
  *Tuple[pd.DataFrame, List[str]]* – For each partition, yields a tuple containing:
  1. A dataframe subset containing records with the same NaN pattern
  2. A list of column names that do not have NaN values in this partition

### Notes

This function creates partitions by grouping rows according to which columns
have NaN values. For example, if examining columns A and B, there could be
partitions for:
- Rows where both A and B are not NaN
- Rows where A is NaN but B is not
- Rows where A is not NaN but B is
- Rows where both A and B are NaN

This is useful for processing dataframes with incomplete data, where different
operations might need to be applied to records with different missing value patterns.

The partitions are yielded in the order that unique NaN patterns first appear
in the DataFrame. This ordering is deterministic for any given DataFrame.

### Examples

```pycon
>>> df = pd.DataFrame({
...     'A': [1, 2, np.nan, 4],
...     'B': [np.nan, 2, 3, 4],
...     'C': [1, 2, 3, 4]
... })
>>> for partition_df, valid_cols in nan_generator(df, ['A', 'B']):
...     print(f"Partition with valid columns {valid_cols}:")
...     print(partition_df)
Partition with valid columns ['A']:
     A   B  C
0  1.0 NaN  1
Partition with valid columns ['A', 'B']:
     A    B  C
1  2.0  2.0  2
3  4.0  4.0  4
Partition with valid columns ['B']:
    A    B  C
2 NaN  3.0  3
```

### project_lighthouse_anonymize.utils.nan_safe_cut_score_sort_key(score: tuple[float, float])

Map a proposed cut score tuple to a NaN-safe sort key.

Proposed cut scores are (score_1, score_2) tuples where lower is better and
score_1 is NaN when the scored partition has no variance. NaN never compares
less-than, so comparing or sorting raw tuples lets a NaN-scored cut block
finite-scored cuts (and violates strict weak ordering in sorted()). Mapping
NaN to +inf orders NaN scores as worst.

* **Parameters:**
  **score** (`tuple`[`float`, `float`]) – A proposed cut score tuple, possibly containing NaN components.
* **Returns:**
  The score tuple with NaN components replaced by +inf.
* **Return type:**
  Tuple[float, float]

### project_lighthouse_anonymize.utils.parallelism_\_cleanup_logging(logging_listener: QueueListener, original_handlers: list[Handler], original_logging_level: int, logging_queue: Any)

Clean up logging configuration after multiprocess execution.

Stops the QueueListener, properly closes the logging queue, and restores
the original logging handlers and level.

* **Parameters:**
  * **logging_listener** (`QueueListener`) – The QueueListener to stop
  * **original_handlers** (`list`[`Handler`]) – List of original logging handlers to restore
  * **original_logging_level** (`int`) – Original logging level to restore
  * **logging_queue** (`Any`) – The logging queue to close and join

### project_lighthouse_anonymize.utils.parallelism_\_get_qid_to_gtree(varname: str)

Retrieve generalization trees from the global namespace in a subprocess.

This function retrieves the dictionary of generalization trees that was stored
in the global namespace by parallelism_\_initializer. It should be called
within the worker function that runs in the subprocess.

* **Parameters:**
  **varname** (`str`) – The unique variable name where generalization trees are stored in the
  global namespace.
* **Returns:**
  The dictionary mapping quasi-identifier column names to their associated
  generalization trees (GTree objects).
* **Return type:**
  dict

### Notes

This is an internal helper function used by the parallelism framework.
The varname parameter should be part of the lookup_args returned by
parallelism_\_make_initializer_and_initargs.

### project_lighthouse_anonymize.utils.parallelism_\_initializer(var_name: str, qid_to_gtree: dict[str, Any], logging_queue: Any, logging_level: int)

Initialize a subprocess with generalization trees and logging configuration.

This function is called by ProcessPoolExecutor to set up global variables
in each subprocess before executing tasks. It stores the generalization trees
(gtrees) in the global namespace using the provided variable name and
optionally configures logging to send records to the parent process.

* **Parameters:**
  * **var_name** (`str`) – The unique variable name to use in the global namespace.
  * **qid_to_gtree** (`dict`[`str`, `Any`]) – Dictionary mapping quasi-identifier column names to their associated
    generalization trees (GTree objects).
  * **logging_queue** (`Any`) – Queue for sending log records from this process to the QueueListener.
  * **logging_level** (`int`) – Logging level to set for the root logger in this worker process.
* **Raises:**
  **AssertionError** – If the variable name already exists in the global namespace.

### Notes

This is an internal helper function used by the parallelism framework.
It should not be called directly, but rather through ProcessPoolExecutor’s
initializer parameter after being set up by parallelism_\_make_initializer_and_initargs.

### project_lighthouse_anonymize.utils.parallelism_\_initializer_cleanup(var_name: str)

Clean up global variables created by parallelism_\_initializer.

This function removes the generalization trees that were stored in the global
namespace by parallelism_\_initializer. It should be called when the parallel
processing is complete to free up memory and avoid potential namespace conflicts.

* **Parameters:**
  **var_name** (`str`) – The unique variable name where generalization trees were stored in the
  global namespace.
* **Raises:**
  **AssertionError** – If the variable name doesn’t exist in the global namespace.

### Notes

This is an internal helper function used by the parallelism framework.
It’s good practice to call this function after parallel processing is complete
to avoid memory leaks, especially when running multiple parallel operations
in sequence.

### project_lighthouse_anonymize.utils.parallelism_\_make_initializer_and_initargs(qid_to_gtree: dict[str, Any], logging_queue: Any, logging_level: int)

Create initialization components for efficient parallel processing with generalization trees.

This function prepares the necessary components to efficiently share generalization trees
(gtrees) between processes during parallel execution. It creates a unique global variable
name for storing the gtrees and returns the initializer function and arguments needed for
a ProcessPoolExecutor.

* **Parameters:**
  * **qid_to_gtree** (`dict`[`str`, `Any`]) – Dictionary mapping quasi-identifier column names to their associated
    generalization trees (GTree objects).
  * **logging_queue** (`Any`) – Queue for sending log records from all processes to the QueueListener.
  * **logging_level** (`int`) – Logging level to set for all processes (obtained from parent before handler modification).
* **Returns:**
  A tuple containing (initializer, initargs, lookup_args) where:
  - initializer: Function to initialize the subprocess with gtrees and logging
  - initargs: Arguments to pass to the initializer function
  - lookup_args: Arguments to pass to parallelism_\_get_qid_to_gtree() in
    : the subprocess to retrieve the gtrees
* **Return type:**
  tuple

### Notes

This parallelism mechanism works by:

1. Converting all gtrees to read-only versions for thread safety
2. Generating a unique global variable name to avoid collisions
3. Setting up the gtrees in the global namespace of each subprocess
4. Optionally configuring logging in worker processes via QueueHandler
5. Providing lookup arguments to retrieve the gtrees in the subprocess

### project_lighthouse_anonymize.utils.parallelism_\_setup_logging(ctx: Any)

Set up logging queue and listener for multiprocess logging.

Creates a logging queue and QueueListener following the Python logging cookbook
pattern for multiprocess logging. Configures the parent process to also use the
queue for consistent logging across all processes.

* **Parameters:**
  **ctx** (`Any`) – Multiprocessing context (typically from mp.get_context(“spawn”))
* **Returns:**
  A tuple containing (logging_queue, logging_listener, original_handlers, original_logging_level) where:
  - logging_queue: Queue for sending log records between processes
  - logging_listener: QueueListener instance (already started)
  - original_handlers: List of original logging handlers to restore later
  - original_logging_level: Original logging level before modification
* **Return type:**
  tuple

### Notes

The caller is responsible for:
1. Stopping the listener in a finally block
2. Restoring original handlers after stopping the listener
3. Passing the logging_queue to worker processes

### project_lighthouse_anonymize.utils.standard_deviation(\*values_arr: ndarray)

Compute the weighted average standard deviation across multiple arrays.

This function calculates the standard deviation for each provided array,
ignoring NaN values, then returns the average standard deviation weighted
by the number of non-NaN elements in each array.

* **Parameters:**
  **\*values_arr** (`ndarray`) – One or more input arrays of numerical values.
* **Returns:**
  The weighted average standard deviation across all input arrays.
  Returns np.nan if all input arrays are empty or contain only NaN values.
* **Return type:**
  float

### Notes

This function delegates to specialized implementations based on the number
of input arrays:
- For fewer than 1000 arrays, uses \_\_standard_deviation_small with Numba
- For 1000+ arrays, uses \_\_standard_deviation_large without Numba

#### SEE ALSO
[`standard_deviation_categorical`](#project_lighthouse_anonymize.utils.standard_deviation_categorical)
: Similar function for categorical data

### Examples

```pycon
>>> standard_deviation(np.array([1, 2, 3]), np.array([4, 5, 6]))
0.8164965809277259
```

### project_lighthouse_anonymize.utils.standard_deviation_categorical(\*values_arr: Series)

Compute standard deviation across multiple series of categorical values.

This function adapts the standard deviation concept to categorical data by
transforming categorical values into numerical ones based on their frequency:
- Values matching the mode (most common element) in each series are assigned 1.0
- All other values are assigned 0.0

After this transformation, the standard_deviation function is used to compute
the weighted average standard deviation.

* **Parameters:**
  **\*values_arr** (`Series`) – One or more pandas Series containing categorical values.
* **Returns:**
  The weighted average standard deviation across all input series after
  categorical-to-numerical transformation.
  Returns np.nan if all input series are empty or contain only NaN values.
* **Return type:**
  float

### Notes

This approach allows measuring dispersion in categorical data by focusing on
the concentration of values in the mode versus other categories.

#### SEE ALSO
[`standard_deviation`](#project_lighthouse_anonymize.utils.standard_deviation)
: Standard deviation for numerical data

### Examples

```pycon
>>> standard_deviation_categorical(
...     pd.Series(['a', 'a', 'b']),
...     pd.Series(['c', 'd', 'd'])
... )
0.4714045207910316
```

## Wrappers

### Data Type Conversion

Data type conversion utilities for anonymization preprocessing and postprocessing.

This module provides functions to convert unsupported pandas dtypes to supported ones
before anonymization, and convert them back after anonymization while preserving
the original data semantics and handling missing values appropriately.

### project_lighthouse_anonymize.wrappers.dtype_conversion.convert_bool_to_float(df: DataFrame, col: str)

Convert boolean column to float64 for anonymization.

* **Parameters:**
  * **df** (`DataFrame`) – Input dataframe
  * **col** (`str`) – Column name to convert
* **Returns:**
  Modified dataframe and metadata for reconstruction
* **Return type:**
  Tuple[pd.DataFrame, Any]

### project_lighthouse_anonymize.wrappers.dtype_conversion.convert_categorical_to_object(df: DataFrame, col: str)

Convert categorical column to object (string) for anonymization.

* **Parameters:**
  * **df** (`DataFrame`) – Input dataframe
  * **col** (`str`) – Column name to convert
* **Returns:**
  Modified dataframe and original categories for reconstruction
* **Return type:**
  Tuple[pd.DataFrame, Any]

### project_lighthouse_anonymize.wrappers.dtype_conversion.convert_datetime_to_float(df: DataFrame, col: str)

Convert datetime column to float64 nanoseconds since epoch for anonymization.

* **Parameters:**
  * **df** (`DataFrame`) – Input dataframe
  * **col** (`str`) – Column name to convert
* **Returns:**
  Modified dataframe and metadata for reconstruction
* **Return type:**
  Tuple[pd.DataFrame, Any]

### project_lighthouse_anonymize.wrappers.dtype_conversion.convert_float_to_bool(anon_df: DataFrame, col: str, metadata: Any, rng_state: Optional[int] = None)

Convert anonymized float column back to boolean using weighted coin flip.

* **Parameters:**
  * **anon_df** (`DataFrame`) – Anonymized dataframe
  * **col** (`str`) – Column name to convert back
  * **metadata** (`Any`) – Metadata from the forward conversion (unused for bool)
  * **rng_state** (`Optional`[`int`]) – Optional RNG state for reproducible conversion; if None, a deterministic
    state is derived from the column data
* **Returns:**
  Dataframe with column converted back to boolean
* **Return type:**
  pd.DataFrame

### project_lighthouse_anonymize.wrappers.dtype_conversion.convert_float_to_datetime(anon_df: DataFrame, col: str, metadata: Any)

Convert anonymized float column back to datetime.

* **Parameters:**
  * **anon_df** (`DataFrame`) – Anonymized dataframe
  * **col** (`str`) – Column name to convert back
  * **metadata** (`Any`) – Metadata from the forward conversion (unused for datetime)
* **Returns:**
  Dataframe with column converted back to datetime
* **Return type:**
  pd.DataFrame

### project_lighthouse_anonymize.wrappers.dtype_conversion.convert_object_to_categorical(anon_df: DataFrame, col: str, metadata: Any)

Convert anonymized object column back to categorical.

* **Parameters:**
  * **anon_df** (`DataFrame`) – Anonymized dataframe
  * **col** (`str`) – Column name to convert back
  * **metadata** (`Any`) – Original categories from the forward conversion
* **Returns:**
  Dataframe with column converted back to categorical
* **Return type:**
  pd.DataFrame

### K-Anonymize Wrapper

K-anonymity wrapper functions for anonymizing data.

This module provides k-anonymity anonymization capabilities. It contains the core
anonymization function and all shared utilities needed for k-anonymity processing.

### project_lighthouse_anonymize.wrappers.k_anonymize.anonymize(logger: Logger, input_df: DataFrame, qids: list[str], qid_to_gtree: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], id_col: str, implementation: [Implementation_Base](#project_lighthouse_anonymize.mondrian.implementation.Implementation_Base), dq_metric_to_minimum_dq: dict[str, float], exclude_qids: Optional[list[str]] = None, rnd_mode: bool = False, parallelism: Optional[int] = 10, anonymize_callbacks: Optional[[AnonymizeCallbacks](#project_lighthouse_anonymize.utils.AnonymizeCallbacks)] = None, timeout_s: Optional[int] = None, recursive_partition_size_cutoff: int = 1000)

Anonymize an input dataframe using the specified implementation.

This function is the core anonymization gateway that applies a privacy model
implementation to transform data while maintaining privacy guarantees and
maximizing data utility. It handles validation, generalization tree setup,
anonymization, and metrics computation.

* **Parameters:**
  * **logger** (`Logger`) – Logger for recording the anonymization process
  * **input_df** (`DataFrame`) – Input dataframe to anonymize; the index may be discarded
  * **qids** (`list`[`str`]) – Quasi-identifier column names (attributes that, in combination,
    might identify individuals)
  * **qid_to_gtree** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from column name to generalization tree; note that the
    GTrees may be modified during processing
  * **id_col** (`str`) – Unique identifier column; the index from input_df is ignored
    and may be discarded
  * **implementation** ([`Implementation_Base`](#project_lighthouse_anonymize.mondrian.implementation.Implementation_Base)) – Anonymization implementation (e.g., Implementation_KAnonymity)
    that defines the privacy model to enforce
  * **dq_metric_to_minimum_dq** (`dict`[`str`, `float`]) – Target data quality metric thresholds
  * **exclude_qids** (`Optional`[`list`[`str`]]) – Optional list of QIDs to exclude from computing overall data
    quality metric minimum scores (X_\_minimum)
  * **rnd_mode** (`bool`) – If True, extra debugging information for R&D is enabled
  * **parallelism** (`Optional`[`int`]) – Number of concurrent processes to use for anonymizing and
    computing metrics; None means no parallelism
  * **anonymize_callbacks** (`Optional`[[`AnonymizeCallbacks`](#project_lighthouse_anonymize.utils.AnonymizeCallbacks)]) – Optional callback object for tracking performance metrics
  * **timeout_s** (`Optional`[`int`]) – Optional timeout in seconds; when hit, no further cuts will be
    pursued by the Core Mondrian algorithm (wrapping up quickly at
    the cost of data quality)
  * **recursive_partition_size_cutoff** (`int`) – Size cutoff for recursive partitioning in the Core Mondrian algorithm.
    This parameter should only be modified for research and development purposes.
* **Returns:**
  A tuple containing:
  1. An anonymized dataframe
  2. A dictionary of data quality metrics
  3. A dictionary of disclosure risk metrics
* **Return type:**
  Tuple[pd.DataFrame, Dict[str, float], Dict[str, float]]
* **Raises:**
  **Exception** – If an error occurs or the implementation cannot meet the
      target technical privacy model requirements

### project_lighthouse_anonymize.wrappers.k_anonymize.compute_anonymization_data_quality_metrics(logger: Logger, input_df: DataFrame, anon_df: DataFrame, qids: list[str], qid_to_gtree: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], id_col: str, exclude_qids: list[str], parallelism: Optional[int], skip_logging: bool = False, rnd_metrics: bool = False)

Compute comprehensive data quality and disclosure risk metrics for anonymized data.

This function calculates multiple metrics to evaluate the quality and privacy
protection of anonymized data by comparing the original and anonymized datasets.
It can run calculations in parallel and selectively compute certain metrics
based on settings.

* **Parameters:**
  * **logger** (`Logger`) – Logger for recording the metrics computation process
  * **input_df** (`DataFrame`) – Original input dataframe before anonymization
  * **anon_df** (`DataFrame`) – Anonymized output dataframe
  * **qids** (`list`[`str`]) – List of column names representing quasi-identifiers
  * **qid_to_gtree** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from column name to generalization tree
  * **id_col** (`str`) – Unique identifier column for linking records between original and
    anonymized datasets
  * **exclude_qids** (`list`[`str`]) – List of QIDs to exclude from computing overall minimum metric scores
  * **parallelism** (`Optional`[`int`]) – Number of concurrent processes to use for computing metrics;
    None means no parallelism
  * **skip_logging** (`bool`) – If True, suppresses logging of results
  * **rnd_metrics** (`bool`) – If True, computes additional research-oriented metrics that are
    more computationally intensive
* **Returns:**
  A tuple containing:
  1. A dictionary of data quality metrics including:
     - Suppression metrics (count and percentage)
     - Generalization metrics (count and percentage)
     - Information loss metrics (RILM, Pearson correlation)
     - Normalized mutual information metrics
  2. A dictionary of disclosure risk metrics including:
     - Actual k achieved
     - Non-unique fingerprint percentage
* **Return type:**
  Tuple[Dict[str, float], Dict[str, float]]

### Notes

The function uses parallel processing when available to compute metrics
efficiently. For large datasets, this can significantly improve performance.

### project_lighthouse_anonymize.wrappers.k_anonymize.compute_metrics_with_callbacks(logger: Logger, input_df: DataFrame, anon_df: DataFrame, qids: list[str], qid_to_gtree: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], id_col: str, exclude_qids: list[str], parallelism: Optional[int], anonymize_callbacks: Optional[[AnonymizeCallbacks](#project_lighthouse_anonymize.utils.AnonymizeCallbacks)], rnd_metrics: bool = False)

Compute metrics with appropriate callbacks.

This function wraps the metrics computation with the appropriate callbacks.

* **Parameters:**
  * **logger** (`Logger`) – Logger for recording the metrics computation process
  * **input_df** (`DataFrame`) – Original input dataframe before anonymization
  * **anon_df** (`DataFrame`) – Anonymized output dataframe
  * **qids** (`list`[`str`]) – List of column names representing quasi-identifiers
  * **qid_to_gtree** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from column name to generalization tree
  * **id_col** (`str`) – Unique identifier column
  * **exclude_qids** (`list`[`str`]) – QIDs to exclude from computing overall minimum metric scores
  * **parallelism** (`Optional`[`int`]) – Number of concurrent processes to use
  * **anonymize_callbacks** (`Optional`[[`AnonymizeCallbacks`](#project_lighthouse_anonymize.utils.AnonymizeCallbacks)]) – Optional callback object for tracking performance metrics
  * **rnd_metrics** (`bool`) – If True, computes additional research-oriented metrics
* **Returns:**
  A tuple containing:
  1. Data quality metrics
  2. Disclosure risk metrics
* **Return type:**
  Tuple[Dict[str, float], Dict[str, float]]

### project_lighthouse_anonymize.wrappers.k_anonymize.k_anonymize(logger: Logger, input_df: DataFrame, qids: list[str], k: int, qid_to_gtree: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)], id_col: str, exclude_qids: Optional[list[str]] = None, rnd_mode: bool = False, dq_metric_to_minimum_dq: Optional[dict[str, float]] = None, rilm_score_epsilon: float = 0.05, rilm_score_epsilon_partition_size_cutoff: float = 0.9, complex_numerical_cut_points_modes: bool = False, dynamic_breakout_rilm_multiplier: Optional[float] = None, parallelism: Optional[int] = 10, anonymize_callbacks: Optional[[AnonymizeCallbacks](#project_lighthouse_anonymize.utils.AnonymizeCallbacks)] = None, timeout_s: Optional[int] = None, use_original_mondrian: bool = False, recursive_partition_size_cutoff: int = 1000)

Apply k-anonymity to an input dataframe.

This function creates a k-anonymity implementation and applies it to the data.
It handles configuration of the anonymization process and validation of the results.

IMPORTANT: When use_original_mondrian=True, the OriginalMondrian implementation
is used, which is intended for research and development purposes only. For
production use cases, please use the default CoreMondrian implementation.

* **Parameters:**
  * **logger** (`Logger`) – Logger for recording the anonymization process
  * **input_df** (`DataFrame`) – Input dataframe to anonymize; the index may be discarded
  * **qids** (`list`[`str`]) – List of column names representing quasi-identifiers
  * **k** (`int`) – Target k value (minimum number of records per equivalence class)
  * **qid_to_gtree** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from column name to generalization tree; note that the
    GTrees may be modified during processing
  * **id_col** (`str`) – Unique identifier column; the index from input_df is ignored
    and may be discarded
  * **exclude_qids** (`Optional`[`list`[`str`]]) – Optional list of QIDs to exclude from computing overall data
    quality metric minimum scores
  * **rnd_mode** (`bool`) – If True, extra debugging information for R&D is enabled
  * **dq_metric_to_minimum_dq** (`Optional`[`dict`[`str`, `float`]]) – Target data quality metric thresholds; if None, defaults from
    default_dq_metric_to_minimum_dq() will be used
  * **rilm_score_epsilon** (`float`) – Threshold for considering multiple cut choices in the Core Mondrian
    algorithm; -1.0 means only the first appropriate cut choice will
    be considered
  * **rilm_score_epsilon_partition_size_cutoff** (`float`) – Multiple appropriate cut choices will only be considered if within
    rilm_score_epsilon AND the partition size is >= input size \*
    this cutoff value
  * **complex_numerical_cut_points_modes** (`bool`) – Whether to use a simple (single cut point) or complex (multiple cut
    points) approach for numerical cuts
  * **dynamic_breakout_rilm_multiplier** (`Optional`[`float`]) – RILM score multiplier for dynamic cut point selection; None disables
    this feature
  * **parallelism** (`Optional`[`int`]) – Number of concurrent processes to use; None means no parallelism
  * **anonymize_callbacks** (`Optional`[[`AnonymizeCallbacks`](#project_lighthouse_anonymize.utils.AnonymizeCallbacks)]) – Optional callback object for tracking performance metrics
  * **timeout_s** (`Optional`[`int`]) – Optional timeout in seconds; when hit, no further cuts will be
    pursued by the Core Mondrian algorithm
  * **use_original_mondrian** (`bool`) – Whether to use the OriginalMondrian implementation; if True, only
    numerical QIDs are supported and microaggregation is used instead
    of range-based generalization
  * **recursive_partition_size_cutoff** (`int`) – Size cutoff for recursive partitioning in the Core Mondrian algorithm.
    This parameter should only be modified for research and development purposes.
* **Returns:**
  A tuple containing:
  1. A k-anonymous dataframe
  2. A dictionary of data quality metrics
  3. A dictionary of disclosure risk metrics
* **Return type:**
  Tuple[pd.DataFrame, Dict[str, float], Dict[str, float]]
* **Raises:**
  **Exception** – If an error occurs or the implementation cannot meet the target k value

### Notes

When use_original_mondrian=True, the OriginalMondrian implementation will be used
instead of the standard Mondrian implementation. Note that OriginalMondrian only
supports numerical QIDs and uses microaggregation (averaging) instead of range-based
generalization.

### P-Sensitize Wrapper

P-sensitive k-anonymity wrapper functions for anonymizing data.

This module provides p-sensitive k-anonymity functionality and includes
shared utilities needed for p-sensitive processing.

### project_lighthouse_anonymize.wrappers.p_sensitize.p_sensitize(logger: Logger, input_df: DataFrame, qids: list[str], sens_attr_col: str, target_p: int, target_k: int, sens_attr_value_to_prob: dict[str, float], seed: Optional[int] = None, parallelism: Optional[int] = 10, id_col: Optional[str] = None, rnd_metrics: bool = False)

Apply p-sensitive k-anonymity to an input dataframe.

This function transforms an already k-anonymous dataframe to satisfy
p-sensitive k-anonymity by ensuring each equivalence class contains at
least p distinct sensitive attribute values. It employs a perturbation
approach that modifies sensitive values while preserving the k-anonymity
property of the dataset.

* **Parameters:**
  * **logger** (`Logger`) – Logger for recording the sensitization process
  * **input_df** (`DataFrame`) – Input dataframe to p-sensitize (should already be k-anonymous)
  * **qids** (`list`[`str`]) – List of column names representing quasi-identifiers
  * **sens_attr_col** (`str`) – Sensitive attribute column name (currently only a single sensitive
    attribute is supported)
  * **target_p** (`int`) – Target p value (minimum number of distinct sensitive values in any
    equivalence class)
  * **target_k** (`int`) – Target k value (minimum number of records in any equivalence class)
  * **sens_attr_value_to_prob** (`dict`[`str`, `float`]) – Probability distribution for sampling sensitive attribute values
    during perturbation
  * **seed** (`Optional`[`int`]) – Seed for random number generator; None makes the process non-deterministic
  * **parallelism** (`Optional`[`int`]) – Number of concurrent processes to use for computing metrics
  * **id_col** (`Optional`[`str`]) – Optional unique identifier column for computing metrics
  * **rnd_metrics** (`bool`) – If True, computes additional research-oriented metrics
* **Returns:**
  A tuple containing:
  1. A p-sensitive k-anonymous dataframe
  2. A dictionary of data quality metrics including perturbation statistics
  3. A dictionary of disclosure risk metrics including actual p and k values
* **Return type:**
  Tuple[pd.DataFrame, Dict[str, float], Dict[str, float]]
* **Raises:**
  **RuntimeError** – If the resulting p-sensitive k-anonymous dataframe does not meet the
      target_p or target_k requirements (actual_p < target_p or actual_k < target_k)

### Notes

The function works by modifying sensitive attribute values in equivalence
classes that don’t meet the p requirement, using a controlled perturbation
approach that maintains statistical properties based on the provided
probability distribution.

### Shared Wrapper Utilities

Shared utility functions for anonymization wrappers.

This module contains utility functions that are shared across different anonymization
types and do not depend on specific anonymization implementations.

### project_lighthouse_anonymize.wrappers.shared.check_dq_meets_minimum_thresholds(dq_metrics: dict[str, float], dq_metric_to_minimum_dq: Optional[dict[str, float]] = None)

Check if data quality metrics meet minimum threshold requirements.

This function determines whether a single set of data quality metrics meets
all specified minimum thresholds. It uses the same logic as select_best_run
but focuses only on threshold validation for a single metric set.

* **Parameters:**
  * **dq_metrics** (`dict`[`str`, `float`]) – Dictionary of data quality metrics to validate
  * **dq_metric_to_minimum_dq** (`Optional`[`dict`[`str`, `float`]]) – Optional mapping from data quality metric names to minimum thresholds;
    if not provided, uses the output from default_dq_metric_to_minimum_dq()
* **Returns:**
  A tuple containing two elements. The first element is a boolean indicating
  if all thresholds are met. The second element is a list of tuples for failing
  metrics, where each tuple contains the failing metric name and a descriptive
  error message.
* **Return type:**
  Tuple[bool, List[Tuple[str, str]]]

### Notes

Missing data quality metrics are considered as passing the threshold check.
NaN values in metrics fail if the corresponding threshold is not NaN.
When a threshold is NaN, that check is effectively disabled.

TODO(Later): Improve error messages to show original metric names instead of
aggregated names like “rilm_categorical_\_minimum” when possible.

### project_lighthouse_anonymize.wrappers.shared.compute_score(dq_metrics: dict[str, float], dq_metric_to_minimum_dq: Optional[dict[str, float]] = None)

Calculate a quality score for an anonymization result.

This function evaluates the quality of a candidate anonymization solution by
comparing its data quality metrics against threshold values. It produces a
composite score that represents how well the solution preserves data utility.

* **Parameters:**
  * **dq_metrics** (`dict`[`str`, `float`]) – Dictionary of data quality metrics for the candidate solution
  * **dq_metric_to_minimum_dq** (`Optional`[`dict`[`str`, `float`]]) – Target data quality metric thresholds; if None, defaults from
    default_dq_metric_to_minimum_dq() will be used
* **Returns:**
  A composite score where higher values indicate better data quality
* **Return type:**
  float

### Notes

The scoring uses a piecewise sigmoid function to:
1. Penalize solutions that don’t meet minimum thresholds
2. Reward solutions that exceed thresholds, with diminishing returns
3. Balance the importance of different metrics in the final score

The sigmoid parameters have been tuned to provide appropriate sensitivity
at different threshold levels.

A NaN threshold disables its metric (consistent with
check_dq_meets_minimum_thresholds). A NaN metric value against a non-NaN
threshold contributes -2 \* minimum_dq, strictly worse than any measurable
value for that metric, so the total score stays comparable across runs
instead of becoming NaN, which would make selection among runs
order-dependent.

### project_lighthouse_anonymize.wrappers.shared.default_dq_metric_to_minimum_dq()

Provide default recommended thresholds for data quality metrics.

This function returns a dictionary mapping data quality metric names to their
recommended minimum threshold values. These thresholds represent baseline
quality standards that anonymized data should meet to maintain utility.

* **Returns:**
  Dictionary mapping metric names to threshold values
* **Return type:**
  Dict[str, float]

### project_lighthouse_anonymize.wrappers.shared.prepare_gtrees(logger: Logger, input_df: DataFrame, qids: list[str], qid_to_gtree: dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)])

Prepare and validate generalization trees for anonymization.

This function processes the input gtrees by dropping unneeded ones, adding
default gtrees for object columns that don’t have explicit gtrees, ensuring
geometric sizes are set, and updating internal maps for efficient gtree use.

* **Parameters:**
  * **logger** (`Logger`) – Logger for recording gtree preparation process
  * **input_df** (`DataFrame`) – Input dataframe to analyze for gtree creation
  * **qids** (`list`[`str`]) – List of quasi-identifier column names
  * **qid_to_gtree** (`dict`[`str`, [`GTree`](#project_lighthouse_anonymize.gtrees.GTree)]) – Mapping from column names to generalization trees
* **Returns:**
  Processed and validated generalization trees ready for anonymization
* **Return type:**
  Dict[str, [GTree](#project_lighthouse_anonymize.gtrees.GTree)]

### project_lighthouse_anonymize.wrappers.shared.select_best_run(dq_metrics_arr: list[dict[str, float]], dq_metric_to_minimum_dq: Optional[dict[str, float]] = None)

Select the best anonymization run from multiple candidates based on data quality.

This function compares multiple anonymization results and selects the one that
best preserves data utility while meeting quality thresholds. It first filters
runs that meet all minimum thresholds, then scores the remaining candidates to
find the optimal one.

* **Parameters:**
  * **dq_metrics_arr** (`list`[`dict`[`str`, `float`]]) – List of data quality metric dictionaries, each representing the metrics
    from one anonymization run (the second output from k_anonymize calls)
  * **dq_metric_to_minimum_dq** (`Optional`[`dict`[`str`, `float`]]) – Optional mapping from data quality metric names to minimum thresholds;
    if not provided, uses the output from default_dq_metric_to_minimum_dq()
* **Returns:**
  A tuple containing two elements. The first element is the index of the best
  run in the input array (0-based). The second element is a boolean indicating
  whether the selected run meets all minimum data quality thresholds (True) or
  not (False).
* **Return type:**
  Tuple[int, bool]

### Notes

The scoring function uses a piecewise sigmoid approach to prioritize runs
that exceed the minimum thresholds by appropriate margins. When no runs meet
all thresholds, the function will select the best available option and
return False for minimum_dq_met.

### project_lighthouse_anonymize.wrappers.shared.validate_anonymization_output(input_df: DataFrame, anon_df: DataFrame, qids: list[str])

Validate anonymization output dtype consistency for QID columns only.

* **Parameters:**
  * **input_df** (`DataFrame`) – Original input dataframe
  * **anon_df** (`DataFrame`) – Anonymized output dataframe
  * **qids** (`list`[`str`]) – QID column names to validate dtypes for
* **Raises:**
  **AssertionError** – If column subsets don’t match or QID dtypes are not as expected

### project_lighthouse_anonymize.wrappers.shared.validate_input_dtypes(input_df: DataFrame, qids: list[str])

Validate that QID columns use supported dtypes for anonymization.

* **Parameters:**
  * **input_df** (`DataFrame`) – Input dataframe to validate
  * **qids** (`list`[`str`]) – Quasi-identifier column names to validate
* **Raises:**
  **ValueError** – If any QID column has an unsupported dtype, with detailed error message
      including conversion instructions
