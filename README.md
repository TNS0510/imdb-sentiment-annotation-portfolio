# IMDb Movie Review Sentiment Annotation

## Project overview

A practical, independent text-classification project focused on manually annotating IMDb movie reviews by their overall sentiment.

The project uses the [Stanford NLP IMDb dataset](https://huggingface.co/datasets/stanfordnlp/imdb), an unlabelled sample from its `unsupervised` split, and Label Studio as the annotation interface.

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

## Additional training achievement

Completed the **AI Data Annotation & Evaluation** course capstone, *Support-routing dataset*, and received **100/100**.

The capstone involved:
- Applying four support-routing labels: Billing, Delivery, Account and General.
- Annotating eight original fictional messages and creating 12 separately marked synthetic practice messages.
- Recording edge cases and completing two adjudications after a Scenario Update.
- Evaluating model predictions on the eight original messages: 6 correct out of 8 (**75% accuracy**).
- Reviewing class-level recall and identifying errors involving Billing and Account classification.

The instructor praised the annotations, Scenario Update decisions, synthetic test set, edge-case notes, metrics and error analysis. The instructor also recommended closer formatting alignment between text and spreadsheet files.

This was a graded training exercise using fictional messages, not paid client work. ChatGPT assisted with organisation, calculation checks and drafting explanations; the learner reviewed the work.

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
