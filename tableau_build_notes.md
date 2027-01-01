# Tableau build notes

Dashboard font: Georgia style classic serif.
Connect Tableau to data/tata1mg_medicine_refill_tableau_cleaned.csv.
Calculated field Flag Rate: AVG([refilled_on_time]) formatted as percentage.
Calculated field Total Value: SUM([order_value_inr]).
Worksheets: bar chart by therapy_area, monthly line chart, flag rate bar chart, scatter of days_late_refill against order_value_inr.
Filters: therapy_area, patient_segment, date month.
Honest note: dashboard.png is a preview rendered to this spec. No packaged Tableau workbook is included.
