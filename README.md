# Iconographic Hand Gestures

A small static website that explains the symbolic hand gestures found in Christian iconography. Each card puts a detail from an icon next to a drawing of the gesture and a short note on what it means.

Live site: http://iconographic-gestures.s3-website-us-east-1.amazonaws.com/

## Gestures covered

| Gesture | Meaning |
| --- | --- |
| Hand placed on the heart | The saint succeeded in prayer of the heart throughout their life. |
| Crossed arms | The saint carried their life's cross through moments of trial; faithfulness to Christ. |
| Open palm | Trust and sincerity; the saint is righteous, free of evil, with graceful thoughts. |
| Blessing hand | Fingers of the right hand form the sign IC XC: blessing in Jesus' name. |
| Speaker hand | In the ancient world, this gesture marked a speaker. |
| Raised index finger | Criticism or pointing something out; simply, "pay attention". |
| Pointing to text | Used by ancient speakers to point to a passage; on icons of Jesus, an open book with a specific text. |
| Start of speech | The beginning of a speech, usually shown with a closed book: the sermon of Christ. |
| Two raised open hands (*oranta*) | One of the earliest gestures, symbolizing prayer. |

## Project structure

```
.
├── index.html          # Gallery page: a 3×3 grid of gesture cards
├── error.html          # Custom "Page not found" page for S3
└── assets/
    ├── icons/          # Details cropped from icons
    └── gestures/       # Drawings of each gesture
```

The site is plain HTML and CSS, with no dependencies or build step.

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

The site is hosted as an Amazon S3 static website:

- Index document: `index.html`
- Error document: `error.html`

To upload the files with the AWS CLI:

```bash
aws s3 sync . s3://iconographic-gestures \
  --exclude ".git/*" --exclude "README.md"
```
