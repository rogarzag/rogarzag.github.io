# HealthFirst Care | Hospital Operations

**Rodrigo Garza García** · IBM Business Analysis Capstone · Simulated multispecialty hospital

[Explore the case study](https://rogarzag.github.io/projects/healthfirst-care/) · [Executive presentation](https://rogarzag.github.io/projects/healthfirst-care/HealthFirst_Care.pdf) · [Dashboard](https://rogarzag.github.io/projects/healthfirst-care/dashboard.pdf)

## Where could the hospital reduce waiting?

Patients reported an average wait of **41.54 minutes** across 195 responses. The hospital also had a busy evening schedule. Of 191 bookings with a recorded time, 27 fell between 6 and 7 p.m. The records do not establish whether those visits accounted for the longer waits.

I recommended testing scheduling and check-in changes in one department. Staff would record arrival and consultation times and compare similar visits before and during the pilot. The proposed 20% reduction applies to waiting before the consultation. The case covers analysis and design only.

## Four workflows

| Process | Proposed change | What to check |
| --- | --- | --- |
| Appointment scheduling | Recheck availability before confirming a booking. | Two requests for the same slot produce one confirmation. |
| Patient check-in | Verify patient details once and check room and equipment availability. | Staff can find an alternative when a resource is unavailable. |
| IT support | Keep the request open until reception verifies the fix. | An unsuccessful fix goes back to IT. |
| Discharge | A single signed record automatically alerts nursing and administration in the same system. | Both teams confirm completion before departure. |

### Discharge planning

Nursing gives the patient instructions while administration reviews billing and completes the required exit checks. A billing discrepancy or a delay in giving instructions can still keep the patient waiting.

![Proposed discharge swimlane with automatic alerts and parallel tasks](./Swimlanes_4.png)

The existing discharge sequence needs staff confirmation. To evaluate the proposal, compare average minutes from medical authorization to actual departure before and during a trial. The case data contain no discharge timestamps.

## Project files

| Area | Documents and workbooks |
| --- | --- |
| Requirements | [Business requirements](./Capstone_Project_M01L01_BRD.pdf) · [Traceability matrix](./Capstone_Project_M01L02_RTM.xlsx) |
| Stakeholders and scope | [Engagement plan](./Capstone_Project_M02L01_Stakeholder_Analysis.pdf) · [Scope plan](./Capstone_Project_M02L02_Scope_Management.pdf) · [Work breakdown structure](./Capstone_Project_M02L02_WBS.xlsx) |
| Process analysis | [All 16 diagrams](./HealthFirst_Care_Workflows.pdf) · [Findings and recommendations](./Capstone_Project_M03L02_Swimlane_Diagrams.pdf) |
| Operations | [Analysis](./HealthFirst_Care_Operational_Analysis.pdf) · [Excel workbook](./Capstone_Project_M04L01_Data_Analysis.xlsx) |
| Risk management | [Risk register and SWOT](./Capstone_Project_M05L01_Risk_Register_SWOT.pdf) · [Mitigation and contingency plans](./Capstone_Project_M05L02_Risk_Matrix_Mitigation.pdf) |

[Professional website](https://rogarzag.github.io/) · [LinkedIn](https://www.linkedin.com/in/rodrigogarzamx/)
