# Clean the Netflix Dataset

Project URL: https://roadmap.sh/projects/cleaning-netflix-dataset

Solution Repository: https://github.com/Shaikhuwaiz/Clean-the-Netflix-Dataset

## Project Description

This project cleans the Netflix Movies and TV Shows dataset from Kaggle using Python and Pandas. The goal is to inspect the raw dataset, understand missing values, fix inconsistent columns, convert date values into proper datetime objects, and export a cleaned CSV file.

## Dataset

The dataset used in this project is the Netflix Movies and TV Shows dataset from Kaggle:

https://www.kaggle.com/datasets/shivamb/netflix-shows

## Files in This Repository

- `netflix_dataset_cleaning.ipynb`: Jupyter Notebook containing the full data cleaning process
- `netflix_titles.csv`: Original raw Netflix dataset
- `netflix_titles_cleaned.csv`: Cleaned dataset exported from the notebook
- `index.html`: Static project page that can be deployed on Vercel
- `README.md`: Project documentation

## Technologies Used

- Python
- Pandas
- Jupyter Notebook
- KaggleHub

## Cleaning Steps

1. Downloaded the Netflix dataset from Kaggle.
2. Loaded the dataset into a Pandas DataFrame.
3. Inspected the dataset using:
   - `.head()`
   - `.info()`
   - `.describe(include="all")`
4. Checked missing values column by column.
5. Removed duplicate rows.
6. Handled missing values deliberately:
   - Filled missing `director` values with `Unknown`
   - Filled missing `cast` values with `Unknown`
   - Filled missing `country` values with `Unknown`
   - Fixed incorrect `rating` values that contained duration information
   - Filled remaining missing `rating` values with `Unknown`
7. Cleaned the mixed-type `duration` column by splitting values such as `90 min` and `2 Seasons` into:
   - `duration_value`
   - `duration_unit`
8. Created separate duration columns:
   - `duration_minutes`
   - `duration_seasons`
9. Converted the `date_added` column into a proper datetime column.
10. Created additional date columns:
    - `year_added`
    - `month_added`
    - `month_name_added`
11. Exported the cleaned DataFrame to `netflix_titles_cleaned.csv`.

## How to Run This Project

Install the required packages:

```bash
pip install pandas kagglehub notebook
```

Start Jupyter Notebook:

```bash
python -m notebook
```

Open the notebook:

```text
netflix_dataset_cleaning.ipynb
```

Run all cells from top to bottom.

## Output

The final cleaned dataset is saved as:

```text
netflix_titles_cleaned.csv
```

## Optional Vercel Deployment

This repository includes `index.html`, so it can also be deployed as a static site on Vercel.

To deploy:

1. Push this repository to GitHub.
2. Open Vercel and import the GitHub repository.
3. Keep the framework preset as `Other`.
4. Keep the root directory as the repository root.
5. Deploy the project.

The project submission still requires the public GitHub repository URL.

## Summary

This project demonstrates a practical data cleaning workflow in Pandas. Instead of dropping all missing values, each important column is handled based on what the missing data means. The final dataset is easier to analyze because dates are parsed correctly, durations are numeric, and missing text values are clearly marked.
