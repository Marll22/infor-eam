# https://support.infor.com/esknowbase/root/DLPublic/66368/Infor%20EAM%20Auto-GeneratingWOs.pdf

- **Source URL:** https://support.infor.com/esknowbase/root/DLPublic/66368/Infor%20EAM%20Auto-GeneratingWOs.pdf
- **Source Type:** Official Vendor
- **Format:** PDF (extracted text)
- **Retrieved:** 2026-12-23

---

Infor EAM Auto-Generating PM
Schedule and Maintenance Pattern
WOs

---

Copyright © 2020 Infor
Important Notices
The material contained in this publication (including any supplementary information) constitutes and contains
confidential and proprietary information of Infor.
By gaining access to the attached, you acknowledge and agree that the material (including any modification,
translation or adaptation of the material) and all copyright, trade secrets and all other right, title and interest therein,
are the sole property of Infor and that you shall not gain right, title or interest in the material (including any
modification, translation or adaptation of the material) by virtue of your review thereof other than the non-exclusive
right to use the material solely in connection with and the furtherance of your license and use of software made
available to your company from Infor pursuant to a separate agreement, the terms of which separate agreement shall
govern your use of this material and all supplemental related materials ("Purpose").
In addition, by accessing the enclosed material, you acknowledge and agree that you are required to maintain such
material in strict confidence and that your use of such material is limited to the Purpose described above. Although
Infor has taken due care to ensure that the material included in this publication is accurate and complete, Infor cannot
warrant that the information contained in this publication is complete, does not contain typographical or other errors,
or will meet your specific requirements. As such, Infor does not assume and hereby disclaims all liability,
consequential or otherwise, for any loss or damage to any person or entity which is caused by or relates to errors or
omissions in this publication (including any supplementary information), whether such errors or omissions result from
negligence, accident or any other cause.
Without limitation, U.S. export control laws and other applicable export and import laws govern your use of this
material and you will neither export or re-export, directly or indirectly, this material nor any related materials or
supplemental information in violation of such laws, or use such materials for any purpose prohibited by such laws.

Trademark Acknowledgements
The word and design marks set forth herein are trademarks and/or registered trademarks of Infor and/or related
affiliates and subsidiaries. All rights reserved. All other company, product, trade or service names referenced may be
registered trademarks or trademarks of their respective owners.

Publication Information
Release: Infor EAM 11.6
Publication date: July 29, 2020

---

Contents

Contents

About this brief..................................................................................................................................... 4
Related documents .......................................................................................................................... 4
Contacting Infor................................................................................................................................ 4
Overview ............................................................................................................................................... 5
Configuration requirements................................................................................................................ 6
Configuring automatic work order generation ................................................................................. 6
Completing alert configuration ......................................................................................................... 8
Alert results ........................................................................................................................................ 12
Auto-generated WO sessions........................................................................................................ 12
Work orders for auto-generated WO sessions .............................................................................. 15
Additional available configurations ................................................................................................. 16

Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs | 3

---

About this brief

About this brief

This brief provides conceptual information for the Infor EAM Auto-Generating PM Schedule and
Maintenance Pattern WOs in the EAM application. It includes general information about the screens.
This brief is intended to supplement the documentation on this feature. It is not comprehensive and
may not include all the details about this functionality.

Related documents
See these documents on the Infor Support Portal for more detailed instructions:
•

Infor EAM System Administrator Guide

•

Infor EAM User Guide

•

Infor EAM Reports User Guide

Additional documentation is available on the portal. To access documentation, select Search <
Browse Documentation. If we update this document after the product release, we will post the new
version on the portal. We recommend that you check this portal periodically for updated
documentation.

Contacting Infor
If you have questions about Infor products, go to Infor Concierge at https://concierge.infor.com/ and
create a support incident.
If you have comments about Infor documentation, contact documentation@infor.com.

4 | Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs

---

Overview

Overview

Most EAM users are familiar with the traditional method of generating or creating work orders based
on PM schedules or Maintenance Patterns using the Generate WOs screen.
However, if for example, a user generally enters the same parameter values including the number of
days in the future they want to create these work orders through, every time they use the Generate
WOs screen; it would be useful to be able to schedule these tasks with saved parameter values so
they can run automatically on a pre-scheduled basis.
The system will use Grid Designer (formerly, User Defined Grids) and Alert Management (formerly,
Alerts) to generate or create PM Schedule and Maintenance Pattern work orders automatically.
Four new UDGs and four new Alerts are being delivered in the system for this purpose. Each Alert
will use its associated UDG to query the records necessary for processing, then process them to
generate or create work orders. Each Alert will process one of the following types:
•

Fixed/Variable PM Schedules

•

Duplicate PM Schedules

•

Maintenance Patterns (MPs)

•

Duplicate Maintenance Patterns

Each of the four types above can therefore have its own set of generate parameter values and
execution schedule.
The Auto-Generated WO Sessions screen allows a user to view the results of the alerts that are
running in the background to generate or create work orders. When one of these alerts runs, a
session is created. Although the released work orders are available in the system, they are
associated to the session so results can be viewed using this new screen.
Note:
•

This functionality only applies to frequency based PMs and MPs. It does NOT apply to meter
based.

•

If the PPMSTAT install parameter is set to ‘R’ (Released), the new alerts will NOT successfully
create non-duplicate PM or non-duplicate MP work orders because they are always created in
the released status.

Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs | 5

---

Configuration requirements

Configuration requirements

Configuring automatic work order generation
1

Activate the Alert Management job.

6 | Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs

---

Configuration requirements

2

Add the Auto-Generated WO Sessions screen to the menu.

3

Create the PM Schedule or Maintenance Pattern.
PM Schedules must be approved and have equipment with a Due Date populated.

Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs | 7

---

Configuration requirements

MPs must have equipment that is Active with a Due Date.

Completing alert configuration
1

Ensure the Generate WOs check box is selected.

8 | Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs

---

Configuration requirements

2

Populate required grid parameters WO Org. and Generate Through Days. These are like the
Organization and Generate Through parameter values on the Generate WOs screen; however,
instead of entering a date to generate through, the number of days from the system date for
which to generate work orders should be entered.

3

Indicate the alert user defined grid field that holds the date through which work orders should be
created. This is only necessary for the two duplicate-based alerts. The alert needs an actual date
through which to generate. The grid calculates this date by adding the Generate Through Days
grid parameter value to the system date. This field is pre-populated for the delivered alerts.

Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs | 9

---

Configuration requirements

4

Verify that records exist in the Preview Grid popup of the alert. Notice that for duplicate grids,
each record does NOT represent a work order. That is because each duplicate grid record can
generate multiple work orders depending on the Generate Through value. The non-duplicate
grid, however, contains a work order number and therefore, each record in the grid will generate
a single work order in the system.

10 | Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs

---

Configuration requirements

5

Activate the alert, populate the Next Evaluation Date, and click Save.

Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs | 11

---

Alert results

Alert results

When the alert Next Evaluation Date/Time passes and the Alert Management job runs, the system
will process the records in the alert grid into a temporary table where the work order generation
process is executed to create or release PM/MP work orders. This is the same temporary table used
to view/select work orders for generation on the Work Orders tab for the Generate WOs screen. The
difference when populating this table using the alerts is that the generate process is run
automatically for all records processed into the temporary table.
Because these alerts run in the background, we need a way for users to view the process results
and print their work orders. Therefore, a new screen called Auto-Generated WO Sessions was
created.

Auto-generated WO sessions
This new screen has two list only tabs: List View and Work Orders. While the Work Orders tab is
used to view work orders created or generated by the alert, the List View contains sessions that are
created to group together all the work orders that were created or generated by executing an alert.
Each time a generate work order alert runs, it first creates a session and then the work orders
associated to that session.
If a generate WOs alert runs, the system will always create a session record even if no work orders
are successfully created or generated.
A session record contains several key pieces of information:
•

Session: System generated sequence number that is unique for each alert evaluation.

•

Status: The status of the session. There are three status options:
•

In Process

•

Complete, No Errors

•

Complete, Contains Errors

•

Alert: Code of the alert that created the session.

•

Description: Description of the alert that created the session. Update the alert description if you
would like a more descriptive display for each session record in the Description field.

•

Evaluation Date: Date the alert ran and created the resulting session.

•

No. Successful: Number of work orders that were either created or released in the session. This
does not include records with errors or bypassed work orders.

12 | Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs

---

Alert results

•

No. In Error: Number of work orders that have errors in the session. See the Error Message
column on the Work Order tab.

•

No. Bypassed: Number of work orders that were bypassed due to nesting in the session.

•

Total Processed: = No. Successful + No. In Error + No. Bypassed

A Session record can be selected and one of two report buttons clicked to execute the associated
report. These buttons run the same reports as the existing buttons on the Work Order tab for
Generate WOs screen. Each report will contain the work orders for the selected Session.
•

Print Work Orders: Print Work Order – Comprehensive (WZJOBF). The report associated to
this button can be changed on the Screens screen for screen code WSSESS (Auto-Generated
WO Sessions).

•

Print Summary: Batch Work Order Generation Summary (WZBWOG). The report associated to
this button is hard coded and therefore, cannot be changed.

Note:
•

Setup email triggers based on the results displayed in the session record itself, for example, on
insert, send email if No. In Error <> 0. Do this, if for example, you do not want to go to the AutoGenerated WO Sessions screen unless a session contains an error.

•

Sessions and their work order records will be maintained in the temporary table for the number
of days specified in the new Org. Option called DELWOSES. The default value for this org.
option is 90 days.

•

Work orders displayed on the Work Order tab for Generate WOs screen will not be visible on this
new screen or vice versa.

•

Status Authorization, Electronic Signature, Department Security, and Job Type Authorizations
validations are performed on the work orders created or generated. If a validation fails, the
corresponding error will be displayed in the Error Message column for each record on the Work
Order tab.
•

Because the process used runs in the background, the R5 user is used to perform the
validations above i.e. R5 user must have Status Authorizations to go from the ‘-‘ status to
‘<WORKWOST parameter value>’ status when creating duplicate PMs/MPs work orders and
from the ‘<PPMSTAT parameter value>’ status to ‘<WORKWOST parameter value>’ status
when creating non-duplicate PMs/MPs work orders.
•

In addition, for duplicate PMs/MPs, the work order Created By will be R5.

Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs | 13

---

Alert results

•

There is no method of capturing electronic signatures for this background process; therefore,
errors will occur if electronic signature is setup for the appropriate status change, that is, it is
not possible to auto-generate WOs if electronic signatures are required for the status change
involved. An error will be displayed for all work orders in the session.

14 | Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs

---

Alert results

Work orders for auto-generated WO sessions
Work orders that are in the temporary table because of a generate WO alert can be seen on this tab
for the selected session. This tab contains the same information as the corresponding tab on the
Generate WOs screen.
Successfully created or generated work orders, work orders in error, and bypassed work orders will
be displayed here.
Both reports can also be executed from this tab as well. The report will always include all work
orders in the session. A record does not need to be selected on this tab prior to running one of these
reports.

Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs | 15

---

Additional available configurations

Additional available configurations

IMPORTANT: Delivered Alerts are not protected; however, Infor recommends that these delivered
Alerts not be updated. If something does not work correctly with user created WO generation alerts,
you will not have the delivered alerts to revert to if they are updated.
If the delivered Alerts work for you as delivered, use them to generate your PM/MP work orders. If
you want additional control, or options, these recommended additional configurations are available:
•

Create new UDGs for use with generate WO alerts. This may be done if, for example, you want
to see different or additional fields in the grid.
•

Ensure the Grid Type for the new UDG is Alert Management.

•

Parameters tab – Ensure you have a parameter for the WO organization and the Generate
Through Days (that is, number of days from system date through which to generate or
create).

•

Fields tab - Ensure you have at least the fields marked as Grid Key fields on the delivered
UDGs, depending on what type of PM/MP your new grid will display.

•

•

For non-duplicate PMs/MPs, add a due date field.

•

For duplicate PMs/MPs, add a generate through (date) field.

Activate the UDG.

Note: Delivered UDGs are protected; therefore, they cannot be updated.
•

Create new generate WO alerts. This may be done if you want to create or generate PM/MP
work orders on a different frequency for DEPT1 vs. DEPT2, for example.
•

Associate the UDG created for this purpose and choose key field(s).

•

Ensure the Generate WOs checkbox is selected for the new alert.

•

Generate WOs tab – Ensure the appropriate PM Schedule/Maintenance Pattern Type is
selected. In the Generate Through Field, select the grid field that displays the date through
which work orders will be created through, for duplicate PMs/MPs only.

•

Grid Parameters – Ensure all the grid parameters are added.

Note: When working with the Generate Duplicate PM Work Orders Alert, make sure that both grid
key fields are populated:
•

Grid Key Field 1 – Set to the primary key of the grid (‘pk’ on delivery)

•

Grid Key Field 2 - Set to grid field that holds pm revision (‘pmrevision’ on delivery).
If both fields are not populated as stated above, the grid records will not be processed
when the alert executes. These fields are populated correctly on delivery and will be

16 | Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs

---

Additional available configurations

successfully copied if the alert itself is copied; however, if the grid Dataspy is changed
these values will need to be populated manually.

Infor EAM Auto-Generating PM Schedule and Maintenance Pattern WOs | 17