![Aimal Khan · Applied ML and data engineering · An open notebook overlooking Islamabad](field-notes.png)

I’m Aimal. I build data pipelines and test machine learning models. Lately I’ve been looking at what happens when a model has to run on a laptop, or when most of the training data has incomplete labels.

I work in Python, SQL and PyTorch. I’m open to engineering roles and research collaborations worldwide. [Get in touch on LinkedIn](https://www.linkedin.com/in/aimalkhann/)

## Which model fits in 12 MB?

Give an image classifier **4 ms per image** and the most accurate model in my [ResNet-18 benchmark](https://github.com/aimal-khan/edge-model-compression) misses the deadline. Two smaller models make it.

**[Try different limits in Colab](https://colab.research.google.com/github/aimal-khan/aimal-khan/blob/main/model-budget.ipynb)** · [Read the notebook on GitHub](https://github.com/aimal-khan/aimal-khan/blob/main/model-budget.ipynb)

Try lowering the budget to 10 MB. The notebook uses saved CPU measurements, so you can change the limits without downloading weights or training a model.

INT8 quantization cut both files by about 75%. The image classifier kept its accuracy. The text detector lost nearly five points of macro F1.

| CPU experiment | Model size | Before → after |
| --- | --- | --- |
| [ResNet-18 on CIFAR-10](https://github.com/aimal-khan/edge-model-compression) | 42.70 → 10.71 MB | 83.62% → 83.62% accuracy |
| [MultiSocial++ across 18 languages](https://github.com/aimal-khan/MultiSocial-Plus-Plus#cpu-results) | 1,112.4 → 278.9 MB | 0.8132 → 0.7639 macro F1 |

## KneeWS · When a report says nothing about a tear

My team at FAST-NUCES is building [KneeWS](https://github.com/hunzalasheikh1/kneews) to review knee MRI studies. Only 58 of the 4,407 studies in our training set had complete expert labels. We used multilingual radiology reports to estimate the missing labels.

A report might explicitly rule out a tear or simply say nothing about it. Our [interactive walkthrough](https://github.com/aimal-khan/KneeWS#try-the-walkthrough) lets you change how those two cases count during training.

I proposed [Playwright checks for the Validation and Second Look screens](https://github.com/hunzalasheikh1/kneews/pull/4). You can follow those checks into the [review interface](https://github.com/hunzalasheikh1/kneews/blob/main/web/app/page.tsx) or explore the [research code](https://github.com/hunzalasheikh1/kneews/tree/main/backend/app/research).

## Try a project

- **[Data engineering](https://github.com/aimal-khan/retail-data-warehouse-design#check-the-sample-without-mysql)** · Reconcile 550,068 transactions with a single Python command, then check the totals against the SQL warehouse.
- **[Computer vision](https://github.com/aimal-khan/edge-danger-zone-detector#readme)** · Watch the worker’s feet in the recorded demo. The prototype checks for a helmet when they cross the line.
- **[Network intrusion detection](https://github.com/aimal-khan/deep-learning-nids#test-results)** · Compare five classifiers. XGBoost scored 91.05% on the test set, yet missed 13,820 attacks.

<details>
<summary>More experiments and tools</summary>

- [Review retrieval and text generation](https://github.com/aimal-khan/e-commerce-rag-engine) · [Electricity demand forecasting](https://github.com/aimal-khan/energy-demand-forecasting-ml)
- [Knowledge distillation and architecture search](https://github.com/aimal-khan/edge-distill-nas)
- [PostgreSQL order design](https://github.com/aimal-khan/relational-db-design-case-study) · [Inventory reconciliation](https://github.com/aimal-khan/ecommerce-ops-reconciliation)

</details>
