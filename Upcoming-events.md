================
Sprint planning
================

scikit-learn / PySpark integration sprint - Friday 14 February 2014
===================================================================

Cloudera offered to host a coding sprint at their SF offices right after Strataconf 2014: 

http://strataconf.com/strata2014/

**Location**

    Cloudera
    433 California Street
    San Francisco, CA

We can start at 9.30am, the sprint room is on the 6th floor.

**Objectives**

The goal is to prototype some PySpark + scikit-learn integration layer as a new project on github in the spirit of this example gist by @MLnick:

https://gist.github.com/MLnick/4707012

We plan to limit the attendance to ~10 people to make sure that we stay focused on that scope.

**Prerequisites**

- strong coding experience with Apache Spark & PySpark and prior experience with NumPy, scikit-learn or familiarity with ML concepts (feature extraction, model fitting, parameter tuning via cross-validation, building ensembles...)

or:

- strong coding experience with scikit-learn and prior experience with Spark and PySpark.

**Resources**

For sklearners here are some resources to learn about PySpark:

- Video presentation of PySpark by Josh Rosen: http://www.youtube.com/watch?v=xc7Lc8RA8wE
- PySpark - programming guide: http://spark.incubator.apache.org/docs/latest/python-programming-guide.html
- Wiki page on PySpark internals: https://cwiki.apache.org/confluence/display/SPARK/PySpark+Internals

**Ideas for Projects / Goals**

- Parsing & feature extraction (e.g. svmllight to RDD parsing: https://gist.github.com/MLnick/7880766)
- Flesh out the linear models PoC above into something more production-ready
- Distributed cross-validation (e.g. a version of cross-validation for online learning that trains all models in parallel with the same data)
- Integrating scikit-learn pipelines into Spark
- Training models in parallel for boosting / ensembles (e.g. for decision trees: [this blog post](http://cornercases.wordpress.com/2013/10/23/example-python-machine-learning-algorithm-on-spark/) and [this gist](https://gist.github.com/wpm/6454814) 

**List of people planning to attend the coding sprint**

- Olivier Grisel @ogrisel (scikit-learn contributor, I played a bit with Spark and PySpark in local mode)
- Horia Margarit @margarit (data scientist, I'm combining scikit-learn and PySpark into my work pipeline)
- Sandy Ryza (Hadoop committer now working on Spark, experience with scikit-learn and playing with PySpark)
- Josh Rosen (Spark committer, original author of PySpark)
- Jey Kottalam @jey (PySpark contributor, quasi-ML guy, currently at UC Berkeley AMPLab)
- Nick Pentreath @MLnick - attending remotely at this stage (Spark committer, experience with scikit-learn and machine learning)
- Fred Mailhot @fmailhot (ML/NLP, sklearn experience, playing w/ PySpark, integrating Spark/Sklearn at work)
- Stoney Vintson @castillonis (ML, NLP scikit-learn, NLTK, PySpark )
- Uri Laserson @laserson (experience with scikit-learn, playing with PySpark)
- Jeremy Freeman @thefreemanlab (computational neuroscientist, developing ML-style analysis [library](http://github.com/freeman-lab/thunder) in PySpark)
- Mohitdeep Singh ( Experience with scikit-learn, ramping up on spark/pyspark, currently Research Scientist - Intel Labs)
- Matei Zaharia @mateiz (Databricks; can only come late afternoon)
- Ahir Reddy @ahirreddy (Databricks)
- Diana Hu @sdhu (scikit-learn experience, and tested spark and pyspark, currently Data Scientist - Intel Media)
- [Please add your name here - github account required]

[[Past sprints]]