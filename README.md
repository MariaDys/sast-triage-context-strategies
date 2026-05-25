# Оценка стратегий выбора контекста для LLM-триажа SAST

Курсовая работа, 1 курс магистратуры, ВМК МГУ, кафедра информационной безопасности.

**Автор:** Дыскина Мария Алексеевна  
**Научный руководитель:** Ильюшин Евгений Альбинович  
**2026**

## Описание

Эмпирическое сравнение двух стратегий формирования контекста
для LLM-триажа SAST-срабатываний:

- **Long-Context (LC)** — в промпт подаётся весь файл с срабатыванием
- **Few-Shot RAG** — из векторного индекса извлекаются top-3 семантически
  близких срабатывания с верифицированными вердиктами

Эксперименты проведены на датасете [SASTBENCH v0.1](https://arxiv.org/abs/2601.02941)
с двумя моделями: DeepSeek Chat (V3) и Claude Sonnet 4.5.

## Основные результаты

| Метрика | DeepSeek LC | DeepSeek FS-RAG | Claude LC | Claude FS-RAG |
|---------|-------------|-----------------|-----------|---------------|
| MCC     | 0.045       | **0.275**       | 0.027     | **0.249**     |
| F1      | 0.134       | **0.308**       | 0.182     | **0.318**     |
| Precision | 0.167     | **0.486**       | 0.128     | **0.369**     |
| Recall  | 0.113       | **0.225**       | **0.316** | 0.279         |

Ablation (Random Few-Shot): MCC = −0.007 — случайные примеры
не помогают, подтверждена роль семантического сходства.

## Структура репозитория

```
├── notebooks/
│   ├── sast_fewshot_deepseek.ipynb   # Основной эксп.: DeepSeek Chat
│   └── sast_fewshot_sonnet.ipynb     # Основной эксп.: Claude Sonnet 4.5
├── results/
│   ├── final_results_fewshot_deepseek.json
│   ├── final_results_fewshot_sonnet.json
│   ├── final_results_lc_fewshot_test.json
│   ├── final_results_lc_fewshot_test_sonnet.json
│   ├── final_results_random_fewshot_deepseek.json
│   └── *.png                         # Графики
├── requirements.txt
├── .gitignore
└── README.md
```

## Воспроизведение

### Зависимости

```bash
pip install -r requirements.txt
```

### Датасет

Датасет SASTBENCH v0.1 не включён в репозиторий.
Скачайте `sastbench-v0.1-feb2026.json` из
[оригинального репозитория](https://github.com/RivalSec/SASTBENCH)
и поместите в `sast_data/`.

### API ключи

```bash
export DEEPSEEK_API_KEY="sk-..."     # для DeepSeek Chat
export ANTHROPIC_API_KEY="sk-ant-..."  # для Claude Sonnet 4.5
```

### Запуск

```bash
jupyter notebook notebooks/sast_fewshot_deepseek.ipynb
```

Ноутбуки выполняются последовательно сверху вниз.
Этапы: загрузка датасета → разбиение → клонирование
репозиториев → построение индекса → запуск LC и Few-Shot RAG
→ вычисление метрик.

## Технологии

- **Embedding:** all-MiniLM-L6-v2 (Sentence-Transformers)
- **Векторная БД:** ChromaDB
- **LLM API:** OpenAI-совместимый (DeepSeek), Anthropic (Claude)
- **Метрики:** scikit-learn (MCC, F1, Precision, Recall)

## Ссылки

- [SASTBENCH: A Benchmark for Testing Agentic SAST Triage](https://arxiv.org/abs/2601.02941)
- [Lewis et al. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (NeurIPS 2020)](https://arxiv.org/abs/2005.11401)
- [Liu et al. Lost in the Middle: How Language Models Use Long Contexts (TACL 2024)](https://arxiv.org/abs/2307.03172)
