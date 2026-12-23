# Demo Plan: Median House Value Histogram

1. Use `MedHouseVal` from `california_housing.csv`; values are in units of USD 100,000.
2. Implement `plot_price_histogram(frame, bins=20)` to reject non-positive or non-integer bin counts, convert values to dollars, and calculate histogram counts.
3. Draw the counts as Matplotlib bars, label the axes, return the figure and axes, and leave the input DataFrame unchanged.
4. Verify the function with a tiny DataFrame: check the count total, invalid-bin errors, and input preservation.

Status: implemented and verified.
