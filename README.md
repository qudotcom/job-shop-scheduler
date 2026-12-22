# Job Shop Analytics 🏭

**[Try the live demo](https://jsp-eta.vercel.app)**

A small web app for the **Job Shop Scheduling Problem**: every job is a sequence of operations, every operation needs one machine, and the goal is to finish everything as early as possible. The app solves an instance with an exact solver (Google OR-Tools CP-SAT) and with a genetic algorithm written from scratch, then shows both schedules on interactive Gantt charts.

## Exact against heuristic

Two classic instances by Fisher and Thompson, solved on the live demo:

| Instance | Known optimum | CP-SAT | Genetic algorithm |
|---|---:|---:|---:|
| FT06 (6 jobs × 6 machines) | 55 | **55**, proven optimal in 0.1 s | 58 in 0.2 s |
| FT10 (10 × 10) | 930 | **930**, found within the 15 s limit, proof not finished | 1,116 in 2.1 s |

The genetic algorithm answers fast and needs no solver, but on these two instances it stays 5% and 20% above the optimum.

## How it works

- **CP-SAT**: one interval per operation, no overlap on a machine, operations of a job in order, minimal makespan. It stops after 15 seconds and reports whether the schedule is proven optimal.
- **Genetic algorithm**: a chromosome is a list of job numbers, so every child is a valid schedule. Tournament selection, POX crossover, swap mutation, 10% elitism, and an early stop when nothing improves. The seed is fixed, so runs are repeatable.
- **Page**: type an instance as `machine,duration` pairs (one line per job), load FT06, or generate a random 20 × 20 one.

## Run it

**Locally** (Python 3.10+):

```bash
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000.

**With Docker:**

```bash
docker build -t jsp-solver .
docker run -p 8000:8000 jsp-solver
```

Then open http://localhost:8000.

## Tech stack

Flask · Google OR-Tools · Tailwind CSS · Plotly.js · Docker and Gunicorn

## License

MIT
