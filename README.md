# IMDb Movie Review Sentiment Annotation

## Project overview

An independent text-annotation practice project focused on manually classifying IMDb movie reviews by their overall sentiment.

The project uses an unlabelled sample from the `unsupervised` split of the [Stanford NLP IMDb dataset](https://huggingface.co/datasets/stanfordnlp/imdb) and Label Studio as the annotation interface.

## Objective

Manually classify 100 movie reviews into two categories:

- **Positive** — the review expresses an overall favourable opinion of the movie.
- **Negative** — the review expresses an overall unfavourable opinion of the movie.

The original dataset labels are not used to guide the manual decisions.

## Tools

- Label Studio
- Hugging Face Datasets
- Python
- Pandas
- JSON

## Workflow

1. Select unlabelled review text from the IMDb dataset.
2. Prepare a 100-review sample for import into Label Studio.
3. Configure a text-classification interface with Positive and Negative labels.
4. Read each review in full.
5. Apply the written [annotation guidelines](annotation-guidelines.md).
6. Submit each annotation and confirm it is saved.

## Progress

**Status:** In progress  
**Reviews annotated:** 2 / 100

This count reflects the work completed so far and will be updated as the project progresses.

## Quality approach

Each review is classified by its overall meaning rather than isolated positive or negative words. For mixed reviews, the dominant overall sentiment is selected because this exercise uses only two labels.

## Planned deliverables

- Written annotation guidelines
- Completed manual annotations
- A summary of annotation results
- Selected screenshots of the workflow

## Dataset and attribution

Dataset: [stanfordnlp/imdb on Hugging Face](https://huggingface.co/datasets/stanfordnlp/imdb)  
Original dataset paper: Maas et al., *Learning Word Vectors for Sentiment Analysis* (2011).

Please consult the dataset card and its stated terms before redistributing any dataset content. This repository documents the annotation exercise; it does not claim ownership of the IMDb reviews.

## About this project

This is an independent learning and portfolio project. It is not paid client work and does not represent employment as a professional annotator. The purpose is to demonstrate a practical workflow, clear annotation criteria, and consistent manual labelling.

---

**Note:** Other AI annotation training work (including support-routing, image annotation and audio transcription practice) is documented separately from this IMDb project.
