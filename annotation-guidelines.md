# IMDb Movie Review Sentiment Annotation Guidelines

**Task:** Text classification — sentiment analysis  
**Dataset:** Stanford NLP IMDb dataset, unlabelled `unsupervised` split  
**Annotation tool:** Label Studio  
**Labels:** Positive and Negative  
**Sample size:** 100 reviews

## 1. Objective

Assign one sentiment label to each review based on the reviewer's overall opinion of the movie.

## 2. Label definitions

### Positive

Choose **Positive** when the reviewer expresses an overall favourable opinion. Possible indicators include:

- Praising the movie, acting, direction, screenplay, music, or other aspects.
- Recommending the movie to others.
- Expressing enjoyment, admiration, or satisfaction.
- Describing the movie as entertaining, inspiring, or memorable.

### Negative

Choose **Negative** when the reviewer expresses an overall unfavourable opinion. Possible indicators include:

- Criticising the movie, acting, direction, screenplay, or other aspects.
- Expressing disappointment, dissatisfaction, or dislike.
- Describing the movie as boring, poorly made, or unpleasant.
- Advising others not to watch the movie.

These indicators are guidance, not a keyword checklist. Interpret them in context.

## 3. Decision rules

1. Read the complete review before choosing a label.
2. Identify the reviewer's overall opinion of the movie.
3. Do not decide based on isolated words or a single sentence.
4. A review can contain criticism and still be Positive if its overall opinion is favourable.
5. A review can contain praise and still be Negative if its overall opinion is unfavourable.
6. For mixed reviews, select the dominant overall sentiment.
7. If the meaning is genuinely unclear, do not invent evidence; flag the case for review if the workflow allows it. This project currently provides only Positive and Negative labels.

## 4. Quality checklist

Before submitting each annotation, confirm:

- The entire review has been read.
- The label reflects the overall sentiment.
- The decision follows the same criteria used for previous reviews.
- The decision is based on the review text, not on the dataset's original label.

## 5. Scope and limitations

- Only two labels are available: Positive and Negative.
- Neutral sentiment is not a separate category.
- Each review receives one overall sentiment label.
- The original dataset's existing sentiment labels are not used as annotation answers.
- This is a small practice sample and should not be presented as a production-scale dataset.

## 6. Annotation workflow

1. Open a review in Label Studio.
2. Read the complete text.
3. Determine its dominant sentiment.
4. Select Positive or Negative.
5. Submit the annotation.
6. Confirm that Label Studio reports the annotation as saved.

**Expected output:** 100 manually annotated IMDb movie reviews with consistent sentiment labels.
