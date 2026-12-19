![Aimal Khan · Data engineering and applied ML · Islamabad, Pakistan](islamabad.png)

I’m Aimal. I work on applied machine learning and data systems. I like the part where a result looks convincing and you have to figure out whether to trust it.

That’s taken me from checking half a million transactions in a [MySQL warehouse](https://github.com/aimal-khan/retail-data-warehouse-design) to working with my team on a [knee MRI review tool](https://github.com/hunzalasheikh1/kneews). Most of my work is in Python, SQL and PyTorch.

I’m based in Islamabad and open to engineering roles and research collaborations worldwide. [Get in touch on LinkedIn](https://www.linkedin.com/in/aimalkhann/)

## Two models, a quarter of the size

INT8 quantization shrank both models by about 75%. The image classifier kept its accuracy. The multilingual text detector lost nearly five points of macro F1.

| CPU experiment | Model size | Before → after |
| --- | --- | --- |
| [ResNet-18 on CIFAR-10](https://github.com/aimal-khan/edge-model-compression) | 42.70 → 10.71 MB | 83.62% → 83.62% accuracy |
| [MultiSocial++ across 18 languages](https://github.com/aimal-khan/MultiSocial-Plus-Plus#cpu-results) | 1,112.4 → 278.9 MB | 0.8132 → 0.7639 macro F1 |

What caught my eye in the [ResNet benchmark](https://github.com/aimal-khan/edge-model-compression/blob/main/results/full_benchmark_comparison.csv) was how little unstructured pruning helped. Setting nearly half the weights to zero left the file at 42.70 MB and barely changed inference time. Post-training quantization cut it from 9.30 to 3.75 ms per image.

## KneeWS · When a report says nothing about a tear

My team at FAST-NUCES is building [KneeWS](https://github.com/hunzalasheikh1/kneews) to review knee MRI studies. Only 58 of the 4,407 studies in our training set had complete expert labels. We used radiology reports in several languages to fill in the gaps.

A report might explicitly rule out a tear or simply say nothing about it. Our [interactive walkthrough](https://github.com/aimal-khan/KneeWS#try-the-walkthrough) lets you change how those two cases count during training. You can also explore the [review interface](https://github.com/hunzalasheikh1/kneews/blob/main/web/app/page.tsx), [research code](https://github.com/hunzalasheikh1/kneews/tree/main/backend/app/research) and [early experiments](https://github.com/aimal-khan/KneeWS#key-results).

## Try a project

- **[Data engineering](https://github.com/aimal-khan/retail-data-warehouse-design#check-the-sample-without-mysql)** · Reconcile 550,068 transactions with a single Python command, then check the totals against the SQL warehouse.
- **[Computer vision](https://github.com/aimal-khan/edge-danger-zone-detector#readme)** · Watch the worker’s feet in the recorded demo. The prototype checks for a helmet when they cross the line.
- **[Network intrusion detection](https://github.com/aimal-khan/deep-learning-nids#test-results)** · Compare five classifiers and see how XGBoost’s errors break down. It missed 13,820 attacks and raised 1,878 false alarms.

<details>
<summary>More experiments and tools</summary>

- [Review retrieval and text generation](https://github.com/aimal-khan/e-commerce-rag-engine) · [Electricity demand forecasting](https://github.com/aimal-khan/energy-demand-forecasting-ml)
- [Knowledge distillation and architecture search](https://github.com/aimal-khan/edge-distill-nas)
- [PostgreSQL order design](https://github.com/aimal-khan/relational-db-design-case-study) · [Inventory reconciliation](https://github.com/aimal-khan/ecommerce-ops-reconciliation)

</details>
