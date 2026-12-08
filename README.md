# Aaron Breitbarth's Repository Guide

This is the historical learning and reference archive. For original research, business methods and interactive examples, start with the [curated public portfolio](https://github.com/breitbarth/breitbarth/blob/main/PORTFOLIO.md). [The full repository index](REPOSITORY_INDEX.md) distinguishes learning materials, experiments, templates, placeholders, and reference forks.

## Try the portfolio examples

- **Thought Math.** Lay out nine pennies and add a border to make sixteen. Then start with two rows of five and predict the new border before revealing it. Aaron originated the penny lesson. The [editable notebook](https://github.com/breitbarth/breitbarth/blob/main/thought-math/experiments/penny_border.py) uses [marimo](https://github.com/marimo-team/marimo) for the controls and documents how artificial intelligence helped with the implementation in the [lesson notes](https://github.com/breitbarth/breitbarth/tree/main/thought-math). [Try the browser lesson](https://breitbarth.github.io/breitbarth/lab/representation.html).
- **The Knot.** A message travels along five one-way paths. Close point D, then compare a detour from C to E with the same link pointing back from E to C. The portfolio’s [five-point example](https://github.com/breitbarth/breitbarth/blob/main/research/examples/knot_detour.py) uses [NetworkX](https://github.com/networkx/networkx) to list the places the message can still reach. [Read the example and its results](https://github.com/breitbarth/breitbarth/blob/main/research/the-knot.md#try-a-detour-with-networkx).

## Explore the learning work

Pick a question and open its notebook to read the worked example on GitHub. Both workshops credit Galvanize and Andrew Means.

| Question | Open the example | What to look for |
| --- | --- | --- |
| Can you tell which kind of iris you have from four flower measurements? | [Iris notebook](https://github.com/breitbarth/AzureML/blob/master/Intro_to_machine_learning.ipynb) · [Workshop guide](https://github.com/breitbarth/AzureML) | The model looks at three similar flowers to predict the species. The workshop sets aside one in five flowers to check how well the model does on flowers it hasn’t seen. |
| Can a computer tell whether someone liked a movie? | [Movie review notebook](https://github.com/breitbarth/Intro_to_NLP/blob/main/intro_to_nlp_workshop.ipynb) · [Workshop guide](https://github.com/breitbarth/Intro_to_NLP) | The model learns from words in reviews labeled positive or negative. It then predicts labels for other reviews, so you can compare its guesses with the reviewers’ opinions. |

The documentation review covered the notebook code. Both notebooks use older software, and the review did not run either one from start to finish or measure fresh accuracy scores. Before running them, read the [iris notebook notes](https://github.com/breitbarth/AzureML/blob/master/COMPATIBILITY.md) or the [movie review notebook notes](https://github.com/breitbarth/Intro_to_NLP/blob/main/COMPATIBILITY.md).

Each project explanation covers **Process, Problem, Example, Impact, Confirm, and Relevant features**. [Use the same template](PROJECT_TEMPLATE.md) when adding a project: describe the benefit, show a concrete situation, and say what evidence confirms the result.

## Two forks to build from

These are copies of tools built by other people. Each link below pairs an example from the original authors with a question from Aaron’s portfolio.

| Project | Example from the authors | Something to try |
| --- | --- | --- |
| [Manim fork](https://github.com/breitbarth/manim) · [Manim Community](https://github.com/ManimCommunity/manim) | [Arrange six squares in two rows](https://docs.manim.community/en/stable/reference/manim.mobject.mobject.Mobject.html#manim.mobject.mobject.Mobject.arrange_in_grid) | Open [Thought Math](https://breitbarth.github.io/breitbarth/lab/representation.html). Sketch how you would animate seven new pennies appearing around the original nine. Which pennies should stay still? |
| [NetworkX fork](https://github.com/breitbarth/networkx) · [NetworkX developers](https://github.com/networkx/networkx) | [See how one new connection changes a network](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.components.articulation_points.html) | The authors start with four places where losing one point would split the network. One added connection takes that count to zero. Sketch [The Knot’s five points](https://breitbarth.github.io/breitbarth/lab/knot.html) on paper. Draw a spare path and predict which points could still reach one another if a point disappeared. |

### Contributions to develop

| Project | A focused contribution |
| --- | --- |
| [Manim Community](https://github.com/ManimCommunity/manim) | Make a small animation where the original nine marks stay still and the seven new marks appear in an L. Add labels that also work in black and white. Use the grid example above as a starting point. |
| [NetworkX](https://github.com/networkx/networkx) | Turn the five-point detour into a short teaching example about the direction of a connection. Include the list of reachable points before and after reversing the last arrow so a reader can check a prediction without a drawing. |
| [marimo gallery](https://github.com/marimo-team/gallery-examples) | Prepare a gallery entry that lets someone predict the size of a penny border, reveal the drawing, and read the same result in words. Use the existing portfolio notebook as the starting file. |
| [marimo Learn](https://github.com/marimo-team/learn#adding-notebooks) | Propose a beginner lesson about rows, columns, and the shared corner. Include a new rectangle that the learner must solve alone. The maintainers ask contributors to discuss the lesson in an issue before submitting it for review. |

## Read the status before judging the work

Learning material demonstrates an area of study. A prototype demonstrates a working slice. A validated result needs an appropriate test, observation, or study. Repository ownership alone does not establish original authorship; upstream workshop credits and fork attribution remain visible.

This repository provides navigation and documentation. It does not contain a standalone application. [Visit the profile](https://github.com/breitbarth) for the professional introduction.
