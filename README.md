# Turn a pile of receipt photos into a spreadsheet, and check it

[中文版](中文版/说明.md)

You have a folder of receipt photos and need a table with date, store, tax and total. An AI assistant can read them for you in a minute or two. It also gets a few wrong, and the wrong ones look fine. This lesson does both halves: the reading and the checking. You do not need to code.

![The checking page: a list of receipts, the photo in the middle, the numbers on the right](images/check-page.png)

## What you need

- A computer with an AI assistant that can open the files in a folder. I tested this with Claude Code. Others should work with the same text, but I have not tried them.
- Your receipt photos as JPG or PNG, all in one folder.
- These files. Click **Code**, then **Download ZIP**, and unzip it.

The assistant sends your photos to the company that runs it. Do not use it for receipts you may not share. The checking page is different: it runs in your browser, works without internet and sends nothing.

## Try it with the sample receipts first

`sample-receipts` holds 14 made-up receipts with the usual trouble: faded ink, a handwritten tip, a refund, euros, the same receipt twice, a photo with the total cut off, and one menu that is not a receipt at all.

1. Open your AI assistant in the `sample-receipts` folder.
2. Open `PROMPT.txt`, copy everything, paste it and send. Allow it to read the photos and to save `receipts.csv`.
3. Double-click `check.html`. Choose the `sample-receipts` folder. Your browser may call this "upload", but nothing leaves your computer.
4. Go through the receipts one by one. Compare the numbers with the photo. Fix what is wrong, then press **Looks right, next**. For the duplicate and the menu, press **Leave out**.
5. Press **Download checked table**. The file opens in Excel, Numbers and Google Sheets. The last column says what you checked and what you left out.

Compare your result with `answers/answers.csv`. Then do the same with your own folder.

The file still lists the receipts you left out. Filter them out by the `status` column before you add up the totals.

## How often the AI is wrong

I made the receipts myself, so I know every correct number. One run each, with Claude Sonnet 5.6:

| Photos | What I typed | Receipts with a wrong value |
|---|---|---|
| 14 samples | the text in `PROMPT.txt` | 0 |
| 14 samples | one sentence: "Turn the receipt photos in this folder into a spreadsheet" | 0, but it chose one of two possible dates and said so |
| 40 bad photos (dark, blurry, creased, faded) | the text in `PROMPT.txt` | 3 |
| 40 bad photos | one sentence | 5 |

What I learned:

- **You do not need a clever prompt to read clear photos.** One sentence did it. The longer text is there so that every photo gets a row, the columns are always the same, and unclear cells stay empty.
- **A sum that adds up proves nothing.** In these two runs the AI got the amounts of five bad photos wrong. All five times subtotal plus tax still matched the total. One receipt says 144.74. The AI wrote 145.74, with a tax that fitted.
- **It usually warns you, but not always.** In both runs it read one date as the 10th instead of the 18th and said nothing.

So look at the photo, not only at the warnings. A run of 3 against 5 is too small to say that my text is better than one sentence.

A smaller, cheaper model (Claude Haiku 5.5) got 10 of the 40 bad photos wrong with either text.

## If something goes wrong

| What you see | What to do |
|---|---|
| "There is no receipts.csv in that folder" | Tell the assistant: "Save the table as receipts.csv in the same folder as the photos." |
| "needs at least the columns file and total" | The assistant used other column names. Send the text from `PROMPT.txt` again. |
| "This browser cannot show IMG_1234.HEIC" | iPhone photo format. Open the page in Safari, or export the photos as JPG. |
| A receipt is empty | The photo was too bad to read. Type the numbers yourself or take the photo again. |

## What this does not do

It does not decide what you can deduct, convert currencies or replace an accountant. Keep the original receipts.

The sample receipts, shops and amounts are invented. The page, the text and the samples were made with the help of AI.
