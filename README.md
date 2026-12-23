### Hi, I'm Sebastian 👋

Head of Platform and Data Engineering at [Cardo AI](https://cardoai.com). I build data platforms on Kubernetes and AWS, mostly with Trino, Spark, Airflow, Kafka, Iceberg and Delta Lake. Before that I did a PhD and a postdoc in Information Engineering at the University of Padua, working on protein docking, HPC and clinical machine learning.

**What I work on**

- Trino at scale on EKS: spot workers, Karpenter node pools on local NVMe, KEDA autoscaling, query retries and spill to disk, Trino Gateway
- Lakehouses on S3 with Iceberg, Delta Lake and the AWS Glue Data Catalog, fed by Postgres CDC through Kafka and Debezium
- Multi-account AWS with Terraform, GitOps with ArgoCD, observability with the Grafana LGTM stack

**Open source**

I contribute upstream to the projects I run in production:

- [trinodb/charts](https://github.com/trinodb/charts/pulls?q=is%3Apr+author%3Asdaberdaku+is%3Amerged): KEDA worker autoscaling, graceful worker shutdown, NetworkPolicy, the JMX exporter, and PDBs, lifecycle hooks, rollout strategies and Gateway API routes for Trino Gateway. Nominated as a Trino Champion in 2024 for this work.
- [trinodb/trino](https://github.com/trinodb/trino/pulls?q=is%3Apr+author%3Asdaberdaku+is%3Amerged): Delta Lake connector fixes (transaction conflict retries, `_delta_log` caching), an Iceberg connector fix for filters on `fixed` columns, a SQL routine compiler fix and a correctness fix for dynamic filters with `IS NOT DISTINCT FROM`
- [apache/airflow](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3Asdaberdaku+is%3Amerged): AWS STS region support for the HashiCorp Vault provider; templated `conn_id` and `config_kwargs` in `@task.pyspark`; in the Helm chart, a liveness-probe `terminationGracePeriodSeconds` for Celery workers and a separate image per Celery worker set

**Projects**

| Project | What it does |
| --- | --- |
| [kafka2delta](https://github.com/sdaberdaku/kafka2delta) | Streams Kafka topics into Delta Lake tables. On [PyPI](https://pypi.org/project/kafka2delta/). |
| [nodereaper](https://github.com/sdaberdaku/nodereaper) | Removes empty and unhealthy Kubernetes nodes when autoscalers fail to scale down |
| [keda-trino-scaler](https://github.com/sdaberdaku/keda-trino-scaler) | KEDA external scaler that scales Trino workers, or any other workload, on the result of a Trino query. Image and Helm chart on [GHCR](https://github.com/sdaberdaku/keda-trino-scaler/pkgs/container/keda-trino-scaler). |
| [gluecat](https://github.com/sdaberdaku/gluecat) | Spark catalog plugin for the AWS Glue Data Catalog: one Glue catalog ID and IAM role per Spark catalog, Delta Lake tables, no Hive client. On [Maven Central](https://central.sonatype.com/search?q=io.github.sdaberdaku.gluecat). |
| [aws-glue-data-catalog-spark-client](https://github.com/sdaberdaku/aws-glue-data-catalog-spark-client) | Lets Apache Spark, including Spark 4, use the AWS Glue Data Catalog as its metastore |
| [spark-with-glue](https://github.com/sdaberdaku/spark-with-glue) | Apache Spark Docker image with Glue metastore support built in |
| [spark-images](https://github.com/sdaberdaku/spark-images) | Apache Spark 3.5 to 4.3 images for Python 3.11 to 3.15, amd64 and arm64, on [GHCR](https://github.com/sdaberdaku/spark-images/pkgs/container/spark) |
| [spark-connect-chart](https://github.com/sdaberdaku/spark-connect-chart) | Helm chart for a Spark Connect server on the stock Apache Spark images, tested on kind with a PySpark client and released on its own for each new Spark version. On [GHCR](https://github.com/sdaberdaku/spark-connect-chart/pkgs/container/charts%2Fspark-connect). |
| [charts](https://github.com/sdaberdaku/charts) | Helm charts for Spark Connect, Spark History Server, Trino, Karpenter and Kyverno |
| [pysparkonk8s](https://github.com/sdaberdaku/pysparkonk8s) | Airflow provider that runs `@task.pyspark` tasks as Spark drivers on Kubernetes, with executor pods created and removed per task. On [PyPI](https://pypi.org/project/airflow-provider-pysparkonk8s/). |
| [wkNNMI](https://cran.r-project.org/package=wkNNMI) | R package on CRAN for mutual-information-weighted k-NN imputation |
| [baggage-conveyor-assignment](https://github.com/sdaberdaku/baggage-conveyor-assignment) | Assigns arriving flights to airport baggage reclaim conveyors with a mixed-integer model (OR-Tools) |

**Talks and writing**

- Trino Summit 2024: *Optimizing Trino on Kubernetes* ([slides](https://sdaberdaku.github.io/optimizing-trino-on-k8s/))

Articles on [Medium](https://medium.com/@sebastiandaberdaku):

- [A KEDA scaler for Trino](https://itnext.io/a-keda-scaler-for-trino-9994ce45dabb)
- [Running Airflow’s Celery workers on SQS instead of Redis](https://itnext.io/running-airflows-celery-workers-on-sqs-instead-of-redis-cf4865ca0845)
- [A Helm chart for Spark Connect on Kubernetes](https://itnext.io/a-helm-chart-for-spark-connect-on-kubernetes-e3d6aefc6b74)
- [Spark images for the Python your driver runs](https://itnext.io/spark-images-for-the-python-your-driver-runs-3878cae6aecd)
- [One Spark cluster per Airflow task on Kubernetes](https://itnext.io/one-spark-cluster-per-airflow-task-on-kubernetes-afdc7acf4fb7)
- [Streaming hundreds of Postgres tables into Delta Lake with one Spark query per database](https://itnext.io/streaming-hundreds-of-postgres-tables-into-delta-lake-with-one-spark-query-per-database-08983ddddfd6)
- [AWS Glue for Spark and Delta Lake without the Hive client](https://itnext.io/aws-glue-for-spark-and-delta-lake-without-the-hive-client-61c29e4db39d)
- [What ten months of deleting idle nodes taught us about Karpenter](https://itnext.io/what-ten-months-of-deleting-idle-nodes-taught-us-about-karpenter-df79f445b02d)
- [Taming noisy neighbours in a multi-tenant Trino cluster](https://medium.com/towards-data-engineering/taming-noisy-neighbours-in-a-multi-tenant-trino-cluster-d34b98d42305)
- [Trino on Kubernetes, two years after my Trino Summit talk](https://medium.com/towards-data-engineering/trino-on-kubernetes-two-years-after-my-trino-summit-talk-e8a41db8486e)
- [Running Trino workers on spot instances](https://itnext.io/running-trino-workers-on-spot-instances-29ab409ed5ae)
- [Upgrading Trino on Kubernetes with blue/green clusters](https://itnext.io/upgrading-trino-on-kubernetes-with-blue-green-clusters-62adf8e15ab1)
- [Blocking partial clears in Airflow 2 and 3](https://medium.com/towards-data-engineering/blocking-partial-clears-in-airflow-2-and-3-e6b54111dd4f)
- [A modern approach to testing Airflow DAGs in Airflow 3](https://medium.com/towards-data-engineering/a-modern-approach-to-testing-airflow-dags-in-airflow-3-c6912c493396)
- [Free TLS for internal services on AWS](https://itnext.io/free-tls-for-internal-services-on-aws-34550740ed15)
- [Enabling AWS Glue support in Apache Spark 4](https://medium.com/towards-data-engineering/enabling-aws-glue-support-in-apache-spark-4-2c1fca7a7149)
- [Centralized AWS CloudWatch log collection to S3](https://medium.com/towards-data-engineering/centralized-aws-cloudwatch-log-collection-to-s3-7f66a066b48b)
- [Exploring the Machine Learning capabilities of Trino](https://medium.com/towards-data-engineering/exploring-the-machine-learning-capabilities-of-trino-b35a43a2b1d6)
- [Testing Apache Airflow DAGs locally with Testcontainers and LocalStack](https://medium.com/towards-data-engineering/testing-apache-airflow-dags-locally-with-testcontainers-and-localstack-6bca9ff62d61)
- [Building a custom Apache Spark Docker image with AWS Glue Data Catalog support as metastore](https://medium.com/towards-data-engineering/building-a-custom-apache-spark-docker-image-with-aws-glue-data-catalog-support-as-metastore-95ef9a709794)
- [Performing Delta Table operations in PySpark with Spark Connect](https://medium.com/towards-data-engineering/performing-delta-table-operations-in-pyspark-with-spark-connect-3925b08d4766)

**Research**

400+ citations, h-index 10. Papers in *Bioinformatics*, *BMC Bioinformatics*, *Journal of Neurology*, *Machine Learning*, *BMC Medical Informatics and Decision Making*, *The Journal of Supercomputing* and *The International Journal of High Performance Computing Applications*, plus a European patent application on predicting ALS progression (grant intended). Code for protein surfaces and interfaces: [VoxSurfMPI](https://github.com/sdaberdaku/VoxSurfMPI), [VoxMeshSurfOpenMP](https://github.com/sdaberdaku/VoxMeshSurfOpenMP), [PoCavEDT](https://github.com/sdaberdaku/PoCavEDT), [PPIprediction](https://github.com/sdaberdaku/PPIprediction), [AntibodyInterfacePrediction](https://github.com/sdaberdaku/AntibodyInterfacePrediction), [HSS-PPI](https://github.com/sdaberdaku/hss-ppi). Clinical data imputation: [icu-lab-imputation](https://github.com/sdaberdaku/icu-lab-imputation), [als-registry-imputation](https://github.com/sdaberdaku/als-registry-imputation). Metagenomics: [sbv-improver-medic](https://github.com/sdaberdaku/sbv-improver-medic), one of the three winning entries of the sbv IMPROVER MEDIC challenge.

**Elsewhere:** [Resume](https://sdaberdaku.github.io/resume/) · [LinkedIn](https://www.linkedin.com/in/sebastian-daberdaku/) · [Medium](https://medium.com/@sebastiandaberdaku) · [Google Scholar](https://scholar.google.com/citations?user=XpyjCaUAAAAJ) · [ORCID](https://orcid.org/0000-0003-0544-1465)
