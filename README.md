# Healthcare Operations and Workforce Dashboard

A four-page Power BI report on hospital staffing and access to care. It gives leaders one place to see who is on hand, who is arriving or leaving, which qualifications the team holds, and how many days patients wait for key services.

![Dashboard preview](Images/powerbi_dashboard.png)

**Tools:** Power BI

[View the report](https://cameron-batts.github.io/powerbi_healthcare_operations.html) · [PDF export](Reports/healthcare_operations_dashboard.pdf)

## Questions it answers

- How many personnel are assigned, deployed, inbound and outbound?
- How is staff spread across departments and categories?
- Which special qualifications (SEI codes) does the team hold, and where are the gaps?
- How many access-to-care days does each imaging service have, such as mammography, MRI and interventional radiology?

## What the report shows

- **Workforce snapshot:** 85 assigned personnel, with 4 deployed, 10 inbound and 13 outbound. 46 hold an SEI qualification.
- **Department and category views:** headcount by department and staff category.
- **Access to care:** days by imaging service, from 3 days for interventional radiology to 41 days for mammography screening.

## Design notes

- Staffing counts and qualification counts use different grains, because one person can hold more than one SEI code. Totals on the qualification views can therefore be higher than the headcount.
- Personnel movement (inbound and outbound) is shown next to current headcount so that upcoming gaps stand out.

## Notes

- This repository holds an export of the report. The source data is not included.

**Author:** Cameron Batts · [Portfolio](https://cameron-batts.github.io)
