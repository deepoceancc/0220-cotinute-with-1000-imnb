# 0220-cotinute-with-1000-imnb
Check which movie is missing and try to fill the correct year
# Show the row with missing released_year
df[df['released_year'].isnull()]
You can then look up the movie online (IMDb) and fill in the real year.
Pros: Most accurate, keeps your dataset fully correct.
Cons: Slightly more work if you want to do it manually.
2️⃣ Fill missing year with 0 (or another placeholder)
df['released_year'] = df['released_year'].fillna(0).astype(int)
Pros: Very fast, keeps the column numeric without breaking analysis.
Cons: That movie will show year = 0, which is unrealistic. Could slightly affect plots or statistics if you don’t filter it out.
tep 5: Cleaning Key Columns
Released_Year
Converted to numeric with pd.to_numeric(errors='coerce').
Checked for missing values: df['released_year'].isnull().sum() → 1 missing value.
Learned the difference between filling missing values (fillna()) and dropping rows (dropna()).
Optional: converted to integer using astype(int).
Runtime
Removed the text ' min' and converted to float:
df['runtime'] = df

Step 5: Cleaning Key Columns
Released_Year
Converted to numeric with pd.to_numeric(errors='coerce').
Checked for missing values: df['released_year'].isnull().sum() → 1 missing value.
Learned the difference between filling missing values (fillna()) and dropping rows (dropna()).
Optional: converted to integer using astype(int).
Runtime
Removed the text ' min' and converted to float:
df['runtime'] = df['runtime'].str.replace(' min', '').astype(float)
Checked the output: first 5 entries [142.0, 175.0, 152.0, 202.0, 96.0].
Certificate
Filled missing values with 'Not Rated':
df['certificate'] = df['certificate'].fillna('Not Rated')
Meta_score
Filled missing numeric values with the mean:
Step 5: Cleaning Key Columns
Released_Year
Converted to numeric with pd.to_numeric(errors='coerce').
Checked for missing values: df['released_year'].isnull().sum() → 1 missing value.
Learned the difference between filling missing values (fillna()) and dropping rows (dropna()).
Optional: converted to integer using astype(int).
Runtime
Removed the text ' min' and converted to float:
df['runtime'] = df['runtime'].str.replace(' min', '').astype(float)
Checked the output: first 5 entries [142.0, 175.0, 152.0, 202.0, 96.0].
Certificate
Filled missing values with 'Not Rated':
df['certificate'] = df['certificate'].fillna('Not Rated')
Meta_score
Filled missing numeric values with the mean:Learned Concepts Today
.isnull().sum() → count missing values in a column.
.fillna() → fill missing data with placeholder or mean.
.astype(float/int) → convert column types for numeric operations.
.str.replace() → remove unwanted characters in string columns.
Importance of checking column names and stripping spaces for proper data access.
Best practice: small, incremental checks (.head(), .isnull().sum()) after each cleaning step.
4️⃣ Next Steps / Remaining Step 5 Tasks
Decide what to do with the 1 missing Released_Year (look up the movie or fill with 0).
Check for duplicates or obvious outliers in key numeric columns (runtime, meta_score, gross).
Step 5 will be complete after these checks, and dataset will be ready for exploratory analysis.
