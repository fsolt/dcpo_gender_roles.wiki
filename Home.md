# Welcome to the dcpo_gender_roles wiki!

We're going to estimate cross-national time series of public opinion toward egalitarian gender roles using the [`DCPO`](https://github.com/fsolt/DCPO) package.  

## data-raw
Our first step is to identify the raw survey data.

The [data-raw](https://github.com/fsolt/dcpo_gender_roles/tree/master/data-raw) directory of the repo has two versions of a spreadsheet named `gender_role_items`, one is a [`.csv`](https://github.com/fsolt/dcpo_gender_roles/blob/master/data-raw/gender_role_items.csv) and the other a [`.xlsx`](https://github.com/fsolt/dcpo_gender_roles/blob/master/data-raw/gender_role_items.xlsx).  The `.csv` is good because it is lightweight, plays well with git, and is easy to view here on GitHub, but the `.xlsx` has a couple of additional sheets and comments that you will find useful.  `gender_role_items` was collected for me by [Dongkyu Kim](https://webapps.utrgv.edu/aa/dm/index.cfm?action=profile&user=dongkyu.kim) when he was my RA a loooong time ago (2013!), so the format is not what I ended up using for `DCPO`.

The format we _need_ is exemplified by the file [`surveys_gm.csv`](https://github.com/fsolt/dcpo_gayrights/blob/master/data-raw/surveys_gm.csv).  That is, we need a `.csv` with four columns: `survey`, `item`, `variable`, and `values`.

1. `survey` should name the survey, using the codes used by `DCPO`.  Those codes can be found here, in the [`surveys_data.csv` file of the DCPOtools package](https://github.com/fsolt/DCPOtools/blob/master/data/surveys_data.csv).  I *think* the codes are intuitive, but maybe I'm wrong.  Ask if you are uncertain.

1. `item` is a code indicating the survey question.  Many questions are repeated in different surveys, so we want to be sure we apply the same code to the same question each time it is asked.  None of the codes exist at the moment; we will need to come up with them.  Given that questions frequently contain the same (or similar) stems but differing numbers of response categories, `item`s should end with a digit indicating the number of response categories.  If there are two similar, but definitely distinct, questions with the same number of response categories, add a unique letter to distinguish them, like `marry4a` and `marry4b` in `surveys_gm.csv`.

1. `variable` is the actual variable name in the dataset, all in lowercase.  Sometimes the codebook and the dataset don't really match.  We need the variable name in the dataset.  `gender_role_items` has a `Variable` column that should be right, but we need to double-check.

1. `values` indicates the order of the _meaningful_ responses to the survey question.  That is, it excludes all categories of "don't know", "no answer", and suchlike.  Some would lump these nonresponses into an intermediate category, but not us; we're just going to ignore them.  They should be ordered consistently, from least egalitarian answers to most egalitarian answers, and expressed as an R vector (basically, just wrap `c()` around either a comma-separated list of all values, like `c(2, 3, 1)` or give the first and last of a continuous series of values separated by a colon, like `c(4:1)`).

I created a stub file with just the four column names, and saved it as [`data-raw/surveys_egr.csv`](https://github.com/fsolt/dcpo_gender_roles/blob/master/data-raw/surveys_egr.csv).

The other issue with `gender_role_items` is scope.  I asked DK to be very inclusive in collecting gender-role related survey questions.  There are many questions here that just aren't going to be very good, and we should weed them out at this point (if you're unsure about any, there's [an open issue for discussions](https://github.com/fsolt/dcpo_gender_roles/issues/1)).  Also, because this work was done a while ago, there's also likely to be new surveys it doesn't include.  We can probably best address that, though, after we have these data in.