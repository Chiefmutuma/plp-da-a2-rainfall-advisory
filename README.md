# plp-da-a2-rainfall-advisory

Rainfall analysis for five counties (Nairobi, Nakuru, Kisumu, Mombasa, Machakos) to support SMS planting advice from a farmer-support NGO. The notebook cleans a hand-entered Machakos row, combines the data into a NumPy array, and calculates annual totals, monthly averages, wettest months, dry-month counts and planting windows.

## How to run

1. Install the dependency: `pip install -r requirements.txt`
2. Open `rainfall_analysis.ipynb` in Jupyter.
3. Restart the kernel and choose **Run All**. This regenerates `rainfall_summary.csv`.

## Planting advisory

- Plant the main-season crop in April and May in Nairobi, Nakuru, Kisumu and Mombasa, when two-month rainfall peaks.
- In Machakos, plan for the November to December short-rains window instead, and use water-saving methods where dry months are frequent.
- Caveat: two Machakos readings were invalid and were replaced with the county average of 68 mm, so advice for Machakos should be confirmed against station records.
