# Welcome to the Course in Profiling of microbial communities using targeted and shotgun metagenomics

## Programma del corso 

### **Day 1 - Welcome and general Introduction**
<table>
  <tbody>
    <tr>
      <th align="left">Time</th>
      <th align="left">Learning Experience</th>
      <th align="left">Topic</th>
    </tr>
    <tr>
      <td align="left"> 10:00 - 12:00 </td>
      <td align="left"></td>
      <td align="left">Welcome and registration</td>
    </tr>
    <tr>
      <td align="left"> 12:00 - 14:00 </td>
      <td align="left"></td>
      <td align="left">Welcome cocktail</td>
    </tr>
    <tr>
      <td align="left"> 14:00 - 14:30 </td>
      <td align="left"> Lecture </td>
      <td>
        <ul>
          <li>Welcome and short intro on ELIXIR</li>
          <li>Introduction to the course</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td align="left"> 14:30 - 17:30 </td>
      <td align="left"> Lecture </td>
      <td>
        <ul>
          <li>What is metagenomics - metabarcoding vs shotgun</li>
          <li>Intro on sequencing technologies - Second Generation Technologies - Third Generation Technologies</li>
          <li>Introduction to DNA-metabarcoding - Historical notes- Applications: from the gut microbiome to food traceability</li>
        </ul>
      </td>
    </tr>
     <tr>
      <td align="left"> 17:30 - 18:00 </td>
      <td align="left">Hands-On</td>
      <td align="left">Access to virtual machines and upload/download tests of files and folders</td>
    </tr>
  </tbody>
</table>






### **Day 2 - Analysis of microbiome biodiversity through DNA metabarcoding**

<table>
  <tbody>
    <tr>
      <th align="left">Time</th>
      <th align="left">Learning Experience</th>
      <th align="left">Topic</th>
    </tr>
    <tr>
      <td align="left"> 09:00 - 09:45 </td>
      <td align="left"> Lecture </td>
      <td align="left">Amplicon sequencing: Variable regions vs full length</td>
    </tr>
    <tr>
      <td align="left"> 09:45 - 10:30 </td>
      <td align="left">Hands-On</td>
      <td align="left">
      <ul>
          <li>Characteristics of the raw sequencing data</li>
          <li>Data visualization</li>
          <li>Data quality: fastqc/multiqc</li>
          <li>Data import into qiime</li>
          <li>Data pre-processing</li>
        </ul>  
      </td>
    </tr>
    <tr>
      <td align="left"> 10:30 - 11:00 </td>
      <td align="left"></td>
      <td> Coffee Break </td>
    </tr>
    <tr>
      <td align="left"> 11:00 - 12:00 </td>
      <td align="left"> Lecture </td>
      <td>
        <ul>
          <li>Denoising vs OTU-clustering & Chimera removal</li>
          <li>Taxonomic classification: Approaches based on similarity analysis vs Bayesian classifiers</li>
        </ul>
      </td>
    </tr>
     <tr>
      <td align="left"> 12:00 - 13:00 </td>
      <td align="left"> Hands-On </td>
      <td align="left">
      <ul>
          <li>Data Denoising</li>
          <li>Taxonomic classification of data and visualization of relative abundances</li>
        </ul>
        </td>
    </tr>
    <tr>
      <td align="left"> 13:00 - 14:00 </td>
      <td align="left"></td>
      <td> Lunch Break </td>
    </tr>
    <tr>
      <td align="left"> 14:00 - 14:30 </td>
      <td align="left"></td>
      <td> Questions and answers </td>
    </tr>
    <tr>
      <td align="left"> 14:30 - 15:30 </td>
      <td align="left"> Lecture </td>
      <td align="left">
      <ul>
          <li>Theoretical notes on the concept of Diversity and Diversity measures</li>
          <li>Data normalization for Rarefaction and CLR</li>
          <li>Dimensional reduction approaches (PCoA/PCA) and permANOVA tests</li>
          <li>Statistical tests on alpha diversity and beta diversity metrics</li>
          <li>Differential Abundance Analysis</li>
        </ul>
        </td>
    </tr>
    <tr>
      <td align="left"> 15:30 - 17:00 </td>
      <td align="left"> Hands-On </td>
      <td align="left">
      <ul>
          <li>Rarefaction and diversity metrics</li>
          <li>Statistical Comparison</li>
          <li>Differential Abundance Analysis</li>
        </ul>
        </td>
    </tr>
  </tbody>
</table>

### **Day 3 - Artificial Intelligence and the Microbiome**
Time | Learning Experience | Topic
-- | -- | -- 
09:00-10:30 | Lecture |   - - - - 
10:30-11:00 | Coffee Break
11:00-12:30 | Exercise | - - - - 
12:30-13:30 | Lunch Break
13:30-15:00 | Lecture | - - - - -  - - - 
15:00-15:30 | Coffee Break
15:30-17:00 | Exercise | - - Interpretation of results with SHAP- Discussion of the results and comparison with traditional methods

<table>
  <tbody>
    <tr>
      <th align="left">Time</th>
      <th align="left">Learning Experience</th>
      <th align="left">Topic</th>
    </tr>
    <tr>
      <td align="left"> 09:00 - 10:30 </td>
      <td align="left"> Lecture </td>
      <td>
      <ul>
        <li>Fundamentals of Machine Learning and AI</li>
        <li>Introduction to Python for microbiome data analysis</li>
        <li>Types of Machine Learning (Supervised vs Unsupervised)</li>
        <li>Microbiome data and their specificity- Compositional data and log-ratio transformations (clr, ilr, alr)</li>
        <li>Sparsity and over-dispersion problems</li>
        <li>Need for normalization and scalingDimensionality reduction</li>
        <li>PCA, t-SNE, UMAP (advantages and limitations in microbiomic analysis)</li>
        <li>Considerations on normalization, data balancing and cross-validation</li>
      </ul>
      </td>
    </tr>
    <tr>
      <td align="left"> 10:30 - 11:00 </td>
      <td align="left"></td>
      <td> Coffee Break </td>
    </tr>
    <tr>
      <td align="left"> 11:00 - 12:30 </td>
      <td align="left"> Hans-On </td>
      <td>
        <ul>
          <li>Data preprocessing and preparation for ML</li>
          <li>Data import and visualization</li>
          <li>Transformations for compositional data</li>
          <li>Normalization and management of relative abundances</li>
          <li>Implementation of PCA and t-SNE to explore the structure of microbiome data</li>
        </ul>
      </td>
    <tr>
      <td align="left"> 12:30 - 13:30 </td>
      <td align="left"></td>
      <td> Lunch Break </td>
    </tr>
    <tr>
      <td align="left"> 13:00 - 15:00 </td>
      <td align="left"> Lecture </td>
      <td align="left">
      <ul>
          <li>Machine Learning Models and Interpretability</li>
          <li>Machine Learning for the Microbiome</li>
          <li>Classification vs Regression</li>
          <li>Common algorithms: Logistic Regression, Decision Trees, Random Forest, SVM, Gradient Boosting</li>
          <li>Performance evaluation- Accuracy, Precision, Recall, F1-score, AUC-ROC</li>
          <li>Confusion Matrix and importance of the choice of metric</li>
          <li>Explainable AI (XAI) and model interpretability</li>
          <li>(SHAP and LIME) for feature interpretation</li>
          <li>Importance of features and their role in prediction</li>
          <li>XAI applications in the microbiome: identification of relevant microbial markers</li>
        </ul>
        </td>
    </tr>
    <tr>
      <td align="left"> 15:00 - 15:15 </td>
      <td align="left"></td>
      <td> Coffee Break </td>
    </tr>
    <tr>
      <td align="left"> 15:15 - 16:15 </td>
      <td align="left"> Lecture </td>
      <td align="left"> The human microbiome and the Holobiont theory of evolution
Duccio Cavalieri, University of Florence</td>
    </tr>
    <tr>
      <td align="left"> 16:15 - 17:30 </td>
      <td align="left"> Hands-On </td>
      <td align="left">
      <ul>
          <li>Construction and interpretation of an ML model on metagenomic data- Training a classification model on abundance data</li>
          <li>Hyperparameter optimization with cross-validation</li>
          <li>Hyperparameter optimization with cross-validation</li>
          <li>Discussion of the results and comparison with traditional methods</li>
        </ul>
        </td>
    </tr>
  </tbody>
</table>


**Day 4 - Analysis of the taxonomic and functional composition of the microbiome through shotgun metagenomics**
Time | Learning Experience | Topic
-- | -- | -- 
09:00-10:30 | Lecture | Sequencing technologiesBrief introduction to the main analysis techniques:- Taxonomic profiling- Functional profiling- Metagenome assembly and binningComputational tools for metagenomics- operating systems- hardware requests- software tools (nextflow-docker, etc)
10:30-11:00 | Coffee Break
11:00-12:30 | Lecture | Taxonomic and functional profiling using shotgun dataRaw data preprocessing: read filtering and host eliminationTaxonomic profiling:- MetaPhlAn- Kraken2/BrackenFunctional profiling: HUMANNTaxonomic profiling beyond the species level: Strain level analysis- The species concept in bacteria- Genomic variability within the species: strain, genome, pangenome - Strain level profiling: StrainPhlAn
12:30-13:30 | Lunch Break
13:30-15:00 | Hands-On | - MetaPhlAn- Kraken2/Bracken- HUMANN
15:00-15:30 | Coffee Break
15:30-16:00 | Hands-On | StrainPhlAn
16:00-17:00 | Lecture | Metagenome assembly and binning- Binning- Quality measures for MAGs- Dereplication of MAGS- Taxonomic classification of MAGs- Hands On kMetaShot- Functional annotation of MAGs
20:30 | Social Dinner ?

### **Day 5 - Case Studies**
Time | Learning Experience | Topic
-- | -- | -- 
09:00-10:00 | Lecture | The human microbiome and the Holobiont theory of evolutionDuccio Cavalieri, University of Florence
10:00-11:00 | Lecture | The Food MicrobiomeEugenio Parente, University of Basilicata
11:00-11:15 | Coffee Break
11:15-12:15 | Lecture | Living with microbes: The microbiome of the built environment and its implications in human wellbeingAntonia Bruno, University of Milan Bicocca
12:15-13:15 | Lecture | Strain-resolved metagenomics of the human and food microbiomesEdoardo Pasolli, University of Naples
