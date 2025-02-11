
Evaluation and benchmark are available in two different jobs:

* `benchmark`: performs normal benchmark and gives out the results.
* `benchmark-test`: performs evaluation based on benchmark results.

Full CI/CD pipeline is described as follows:

![image.png](uploads/dbb7738a3492ef8ab116a8bde409d92a/image.png)

# Benchmark and evaluation

Files:

* Benchmark dependencies installation script: `scripts/benchmark/benchmark-dependencies.sh`
* Benchmark bash script: `scripts/benchmark/classic-benchmark.sh`
* Benchmark evaluation script: `scripts/benchmark/eval-benchmark.sh`
* Benchmark environment variables: `scripts/benchmark/benchmark.env.sh`
* Benchmark interface script: `script/benchmark.sh`

Benchmark can be launched by executing the following command:

* `./scripts/benchmark.sh "classic"`: classic headless benchmark
  * `./scripts/benchmark.sh "classic" "visual"`: classic visual benchmark
  * `./scripts/benchmark.sh "classic" "headless"`: classic headless benchmark
* `./scripts/benchmark.sh "evaluation"`: headless evaluation based on benchmark
  * `./scripts/benchmark.sh "evaluation" "visual"`: visual evaluation based on benchmark
  * `./scripts/benchmark.sh "evaluation" "headless"`: headless evaluation based on benchmark

Using `yarn`:

* `yarn benchmark -- classic`: launches benchmark
* `yarn benchmark -- evaluation`: launches evaluation based on benchmark results

## Benchmark

* Three files will be outputted:
  * \<filename\>.results: contains benchmark result.

  ![image.png](uploads/00e59b9a3a7c2564771faaf2933f4368/image.png)
  * \<filename\>.context: contains benchmark execution context.

  ![image.png](uploads/20f3a57079d98a1ce16c5059d8662ebd/image.png)
  * \<filename\>.data: contains palindrome.js configuration as well as used data.

  ![image.png](uploads/082266c406820dadfcfbd8f80a5ceed2/image.png)
* Cleaned benchmark so it only displays the results and the total time spent in a table.

![image.png](uploads/1b98ef9575dc8253bc1f42167cf20cad/image.png)

## Evaluation

### Approach 1: Remote expected values

* Deployed an a requirement.json file on the Palindrome.js project just to simulate the values that are coming from "production". This web server return just a json object that contains expected values: `{"basicFps":10,"basicMs":1000,"workersFps":15,"workersMs":100}` .
* These values will be compared to the values found by benchmark.
* This approach needs `EXPECTED_VALUES_SOURCE=remote` and `EXPECTED_VALUES_REMOTE_SOURCE_URL=file://$(realpath ./static/requirements.json)` to be exported.

### Approach 2: Median computation

* Launch n times the benchmark test and compute the median values.
* Median results are stored in a file (MEDIAN_VALUES_OUTPUT_FILE).
* n+1 benchmark launch is the actual test. Its results will be compared to the median values.
* MEDIAN_ITERATIONS needs to be exported and defined as the number of iterations to calculate median.
* RECALCULATE_MEDIAN needs to be set to false if there is no need to recalculate median. Previous median results will be used.

### Benchmark results

Successful execution:

![image.png](uploads/2dddcf08047c017d5a2ebfba4f6e1397/image.png)

Unsuccessful execution:

![image.png](uploads/e566d59be1ce56986edb1905a21193cc/image.png)

# Environment variables reference

<table>
<tr>
<th>Variable</th>
<th>Description</th>
<th>Type</th>
<th>Options</th>
</tr>
<tr>
<td>PALINDROME_BENCH_PALINDROME_TYPE</td>
<td>Choose palindrome type (dev: with sidebar, basic: without sidebar)</td>
<td>String</td>
<td>dev | basic</td>
</tr>
<tr>
<td>PALINDROME_BENCH_IS_BENCHMARK</td>
<td>Activate or deactivate benchmark</td>
<td>Boolean</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_DURATION</td>
<td>Benchmark duration in minutes for each version (default and web workers)</td>
<td>Number</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_USE_CASE_NAME</td>
<td>The name of the use case to benchmark</td>
<td>String</td>
<td>benchLoadTest or any other user defined usecase.</td>
</tr>
<tr>
<td>PALINDROME_BENCH_WORKERS_RESOURCES_LEVEL</td>
<td>Percentage of the resources allowed for web workers to use</td>
<td>Number</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_OUTPUT</td>
<td>

The name of the file that will contain the results. Three files should be outputted:

* \<filename\>.results: contains benchmark result.
* \<filename\>.context: contains benchmark execution context.
* \<filename\>.data: contains palindrome.js configuration as well as used data.
</td>
<td>String</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_DL_DIRECTORY</td>
<td>The directory name of Firefox downloads folder.</td>
<td>String</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_GPU</td>
<td>Enable or disable GPU usage</td>
<td>Boolean</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_HEADLESS</td>
<td>Enable or disable headless mode</td>
<td>Boolean</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_WEBSERVER</td>
<td>Execute Palindrome.js with or without web server. In case of true, parcel will be used, otherwise the build HTML file will be used.</td>
<td>Boolean</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_MEDIAN_ITERATIONS</td>
<td>Number of iterations before choosing the median based on iterations results</td>
<td>Number</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_EXPECTED_VALUES_SOURCE</td>
<td>On evaluation, expected values can be chosen locally (based on median computation) or remotely via a remote data source.</td>
<td>String</td>
<td>local | remote</td>
</tr>
<tr>
<td>PALINDROME_BENCH_EXPECTED_VALUES_REMOTE_SOURCE_URL</td>
<td>In case of remote expected values then a remote data source URL should be defined.</td>
<td>String</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_MEDIAN_VALUES_OUTPUT_FILE</td>
<td>The file that will contain the median computation results</td>
<td>String</td>
<td>

\-
</td>
</tr>
<tr>
<td>PALINDROME_BENCH_RECALCULATE_MEDIAN</td>
<td>In case of an already computed median, it is possible to use the old median by using the old generated file.</td>
<td>Boolean</td>
<td>true | false</td>
</tr>
<tr>
<td>PALINDROME_BENCH_BROWSER</td>
<td>The browser on which the benchmark will run</td>
<td>String</td>
<td>firefox | chromium</td>
</tr>
</table>

**Notes:**

* Chromium should not be used with GPU based benchmark. Please use Firefox instead.
* Firefox should not be used with CPU based benchmark. Please use Chromium instead.
* Headless Chromium can only be used within Gitlab CI/CD pipeline. For headless execution, please use Firefox.