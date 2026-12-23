# Module 09 · Introduction to AI & Machine Learning: My Notes

This module was mostly lectures, in three parts: where AI came from, the types of machine learning, and the steps of an ML project. The notebook in this folder then starts linear regression.

---

## Part 1: The beginning of artificial intelligence

### What is intelligence?
More than knowing facts. It's the ability to **learn** (take in new information), **adapt** (cope with new situations), **reason** (solve problems) and **remember** (use the past to guide future decisions). A child learning, a doctor diagnosing and a pilot flying all follow the same loop: take in information, think, act, learn from the result. The big question behind AI is whether we can build that loop into a machine.

### Key milestones
- **1950: Alan Turing** asked *"Can machines think?"* and imagined a machine whose answers couldn't be told apart from a human's.
- **1956: Dartmouth workshop.** The term **"Artificial Intelligence"** was coined. The researchers expected to crack intelligence in one summer. They were wrong about the timeline but right about the vision.
- **1959: Arthur Samuel** wrote a checkers program that *learned* by playing thousands of games against itself, until it could beat him. That was the start of **machine learning**.

### What is AI?
Machines doing tasks that normally need human intelligence: seeing (vision), understanding language, holding a conversation, deciding and acting. It's a toolbox, not a single technology.

### Narrow AI vs General AI
- **ANI (Artificial Narrow Intelligence)** is what exists today. It's an expert at *one* task: a chess engine can't write poetry, and a face-recognition system can't drive a car.
- **AGI (Artificial General Intelligence)** is the still-hypothetical goal: a system that can learn anything and carry knowledge from one area to another, like a human.

### From rules to examples
Old-style programming means writing every rule by hand: *if it has ears AND whiskers AND fur, then it's a cat.* That breaks easily (a cat behind a box? a dog with whiskers?). **Machine learning flips this around**: we give the computer lots of examples and it works out the patterns itself. Everyday examples are spam filters, Netflix recommendations and weather forecasts.

### The AI family tree
**AI ⊃ Machine Learning ⊃ Deep Learning**

Deep learning uses **neural networks**, layers of connected units loosely inspired by the brain:
input (e.g. pixels) → hidden layers (find patterns) → output (*"it's a cat"*).

### Why AI is booming now
AI is an old idea, but three things came together recently:
1. **Big data**: finally enough examples to learn from
2. **Powerful GPUs**: the computing power to train big models
3. **Better algorithms**: major advances in the last decade

### Where it's heading
AI is already changing healthcare (early cancer detection), software (coding assistants), art (image and text generation) and science (predicting protein structures). Next could be personal AI tutors, new clean-energy discoveries, home robots, and eventually human-level reasoning. The takeaway for a learner: now is a great time not just to *use* AI but to *build* it.

---

## Part 2: Types of machine learning

### Supervised learning: "the teacher"
Like a teacher with flashcards: *"this is an apple"*. The machine gets **inputs together with the correct answers (labels)** and learns the relationship, so it can predict answers for new data.

It comes in two flavours:

| Type | Answers the question | Output | Examples |
| --- | --- | --- | --- |
| **Regression** | "How much?" | A continuous number | House price from size, location and age; tomorrow's temperature |
| **Classification** | "Which group?" | A category | Spam or not spam; fraud or safe; benign or malignant scan |

### Unsupervised learning: "the explorer"
Like handing a child a box of mixed LEGO and saying *"organise these however you like"*. There are **no labels**. The machine looks for structure on its own, asking "what's similar, what's different?" Its main task is **clustering**.

Example: a shopping mall groups its customers by spending habits and finds clusters such as young tech buyers, weekly grocery shoppers and occasional luxury shoppers, without ever being told those groups exist.

### Side-by-side

| | Supervised | Unsupervised |
| --- | --- | --- |
| Data | Labelled | Unlabelled |
| Goal | Predict a known kind of output | Discover hidden structure |
| Feedback | Right or wrong answers to learn from | None |
| Typical tasks | Regression, classification | Clustering |

---

## Part 3: The ML pipeline (steps of a real project)

1. **Frame the problem.** What exactly are we predicting? A number (regression) or a category (classification)? Choose the target variable, the input features and a success metric before touching any data.
2. **Collect data.** It may be structured (SQL, Excel, CSV), unstructured (images, text, audio) or real-time streams (sensors, APIs).
3. **Preprocess.** Handle missing values, deal with outliers, and encode text categories as numbers (Modules 03, 06, 07).
4. **Engineer features.** Create useful signals (e.g. turn a timestamp into "day of week" or "is holiday"), **scale** features so large-range columns don't dominate (Module 08), and **select** features by dropping the noise.
5. **Split into train and test sets.** The training set is the textbook; the test set is the final exam the model has never seen. Golden rule: never let test data leak into training. A typical split is 80/20.
6. **Train the model.** The algorithm repeatedly adjusts its weights to reduce the error (gradient descent, Module 10).
7. **Evaluate.** Accuracy alone isn't enough. For fraud detection, **recall** matters most (don't miss fraud). For something like a content filter, **precision** may matter more.
8. **Tune hyperparameters.** These are settings we choose rather than learn (e.g. K in KNN). **Grid search** tries the combinations to find the best one (Module 16).
9. **Deploy and monitor.** The model goes live, often as an API. The world changes, so models go stale (**model drift**) and need ongoing monitoring.

An ML project is never "done": ingest → prepare → train → deploy → monitor → repeat.

---

## Worth watching

The course recommended these, and I found them useful for the big picture:

- [Andrew Ng and Fei-Fei Li on human-centered AI](https://www.youtube.com/watch?v=UNhC6Ox0T0o) (Stanford Online). Fei-Fei Li is one of the pioneers of computer-vision AI.
- [Protein folding explained](https://www.youtube.com/watch?v=KpedmJdrTpY): why predicting protein shapes was such a hard problem, and why AI solving it matters.
- [*The Thinking Game*](https://www.youtube.com/watch?v=d95J8yzvjbQ): a Google DeepMind documentary.
