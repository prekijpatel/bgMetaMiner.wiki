The components of the `meta-mined` dashboard are outlined below from top to bottom, along with any important limitations or tips. This should help in understanding the layout and making the most out of the dashboard.

---

### LED Label 🔢 – Total Assemblies

At the very top of the dashboard, you’ll see a glowing LED-style label showing the **total number of assemblies/genomes** currently available. As you apply filters using other components of the dashboard, this number updates dynamically to reflect the current subset of data you're working with.

![LED](https://github.com/prekijpatel/MetaMiner/blob/main/img/LED%20Label%20SS.png)

---

### Radio Buttons – Atypical & Suppressed Assemblies

Next, you’ll find two **radio buttons** that allow you to choose:

- **Atypical Assemblies**: You can choose to include or exclude [atypical assemblies](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/policies-annotation/genome-processing/genome_notes/). 
- **Suppressed Assemblies**: Similarly, you can choose to include or exclude [suppressed assemblies](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/policies-annotation/genome-processing/version-status/).

When you toggle these options, a short message will appear letting you know _how many assemblies were included or excluded_ based on your selection.

![Radio Buttons](https://github.com/prekijpatel/MetaMiner/blob/main/img/Radio%20button%20SS.png)

---

### Submission Year Slider 🕒 

This is a simple **range slider** that lets you select assemblies based on their _year of submission_. Use it to focus your analysis on specific timeframes. We recommend using this slider in combination with the [`submission over the years`]() line chart to investigate trends.

---

### The `Choropleth_map` 🌍 

The `choropleth map` gives you a geographic perspective on your dataset—showing the distribution of isolates across the world or within individual countries.

#### Global View
By default, the dashboard opens in **Global View**, where you’ll see the number of isolates per country visualized on a _logarithmic color scale_ (to handle big differences in counts 😅). Hover over a country to view its exact isolate count.

#### Country-Level View
Select a specific country (e.g., India or Brazil) from the dropdown menu to zoom in and view **regional distribution**—like states or provinces.

Just below the map, there is also a _small message bar_ displaying:

- The _total isolates_ (after all filters are applied!)
- The _isolates without the geographical data_ that excluded from the map due to missing information

> **Side Note**: The Plotly package used for this visualization does not natively support country-level views. In our dashboard, this functionality is enabled through *custom `GeoJSON` files*. These files were extracted and [generated](https://github.com/prekijpatel/MetaMiner/blob/main/MetaMiner%20Supplementary%20Files/building_geojson_from_gpkg.ipynb) from the [`GADM geopackage`](https://gadm.org/download_world.html), which offers detailed administrative boundaries. We further *manually curated* these `GeoJSONs` to ensure that every region at the ADM1 level (such as states or provinces) includes the correct `ISO codes`. Some of the files which lacked the proper geographical structure were rebuilt using `geoJSONs` from the [https://simplemaps.com/](https://simplemaps.com/). This ensures accurate linking between normalized data and geographic plots. Additionally, these `GeoJSONs` may be useful for other applications. If you'd like to use them, they are included in the supporting materials.
#### Current Limitations:
- You can only select _oneeee_ country at a time.
- It's not yet possible to select individual states or provinces. (coming soon! 😄)

![choropleth](https://github.com/prekijpatel/MetaMiner/blob/main/img/choropleth%20map%20SS.png)

---
### Assembly-Level 📊

This chart gives you a breakdown of the **assembly levels** present in your dataset. Genomes in NCBI can be submitted at different [assembly levels,](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/policies-annotation/data-model/) such as:

- Complete Genome
- Chromosome
- Scaffold
- Contig

These levels reflect the continuity and completeness of the genome assembly. The chart shows the _count of genomes_ available for each of these categories.

At the top of the bar chart, there is a row of _checkboxes_. These can be used to select specific assembly levels, depending on your need.

![assembly_level](https://github.com/prekijpatel/MetaMiner/blob/main/img/Assembly%20SS.png)

---

### Annotation Providers 📦

Assemblies submitted to NCBI are usually annotated by either:
- GenBank
- RefSeq
- or a _custom annotation_ provided by the submitter.

In most cases, both GenBank and RefSeq annotations are available for the same assembly. This introduces _redundancy_ in the metadata and can confuse downstream processing. To deal with this, MetaMiner automatically _removes_ the GenBank version from the refined dataset whenever both are present—_retaining only the RefSeq annotation_. This ensures cleaner and more consistent metadata. (Don't worry—the original GenBank entries are still saved in the raw dataset when we need them.)

Here as well, the _checkboxes_ above the chart can be used to choose the needed annotation sources.

![annotation_from](https://github.com/prekijpatel/MetaMiner/blob/main/img/Annotation%20SS.png)

---

### 📈 **Submission Over the Years—Line Chart**

This line chart visualizes the _number of genomes submitted over the years_. It’s especially useful when paired with the `year-range slider`, allowing you to filter the dataset by specific submission years and observe trends over time—like spikes in submissions during outbreak events.

![submission_years](https://github.com/prekijpatel/MetaMiner/blob/main/img/Submission%20year%20SS.png)

---

### **Sequencing Technologies Over the Years**

This chart shows how different sequencing technologies (or their combinations) have been used over time to generate genome assemblies. It also highlights how normalization of the sequencing technology field helped bring consistency—merging varied naming formats into unified categories—making the trends easier to interpret.

* Each circle represents genome assemblies submitted in a given year that were sequenced using a specific technology.
* The _position_ of the circle shows the year, and the _size_ reflects the **log-transformed count** of assemblies.

![Sequencing Technologies](https://github.com/prekijpatel/MetaMiner/blob/main/img/Sequencing%20Tech%20SS.png)

_Note: Bubble sizes are on a **log scale**, so even small differences in size can mean big differences in actual counts. Please interpret carefully!_

---

### 📊 Coverage Depth – Bar Chart

This bar chart shows the coverage depth range among the selected assemblies. The values are grouped (binned) for clarity, and you can use the slider above the chart to filter out assemblies with specific coverage ranges. The selected range is also shown just below the slider for quick reference.

> **Side Note:** During development, we noticed something interesting—some of the assemblies had unusually high and impractical coverage depth (i.e., 50000X, 4.9 million X, 😬). These may have resulted from data entry error or could be a simple misunderstanding in terms of what to enter in the data field. Naturally, such extreme values distort the visualization.

So, to keep things streamlined:

* We grouped all values **above 5000×** into a single bin labeled `>5000×`, which you can choose to include or exclude using a *checkbox above the chart*.
* Assemblies *without any reported coverage depth* are also accounted for. These are *included by default*, but there's a separate checkbox to exclude them as well. A small note on the side of the chart tells you how many assemblies are missing coverage data, so you can make informed filtering decisions.

![Coverage Depth](https://github.com/prekijpatel/MetaMiner/blob/main/img/Coverage%20SS.png)

---

### ANI Scatter Plot

This scatter plot visualizes Average Nucleotide Identity (ANI) values between assemblies and their closest references. Here, **ANI % identity** is on the one axis and the **ANI % coverage** on the other. 

Each point on the plot represents an assembly, and the color and shape of the points correspond to the *sequencing technology* used—helping you spot patterns or biases related to sequencing platforms.

Above the plot, there are also:

* **Two sliders** to filter assemblies based on specific *ANI identity* and *ANI coverage* ranges. The selected range is displayed right below for quick feedback.
* **checkbox** to include or exclude assemblies *lacking ANI data*.

![ANI ID Coverage](https://github.com/prekijpatel/MetaMiner/blob/main/img/ANI%20SS.png)

---

### 🧱 **Scaffold N50 vs L50 Scatter Plot**

This scatter plot helps you explore assembly quality by plotting **Scaffold N50** on the x-axis and **Scaffold L50** on the y-axis. These two metrics are commonly used to assess how well an assembly has been stitched together—higher N50 and lower L50 usually indicate better assembly continuity.

Each dot in the plot represents an assembly, and like before, the **color and shape** of the points reflect the **sequencing technology** used. This makes it easier to observe trends in assembly quality across different platforms.

You can use this plot and the `ANI Scatter Plot` to spot clusters of high-quality assemblies and navigate through filtering accordingly.

![L50 N50](https://github.com/prekijpatel/MetaMiner/blob/main/img/L50%20N50%20SS.png) 

---

### Annotation Summary Graphs

Annotation summary charts are a quick visual summary of various gene counts: CDS count, Total gene count, Pseudogene count and Non-CDS gene count.

Each of these is shown as a _histogram_ to reveal the overall pattern across selected assemblies. However, histograms can sometimes hide the outliers—especially when working with thousands of genomes. Thus, right above each histogram, there's a _violin plot_ that shows the data distribution more intuitively, including those rare and may be interesting extremes.

As similar to others,
* Use the *range sliders* above the plots to filter values.
* Uncheck assemblies without respective annotation data using the checkbox.

![Annotation summary](https://github.com/prekijpatel/MetaMiner/blob/main/img/CDS%20SS.png)


This should help in gauging the general trends in gene content and catch extreme values that may signal errors or unique biology.

---

### **Bioproject and Biosample Filters**

Next, there are two simple text filters:

* **Bioproject filter**
* **Biosample filter**

Just type in one or more keywords (separated by commas), and the dashboard will search for relevant entries. The filtered list of isolates will appear right below.

> For example, if you're looking for projects that include *MDR* (multi-drug resistant) isolates, simply type `MDR` into the **Bioproject** filter. You’ll see those projects selected that matched your search.

![Text Filters](https://github.com/prekijpatel/MetaMiner/blob/main/img/BioProject%20BioSample%20Filter%20SS.png)

These filters are particularly helpful when narrowing down large datasets to focus on specific projects or sample types.

---

### **Treemap for Normalized Isolation Sources**

The final visualization in the dashboard is a [treemap](https://plotly.com/python/treemaps/), designed to help you explore the hierarchical structure of normalized _isolation source_ data.

Each rectangle in the treemap represents a category or sub-category(e.g., *Animal > Livestock > Cattle*), and the size reflects the number of assemblies in that group. You can interactively _drill in and out_ 🔎 of these levels by clicking on the rectangles, making it easier to understand the structure and distribution of the data.

This component is integrated with _four multi-select dropdown menus_ located nearby. Once you identify the categories you're interested in from the treemap, you can select those specific terms in the dropdowns to filter the assemblies accordingly.

Additionally, you can also filter based on the softmax confidence provided by classifier for each level.

![Tree Map](
<img width="1890" height="1012" alt="image" src="https://github.com/user-attachments/assets/77abbf6c-d3bf-45b6-b0d8-bd660caaa82e" />
)

---