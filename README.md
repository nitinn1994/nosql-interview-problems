# NoSQL Interview Problems

My step-by-step practice repository for NoSQL coding interviews: 75 MongoDB problems in 7 levels, solved in Python with PyMongo, from basic filters to aggregation pipelines, data models, indexes and transactions.

Every problem has its own file. The files start empty, and I fill them in as I solve each problem. [PROGRESS.md](PROGRESS.md) lists every problem with its difficulty and a checkbox.

The problem statements, expected results and solutions are not in this repository. They are in the offline study page, `MongoDB interview problems offline.html`, which I keep open in a browser while I work.

## Structure

```text
.
├── README.md
├── PROGRESS.md          checklist of all 75 problems
├── requirements.txt     Python packages for the local problems
├── .gitignore
├── database/
│   └── practice_data.py       script that loads the practice data
├── level_01_find_documents/
├── level_02_work_with_arrays/
├── level_03_insert_update_and_delete/
├── level_04_aggregation_basics/
├── level_05_advanced_aggregation/
├── level_06_data_model_and_speed/
└── level_07_mongodb_from_python/
```

Files are named `pNNN_problem_name.py`. The number matches the study page, so `p043_top_n_per_group.py` is problem 43, found at `#p43` in the page address.

## Levels

| Level | Topic | Problems | Count | Easy / Medium / Hard | Core |
|---|---|---|---|---|---|
| 1 | [Find documents](level_01_find_documents/) | 1–12 | 12 | 11 / 1 / 0 | 6 |
| 2 | [Work with arrays](level_02_work_with_arrays/) | 13–18 | 6 | 1 / 5 / 0 | 2 |
| 3 | [Insert, update and delete](level_03_insert_update_and_delete/) | 19–28 | 10 | 4 / 6 / 0 | 4 |
| 4 | [Aggregation basics](level_04_aggregation_basics/) | 29–42 | 14 | 1 / 13 / 0 | 7 |
| 5 | [Advanced aggregation](level_05_advanced_aggregation/) | 43–54 | 12 | 0 / 11 / 1 | 4 |
| 6 | [Data model and speed](level_06_data_model_and_speed/) | 55–66 | 12 | 1 / 10 / 1 | 4 |
| 7 | [MongoDB from Python](level_07_mongodb_from_python/) | 67–75 | 9 | 1 / 7 / 1 | 4 |
| | **Total** | 1–75 | 75 | 19 / 53 / 3 | 31 |

## Practice data

All problems use one small shop with seven collections: `customers`, `products`, `orders`, `employees`, `page_views`, `counters` and `chunks`. The items and payments are stored inside each order. Some values are missing or empty on purpose, such as a customer without a city and a product without specs.

## Setup

**58 problems need no setup.** This includes all of levels 1 to 5. The study page runs the PyMongo code inside the browser and checks each answer.

**17 problems need a MongoDB server and Python 3.10 or later**, because their tests run on your computer. They are marked **Local** in [PROGRESS.md](PROGRESS.md): 55 to 63, 65, 67 to 70, 72, 73 and 75. So the steps below can wait until level 6.

### 1. Save the practice data

In the study page, open **Practice data**, copy the script under "Load it into your own MongoDB", and save it in `database/practice_data.py`.

### 2. Start MongoDB

With Docker, as a replica set with one member, because problems 69 (transactions) and 75 (change streams) need one:

```bash
docker run -d --name mongo-practice \
  -p 127.0.0.1:27017:27017 \
  mongo:8 --replSet rs0
```

Wait a few seconds for the server to start, then set up the replica set. This is needed only once:

```bash
docker exec mongo-practice mongosh --quiet --eval \
  'rs.initiate({_id: "rs0", members: [{_id: 0, host: "localhost:27017"}]})'
```

This database has no password and accepts connections only from this computer, so use it for practice data only. After a restart, start it again with `docker start mongo-practice`.

### 3. Install the Python packages

```bash
uv venv --python 3.12
uv pip install -r requirements.txt
```

Or with the standard Python tools:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

### 4. Load the data

```bash
.venv/bin/python database/practice_data.py
```

The script deletes the `practice` database and creates it again. The study page undoes every change after each run, but your own database does not, so run this command again before you repeat a problem that changes data or creates an index.

## Solving a problem

1. Open the next unticked problem in [PROGRESS.md](PROGRESS.md) and read its statement in the study page. Keep the solution hidden.
2. Write your answer in the matching file.
3. Check it:
   - **Most problems:** paste the code into the study page and click **Run and check**. The last line is the result. Loops and functions do not run there.
   - **Local problems:** load the data again, paste the lines from "Test your own answer" below your function, and run the file, for example `.venv/bin/python level_06_data_model_and_speed/p055_embed_or_reference.py`. No output means every test passed.
4. Compare your answer with the solutions in the study page, and note any trap you fell into as a comment.
5. Tick the problem in `PROGRESS.md`, or write `redo` next to it if you needed help.
6. Commit your work, for example `git commit -m "Solve 001: filter by several conditions"`.

## 3-week plan

This works out at 5 problems on each working day, or about 45 minutes. Redo anything that went wrong after three days.

| Week | Focus | Problems | Revise | Build |
|---|---|---|---|---|
| 1 | Find documents, work with arrays, write safely | 1–28 | Dot notation, `$elemMatch`, atomic updates. | Write a small command-line tool that adds, changes and shows products. |
| 2 | Aggregation from first steps to window functions | 29–54 | `$group`, `$lookup`, order of the stages. | Build a sales report with one pipeline, and check it against plain Python. |
| 3 | Data model, indexes, and MongoDB from Python | 55–75 | Embed or reference, `explain`, transactions. | Design the collections of an app that you know, and defend each decision aloud. |

If the interview is close, do only the 31 core problems. At 4 a day they take 8 days. Most rounds ask about arrays, aggregation, and the choice between embedding and referencing.
