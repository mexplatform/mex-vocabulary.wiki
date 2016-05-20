**LOG4MEX** provides rich metadata about machine learning experiments, both machine-readable and human-readable<sup>1</sup> format at same time! Experiments now can be easily compared, regardless ML strategy. No need to use frameworks or workflow systems! Check it out!  

![experiment](http://dne5.com/mex/imagens/mex_experiment.png)

> An ``Experiment`` is divided into ``n`` ``Experiment Configurations``, each of that consisting into different dimensions of analysis (e.g.: ``Datasets``, ``Hardware Environments``, ``Features``, etc.) 

![experimentconf](http://dne5.com/mex/imagens/mex_experiment_conf.png)

> Each ``Experiment Configuration`` contains one or more ``Executions``.  

![exec](http://dne5.com/mex/imagens/mex_overall_execution.png)

Following, we introduce some use cases which have been benefiting from its usage. 

### FOX
***
[FOX](https://github.com/AKSW/FOX) is a highly accurate open-source framework for named entity recognition. We used ``LOG4MEX`` to export the ML outputs of its experiment, minimising the drawbacks of not having a more refined schemata. Instead of trawling through the [directory structure](https://github.com/AKSW/FOX/blob/master/evaluation/evaluation.zip) (more than 20.000 files in about 5GB of uncompressed data) and make suppositions, SPARQL queries comes into play as a most elegant and fast solution to extract information.

![Fox architecture](http://www.dne5.com/mex/architecture.png)

Figure above depicts an excerpt of code for the generated metadata file. Researchers are able to intuitively understand and absorb the relation of the variables existing along experiment configurations.

**Give me all algorithms which were measured by F-measure.**

    PREFIX  mexcore:  <http://mex.aksw.org/mex-core#>
    PREFIX  mexperf:  <http://mex.aksw.org/mex-perf#>
    PREFIX  mexalgo:  <http://mex.aksw.org/mex-algo#>
    PREFIX  prov:     <http://www.w3.org/ns/prov#>
    PREFIX  rdfs:     <http://www.w3.org/2000/01/rdf-schema#>

    SELECT DISTINCT ?ExecutionID ?Algorithm ?Performance ?fMeasure WHERE {
      ?execution prov:used ?alg;
                 prov:id ?ExecutionID.
      ?Performance prov:wasGeneratedBy  ?execution.
      ?Performance mexperf:f1Measure ?fMeasure.
      ?alg a mexalgo:Algorithm.
      ?alg rdfs:label ?Algorithm.
    } 
    ORDER BY DESC (?fMeasure)
    LIMIT 30

Result: 


<table class="sparql" border="1">
  <tr>
    <th>ExecutionID</th>
    <th>Algorithm</th>
    <th>Performance</th>
    <th>fMeasure</th>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D44"</td>
    <td>"BaggingJ48"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D44_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D44_cf_1_-568657719</a></td>
    <td>0.9968</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D24"</td>
    <td>"Logistic Model Trees"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D24_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D24_cf_1_-568657719</a></td>
    <td>0.9968</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D16"</td>
    <td>"Random Forest"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D16_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D16_cf_1_-568657719</a></td>
    <td>0.9968</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D64"</td>
    <td>"Multilayer Perceptron"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D64_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D64_cf_1_-568657719</a></td>
    <td>0.9967</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D68"</td>
    <td>"Decision Table"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D68_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D68_cf_1_-568657719</a></td>
    <td>0.9966</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D60"</td>
    <td>"Functional Trees"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D60_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D60_cf_1_-568657719</a></td>
    <td>0.9966</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D40"</td>
    <td>"J48"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D40_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D40_cf_1_-568657719</a></td>
    <td>0.9965</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D28"</td>
    <td>"Ada BoostM1"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D28_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D28_cf_1_-568657719</a></td>
    <td>0.9965</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D56"</td>
    <td>"Support Vector Machines"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D56_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D56_cf_1_-568657719</a></td>
    <td>0.9964</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D76"</td>
    <td>"Logistic Regression"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D76_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D76_cf_1_-568657719</a></td>
    <td>0.9962</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D52"</td>
    <td>"Additive Logistic Regression"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D52_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D52_cf_1_-568657719</a></td>
    <td>0.996</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D4"</td>
    <td>"NER STANFORD"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D4_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D4_cf_1_-568657719</a></td>
    <td>0.9959</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D36"</td>
    <td>"Class Level Voting"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D36_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D36_cf_1_-568657719</a></td>
    <td>0.9957</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D8"</td>
    <td>"Sequential Minimal Optimization"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D8_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D8_cf_1_-568657719</a></td>
    <td>0.9957</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D12"</td>
    <td>"Naive Bayes"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D12_cf_1_-568657719">mea_clas_C0_MEX_EXEC_D12_cf_1_-568657719</a></td>
    <td>0.9954</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D60"</td>
    <td>"Functional Trees"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D60_cf_1_-567674523">mea_clas_C0_MEX_EXEC_D60_cf_1_-567674523</a></td>
    <td>0.9945</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D24"</td>
    <td>"Logistic Model Trees"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D24_cf_1_-567674523">mea_clas_C0_MEX_EXEC_D24_cf_1_-567674523</a></td>
    <td>0.9945</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D44"</td>
    <td>"BaggingJ48"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D44_cf_1_-567674523">mea_clas_C0_MEX_EXEC_D44_cf_1_-567674523</a></td>
    <td>0.9945</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D28"</td>
    <td>"Ada BoostM1"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D28_cf_1_-567674523">mea_clas_C0_MEX_EXEC_D28_cf_1_-567674523</a></td>
    <td>0.9945</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D40"</td>
    <td>"J48"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D40_cf_1_-567674523">mea_clas_C0_MEX_EXEC_D40_cf_1_-567674523</a></td>
    <td>0.9945</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D16"</td>
    <td>"Random Forest"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D16_cf_1_-567674523">mea_clas_C0_MEX_EXEC_D16_cf_1_-567674523</a></td>
    <td>0.9944</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D64"</td>
    <td>"Multilayer Perceptron"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D64_cf_1_-567674523">mea_clas_C0_MEX_EXEC_D64_cf_1_-567674523</a></td>
    <td>0.9944</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D68"</td>
    <td>"Decision Table"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D68_cf_1_-567674523">mea_clas_C0_MEX_EXEC_D68_cf_1_-567674523</a></td>
    <td>0.9944</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D60"</td>
    <td>"Functional Trees"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D60_cf_1_-567554490">mea_clas_C0_MEX_EXEC_D60_cf_1_-567554490</a></td>
    <td>0.9943</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D24"</td>
    <td>"Logistic Model Trees"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D24_cf_1_-567554490">mea_clas_C0_MEX_EXEC_D24_cf_1_-567554490</a></td>
    <td>0.9943</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D28"</td>
    <td>"Ada BoostM1"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D28_cf_1_-567554490">mea_clas_C0_MEX_EXEC_D28_cf_1_-567554490</a></td>
    <td>0.9943</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D40"</td>
    <td>"J48"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D40_cf_1_-567554490">mea_clas_C0_MEX_EXEC_D40_cf_1_-567554490</a></td>
    <td>0.9943</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D56"</td>
    <td>"Support Vector Machines"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D56_cf_1_-567674523">mea_clas_C0_MEX_EXEC_D56_cf_1_-567674523</a></td>
    <td>0.9943</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D44"</td>
    <td>"BaggingJ48"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D44_cf_1_-567554490">mea_clas_C0_MEX_EXEC_D44_cf_1_-567554490</a></td>
    <td>0.9942</td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D64"</td>
    <td>"Multilayer Perceptron"</td>
    <td><a href="http://mex.aksw.org/examples/mea_clas_C0_MEX_EXEC_D64_cf_1_-567554490">mea_clas_C0_MEX_EXEC_D64_cf_1_-567554490</a></td>
    <td>0.9942</td>
  </tr>
</table>

**Give me the best precision achieved by a given algorithm perfomed over dataset called News*.**

    PREFIX  mexcore:  <http://mex.aksw.org/mex-core#>
    PREFIX  mexperf:  <http://mex.aksw.org/mex-perf#>
    PREFIX  mexalgo:  <http://mex.aksw.org/mex-algo#>
    PREFIX  prov:     <http://www.w3.org/ns/prov#>
    PREFIX  rdfs:     <http://www.w3.org/2000/01/rdf-schema#>
    SELECT DISTINCT ?ExecutionID ?Algorithm ?precision ?execution WHERE {
      ?execution prov:wasInformedBy ?conf.
      ?execution prov:id ?ExecutionID.
      ?conf prov:used ?dataset.
      ?dataset dcterms:title "News*".
      ?perfn prov:wasGeneratedBy  ?execution.
      ?perfn mexperf:precision ?precision.
      ?execution prov:used ?alg.
      ?alg a mexalgo:Algorithm.
      ?alg rdfs:label ?Algorithm.
      ?alg rdf:type ?algn.
     } 
    ORDER BY DESC (?precision)
    LIMIT 30

Result: 


<table class="sparql" border="1">
  <tr>
    <th>ExecutionID</th>
    <th>Algorithm</th>
    <th>precision</th>
    <th>execution</th>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D12"</td>
    <td>"Naive Bayes"</td>
    <td>0.9842</td>
    <td><a href="http://mex.aksw.org/examples/exe_12_cf_1_-568620203">exe_12_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D20"</td>
    <td>"Simple Voting"</td>
    <td>0.9833</td>
    <td><a href="http://mex.aksw.org/examples/exe_20_cf_1_-568620203">exe_20_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D32"</td>
    <td>"NER ILLINOIS EXTENDED"</td>
    <td>0.9785</td>
    <td><a href="http://mex.aksw.org/examples/exe_32_cf_1_-568620203">exe_32_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D16"</td>
    <td>"Random Forest"</td>
    <td>0.9768</td>
    <td><a href="http://mex.aksw.org/examples/exe_16_cf_1_-568620203">exe_16_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D44"</td>
    <td>"BaggingJ48"</td>
    <td>0.9765</td>
    <td><a href="http://mex.aksw.org/examples/exe_44_cf_1_-568620203">exe_44_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D64"</td>
    <td>"Multilayer Perceptron"</td>
    <td>0.9752</td>
    <td><a href="http://mex.aksw.org/examples/exe_64_cf_1_-568620203">exe_64_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D60"</td>
    <td>"Functional Trees"</td>
    <td>0.9751</td>
    <td><a href="http://mex.aksw.org/examples/exe_60_cf_1_-568620203">exe_60_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D24"</td>
    <td>"Logistic Model Trees"</td>
    <td>0.9744</td>
    <td><a href="http://mex.aksw.org/examples/exe_24_cf_1_-568620203">exe_24_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D28"</td>
    <td>"Ada BoostM1"</td>
    <td>0.9743</td>
    <td><a href="http://mex.aksw.org/examples/exe_28_cf_1_-568620203">exe_28_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D40"</td>
    <td>"J48"</td>
    <td>0.974</td>
    <td><a href="http://mex.aksw.org/examples/exe_40_cf_1_-568620203">exe_40_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D36"</td>
    <td>"Class Level Voting"</td>
    <td>0.9731</td>
    <td><a href="http://mex.aksw.org/examples/exe_36_cf_1_-568620203">exe_36_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D8"</td>
    <td>"Sequential Minimal Optimization"</td>
    <td>0.9727</td>
    <td><a href="http://mex.aksw.org/examples/exe_8_cf_1_-568620203">exe_8_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D56"</td>
    <td>"Support Vector Machines"</td>
    <td>0.9722</td>
    <td><a href="http://mex.aksw.org/examples/exe_56_cf_1_-568620203">exe_56_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D76"</td>
    <td>"Logistic Regression"</td>
    <td>0.9716</td>
    <td><a href="http://mex.aksw.org/examples/exe_76_cf_1_-568620203">exe_76_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D52"</td>
    <td>"Additive Logistic Regression"</td>
    <td>0.9715</td>
    <td><a href="http://mex.aksw.org/examples/exe_52_cf_1_-568620203">exe_52_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D72"</td>
    <td>"NER BALIE"</td>
    <td>0.9571</td>
    <td><a href="http://mex.aksw.org/examples/exe_72_cf_1_-568620203">exe_72_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D48"</td>
    <td>"NER OPEN NLP"</td>
    <td>0.9565</td>
    <td><a href="http://mex.aksw.org/examples/exe_48_cf_1_-568620203">exe_48_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D68"</td>
    <td>"Decision Table"</td>
    <td>0.8743</td>
    <td><a href="http://mex.aksw.org/examples/exe_68_cf_1_-568620203">exe_68_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D4"</td>
    <td>"NER STANFORD"</td>
    <td>0.8279</td>
    <td><a href="http://mex.aksw.org/examples/exe_4_cf_1_-568620203">exe_4_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D75"</td>
    <td>"Logistic Regression"</td>
    <td>0.8262</td>
    <td><a href="http://mex.aksw.org/examples/exe_75_cf_1_-568620203">exe_75_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D35"</td>
    <td>"Class Level Voting"</td>
    <td>0.8034</td>
    <td><a href="http://mex.aksw.org/examples/exe_35_cf_1_-568620203">exe_35_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D51"</td>
    <td>"Additive Logistic Regression"</td>
    <td>0.8011</td>
    <td><a href="http://mex.aksw.org/examples/exe_51_cf_1_-568620203">exe_51_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D63"</td>
    <td>"Multilayer Perceptron"</td>
    <td>0.7956</td>
    <td><a href="http://mex.aksw.org/examples/exe_63_cf_1_-568620203">exe_63_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D19"</td>
    <td>"Logistic Regression"</td>
    <td>0.7789</td>
    <td><a href="http://mex.aksw.org/examples/exe_19_cf_1_1523859061">exe_19_cf_1_1523859061</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D2"</td>
    <td>"Additive Logistic Regression"</td>
    <td>0.7748</td>
    <td><a href="http://mex.aksw.org/examples/exe_2_cf_1_1523859061">exe_2_cf_1_1523859061</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D47"</td>
    <td>"NER OPEN NLP"</td>
    <td>0.7651</td>
    <td><a href="http://mex.aksw.org/examples/exe_47_cf_1_-568620203">exe_47_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D7"</td>
    <td>"BaggingJ48"</td>
    <td>0.7619</td>
    <td><a href="http://mex.aksw.org/examples/exe_7_cf_1_1523859061">exe_7_cf_1_1523859061</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D59"</td>
    <td>"Functional Trees"</td>
    <td>0.7609</td>
    <td><a href="http://mex.aksw.org/examples/exe_59_cf_1_-568620203">exe_59_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D67"</td>
    <td>"Decision Table"</td>
    <td>0.7559</td>
    <td><a href="http://mex.aksw.org/examples/exe_67_cf_1_-568620203">exe_67_cf_1_-568620203</a></td>
  </tr>
  <tr>
    <td>"C0_MEX_EXEC_D17"</td>
    <td>"Functional Trees"</td>
    <td>0.7547</td>
    <td><a href="http://mex.aksw.org/examples/exe_17_cf_1_1523859061">exe_17_cf_1_1523859061</a></td>
  </tr>
</table>

**Give me the sampling method used by a given execution.**

    PREFIX  mexcore:  <http://mex.aksw.org/mex-core#>
    PREFIX  mexperf:  <http://mex.aksw.org/mex-perf#>
    PREFIX  mexalgo:  <http://mex.aksw.org/mex-algo#>
    PREFIX  prov:     <http://www.w3.org/ns/prov#>
    PREFIX  rdfs:     <http://www.w3.org/2000/01/rdf-schema#>
    SELECT DISTINCT ?execution ?sampling ?folds ?sequential ?testSize ?trainSize WHERE {
      ?execution prov:wasInformedBy ?conf.
      ?conf prov:used ?sampling.
      ?sampling mexcore:folds ?folds.
      ?sampling mexcore:sequential ?sequential.
      ?sampling mexcore:testSize ?testSize.
      ?sampling mexcore:trainSize ?trainSize.
      } 
    ORDER BY ASC (?execution)
    LIMIT 10

Result: 

<table class="sparql" border="1">
  <tr>
    <th>execution</th>
    <th>sampling</th>
    <th>folds</th>
    <th>sequential</th>
    <th>testSize</th>
    <th>trainSize</th>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_-567554490">exe_10_cf_1_-567554490</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_-567554490">sm_cf_1_-567554490</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_-567674523">exe_10_cf_1_-567674523</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_-567674523">sm_cf_1_-567674523</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_-568593294">exe_10_cf_1_-568593294</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_-568593294">sm_cf_1_-568593294</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_-568620203">exe_10_cf_1_-568620203</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_-568620203">sm_cf_1_-568620203</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_-568657719">exe_10_cf_1_-568657719</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_-568657719">sm_cf_1_-568657719</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_1522910486">exe_10_cf_1_1522910486</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_1522910486">sm_cf_1_1522910486</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_1522910578">exe_10_cf_1_1522910578</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_1522910578">sm_cf_1_1522910578</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_1523859061">exe_10_cf_1_1523859061</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_1523859061">sm_cf_1_1523859061</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_1523891668">exe_10_cf_1_1523891668</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_1523891668">sm_cf_1_1523891668</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
  <tr>
    <td><a href="http://mex.aksw.org/examples/exe_10_cf_1_1524581609">exe_10_cf_1_1524581609</a></td>
    <td><a href="http://mex.aksw.org/examples/sm_cf_1_1524581609">sm_cf_1_1524581609</a></td>
    <td>"10"</td>
    <td>"true"</td>
    <td>"0.1"</td>
    <td>"0.9"</td>
  </tr>
</table>

### SML-Bench
***
<a href="http://aksw.org/Projects/SMLBench.html">SML-Bench</a> is a benchmark framework for inductive learning tools.
It currently supports ILP systems like <a href="http://www.cs.ox.ac.uk/activities/machinelearning/Aleph/">Aleph</a>, <a href="http://www.doc.ic.ac.uk/~shm/progol.html">Progol</a> and the <a href="http://www.doc.ic.ac.uk/~jcs06/GILPS/">GILPS</a> implementations, as well as tools for learning on OWL-based ontologies, like the <a href="http://dl-learner.org">DL-Learner</a>.
SML-Bench is easily extensible with further systems or own prototypes and comes with a set of pre-defined learning scenarios.
These scenarios define the dataset to learn on, positive and negative examples to inductively derive new knowledge from, and tool settings.
</p>
<p>
To make benchmark results better comparable and also to be able to load and share 'blueprints' for benchmark setups, a MEX import and output feature was added.
The generation of RDF data describing a benchmark run is established by LOG4MEX annotations inside the SML-Bench Java code.
As an alternative to a (flat) configuration file, an existing MEX benchmark description can be used to configure SML-Bench.
A MEX description of a benchmark run comprises the specification of the assessed tools, their configured parameters and the algorithms they are based on using the <a href="http://mex.aksw.org/mex-algo#">mex-algo vocabulary</a>.
The configuration of the SML-Bench framework is done using elements from <a href="http://mex.aksw.org/mex-core#">mex-core</a> which describe aspects like the overall maximum execution time, the positive and negative examples used, the actual dataset and the utilized hardware.
<a href="http://mex.aksw.org/mex-perf#">mex-perf</a> was used to express the actual benchmarking results, e.g. the accuracy, F-score values achieved by the benchmarked inductive learning systems, as well as possible failures, e.g. due to timeouts. Following, we highlight an excerpt of SML integrated with LOG4MEX.
</p>

```java 
...
Configuration res = log.getValidationResults(scenarioSystem, fold);

		if (res.containsKey(BenchmarkLog.tp) &&
				res.containsKey(BenchmarkLog.fp) &&
				res.containsKey(BenchmarkLog.tn) &&
				res.containsKey(BenchmarkLog.fn)) {

			int tp = res.getInt(BenchmarkLog.tp);
			int fp = res.getInt(BenchmarkLog.fp);
			int tn = res.getInt(BenchmarkLog.tn);
			int fn = res.getInt(BenchmarkLog.fn);
			mex.Configuration(conf).Execution(exec).addPerformance(
					EnumMeasures.TRUEPOSITIVE, tp);
			mex.Configuration(conf).Execution(exec).addPerformance(
					EnumMeasures.FALSEPOSITIVE, fp);
			mex.Configuration(conf).Execution(exec).addPerformance(
					EnumMeasures.TRUENEGATIVE, tn);
			mex.Configuration(conf).Execution(exec).addPerformance(
					EnumMeasures.FALSENEGATIVE, fn);


			// ----------------- accuracy -----------------
			double sum = (tp + fp + tn + fn);
			if (sum != 0) {
				double acc = (tp + tn) / sum;
				mex.Configuration(conf).Execution(exec).addPerformance(
						EnumMeasures.ACCURACY, acc);
			}

			// ----------------- F-score ------------------
			double prec_denom = tp + fp;
			double rec_denom = tp + fn;

			if (prec_denom != 0 && rec_denom != 0) {
				double precision = tp / (prec_denom);
				double recall = tp /rec_denom;

				if ((precision + recall) > 0) {
					double fscore = 2 * ((precision * recall) / (precision + recall));

					mex.Configuration(conf).Execution(exec).addPerformance(
							EnumMeasures.F1MEASURE, fscore);
				}
			}
		} else {
			mex.Configuration(conf).Execution(exec).addPerformance(EnumMeasures.ERROR, -1);
		}
...
```

### Federated Query Engines
***
A [query](http://mex.aksw.org/mex-core#Execution) that collects [results](http://mex.aksw.org/mex-perf#ExecutionPerformance) from more than one data sources is called **federated query**. The engines that allow executing federated queries are called **federated engines**. In SPARQL endpoint [federation engines evaluation](http://mex.aksw.org/mex-core#Experiment), the [query runtime](http://mex.aksw.org/mex-core#endsAt) is the central [performance measure](http://mex.aksw.org/mex-perf#PerformanceMeasure). In addition, the number of data sources selected, the source selection time, the number of intermediate results, the [precision](http://mex.aksw.org/mex-perf#precision) and [recall](http://mex.aksw.org/mex-perf#recall) are also important measures to pinpoint the limitations of the **federated engines**. 

We have two type of configurations to run the experiments: 1) we specify the specification ([RAM](http://mex.aksw.org/mex-core#memory), [Hard disk](http://mex.aksw.org/mex-core#hdType), [Processor](http://mex.aksw.org/mex-core#cpu), etc..) of all the machines running the SPARQL endpoints, 2) the specification of the machine running the **federation engines**. In this use case, we exported the [LargeRDFBench] (https://github.com/AKSW/largerdfbench) results in to ``mex`` machine readable format. The selected **federated engines** can be directly compared using simple SPARQL queries over ``mex`` results, optimizing the results analysis process.

### Resource2Vec
***
[Resource2Vec](https://github.com/AKSW/Resource2Vec) is a provider of knowledge graph embeddings of RDF datasets. The service comes with a self-contained RESTful API, which can be used online or deployed on a local machine. Given an RDF dataset and a configuration (e.g., desired rank of the output), the backend software transforms the original triple-based into a feature-based dataset in ARFF format and publishes it on [OpenML](http://www.openml.org), a portal for collaborative machine learning backed by a strong, active community.
**Resource2Vec** uses the ``mex`` vocabulary to describe the datasets containing embeddings.

The following is an excerpt of a JSON-LD specification of a **Resource2Vec** dataset.

```json
  {
    "@id" : "this:MC0_MEX_EXEC_D1_1",
    "@type" : [ "mexperf:StatisticalMeasure", "prov:Entity" ],
    "mexperf:processingTime" : 3245,
    "wasInformedBy" : "this:EXECC0_MEX_EXEC_D1"
  }, {
    "@id" : "this:PAR1",
    "@type" : [ "mexcore:HyperParameter", "prov:Entity" ],
    "identifier" : "rank",
    "value" : "2"
  }, {
    "@id" : "this:rescal",
    "@type" : [ "mexalgo:Algorithm", "prov:Entity" ],
    "hasParameterCollection" : "this:PAR1",
    "identifier" : "algorithm1",
    "hasAlgorithmClass" : "mexalgo:TensorFactorization"
  }, {
    "@id" : "this:application",
    "@type" : [ "mexcore:ApplicationContext", "prov:Organization", "prov:Person", "prov:Agent" ],
    "dateCopyrighted" : "2016.05.01 01:31:54 CEST",
    "givenName" : "Tommaso Soru",
    "mbox" : "tsoru@informatik.uni-leipzig.de"
  },
```

### WASOTA
***
![WASOTA](http://www.dne5.com/mex/imagens/wasota.png)

WASOTA [Project Website](http://cirola2000.cloudapp.net:3019/#/home)

### More information
***
* [MEX Project Website](http://aksw.github.io/mexproject/)
* [LOG4MEX Library: How to use it?](https://github.com/AKSW/mexproject/tree/master/log4mex)

[1] - thanks to [lodview](http://lodview.it/)