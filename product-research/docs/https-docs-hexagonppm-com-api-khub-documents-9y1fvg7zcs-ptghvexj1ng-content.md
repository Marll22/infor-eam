# https://docs.hexagonppm.com/api/khub/documents/9Y1fvg7ZcS~ptGHVexj1ng/content

- **Source URL:** https://docs.hexagonppm.com/api/khub/documents/9Y1fvg7ZcS~ptGHVexj1ng/content
- **Source Type:** Official Vendor
- **Format:** PDF (extracted text)
- **Retrieved:** 2026-12-23

---

HxGN EAM Equipment Hierarchy
Version 12.3
November 2025

---

Copyright
Copyright © 2025-2026 Hexagon AB and/or its subsidiaries and affiliates. All Rights Reserved.
This computer program, including software, icons, graphic symbols, documentation, file formats, and audio-visual displays; may be
used only as pursuant to applicable software license agreement; contains confidential and proprietary information of Intergraph
Corporation or a Hexagon Group Company and/or third parties which is protected by patent, trademark, copyright law, trade secret
law, and international treaty, and may not be provided or otherwise made available without proper authorization from Hexagon AB
and/or its subsidiaries and affiliates.

U.S. Government Restricted Rights Legend
Use, duplication, or disclosure by the government is subject to restrictions as set forth below. For civilian agencies: This was
developed at private expense and is "restricted computer software" submitted with restricted rights in accordance with
subparagraphs (a) through (d) of the Commercial Computer Software - Restricted Rights clause at 52.227-19 of the Federal
Acquisition Regulations ("FAR") and its successors, and is unpublished and all rights are reserved under the copyright laws of the
United States. For units of the Department of Defense ("DoD"): This is "commercial computer software" as defined at DFARS
252.227-7014 and the rights of the Government are as specified at DFARS 227.7202-3.
Unpublished - rights reserved under the copyright laws of the United States.
Intergraph Corporation, Hexagon’s Asset Lifecycle Intelligence Division
305 Intergraph Way
Madison, AL 35758

Documentation
Documentation shall mean, whether in electronic or printed form, User's Guides, Installation Guides, Reference Guides,
Administrator's Guides, Customization Guides, Programmer's Guides, Configuration Guides and Help Guides delivered with a
particular software product.

Other Documentation
Other Documentation shall mean, whether in electronic or printed form and delivered with software or on Intergraph Smart® Support,
SharePoint, box.net, or the Hexagon documentation web site, any documentation related to work processes, workflows, and best
practices that is provided by Hexagon as guidance for using a software product.

Terms of Use
a.

Use of a software product and Documentation is subject to the End User License Agreement ("EULA") delivered with the
software product unless the Licensee has a valid signed license for this software product with Intergraph Corporation,
Hexagon’s Asset Lifecycle Intelligence Division (“Hexagon”), a Hexagon Group Company. If the Licensee has a valid signed
license for this software product with Hexagon, the valid signed license shall take precedence and govern the use of this
software product and Documentation. Subject to the terms contained within the applicable license agreement, Hexagon gives
Licensee permission to print a reasonable number of copies of the Documentation as defined in the applicable license
agreement and delivered with the software product for Licensee's internal, non-commercial use. The Documentation may not be
printed for resale or redistribution.

b.

For use of Documentation or Other Documentation where end user does not receive a EULA or does not have a valid license
agreement with Hexagon, Hexagon grants the Licensee a non-exclusive license to use the Documentation or Other
Documentation for Licensee’s internal non-commercial use. Hexagon gives Licensee permission to print a reasonable number
of copies of Other Documentation for Licensee’s internal, non-commercial use. The Other Documentation may not be printed for
resale or redistribution. This license contained in this subsection b) may be terminated at any time and for any reason by
Hexagon by giving written notice to Licensee.

Disclaimer of Warranties
Except for any express warranties as may be stated in the EULA or separate license or separate terms and conditions, Hexagon
disclaims any and all express or implied warranties including, but not limited to the implied warranties of merchantability and fitness
for a particular purpose and nothing stated in, or implied by, this document or its contents shall be considered or deemed a
modification or amendment of such disclaimer. Hexagon believes the information in this publication is accurate as of its publication
date.
The information and the software discussed in this document are subject to change without notice and are subject to applicable
technical product descriptions. Hexagon is not responsible for any error that may appear in this document.
The software, Documentation and Other Documentation discussed in this document are furnished under a license and may be used
or copied only in accordance with the terms of this license. THE USER OF THE SOFTWARE IS EXPECTED TO MAKE THE FINAL
EVALUATION AS TO THE USEFULNESS OF THE SOFTWARE IN HIS OWN ENVIRONMENT.
Hexagon is not responsible for the accuracy of delivered data including, but not limited to, catalog, reference and symbol data. Users
should verify for themselves that the data is accurate and suitable for their project work.

HxGN EAM Equipment Hierarchy

2

---

Limitation of Damages
IN NO EVENT WILL HEXAGON BE LIABLE FOR ANY DIRECT, INDIRECT, CONSEQUENTIAL INCIDENTAL, SPECIAL, OR
PUNITIVE DAMAGES, INCLUDING BUT NOT LIMITED TO, LOSS OF USE OR PRODUCTION, LOSS OF REVENUE OR PROFIT,
LOSS OF DATA, OR CLAIMS OF THIRD PARTIES, EVEN IF HEXAGON HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH
DAMAGES.
UNDER NO CIRCUMSTANCES SHALL HEXAGON’S LIABILITY EXCEED THE AMOUNT THAT HEXAGON HAS BEEN PAID BY
LICENSEE UNDER THIS AGREEMENT AT THE TIME THE CLAIM IS MADE. EXCEPT WHERE PROHIBITED BY APPLICABLE
LAW, NO CLAIM, REGARDLESS OF FORM, ARISING OUT OF OR IN CONNECTION WITH THE SUBJECT MATTER OF THIS
DOCUMENT MAY BE BROUGHT BY LICENSEE MORE THAN TWO (2) YEARS AFTER THE EVENT GIVING RISE TO THE
CAUSE OF ACTION HAS OCCURRED.
IF UNDER THE LAW RULED APPLICABLE ANY PART OF THIS SECTION IS INVALID, THEN HEXAGON LIMITS ITS LIABILITY
TO THE MAXIMUM EXTENT ALLOWED BY SAID LAW.

Export Controls
Intergraph Corporation, Hexagon’s Asset Lifecycle Intelligence division (“Hexagon”), and a Hexagon Group Company’s software
products and any third-party Software Products obtained from Hexagon, its subsidiaries, or distributors (including any
Documentation, Other Documentation or technical data related to these products) are subject to the export control laws and
regulations of the United States. Diversion contrary to U.S. law is prohibited. These Software Products, and the direct product
thereof, must not be exported or re-exported, directly or indirectly (including via remote access) under the following circumstances:
a.

To Cuba, Iran, North Korea, Syria or the Crimean, "Donetsk People's Republic", "Luhansk People's Republic", or Sevastopol
regions of Ukraine, or any national of these countries.

b.

To any person or entity listed on any U.S. government denial list, including but not limited to, the U.S. Department of Commerce
Denied Persons, Entities, and Unverified Lists, http://www.bis.doc.gov/complianceandenforcement/liststocheck.htm, the U.S.
Department of Treasury Specially Designated Nationals List. Visit www.export.gov for more information or follow this link for the
screening tool: https://legacy.export.gov/csl-search.

c.

To any entity when Licensee knows, or has reason to know, the end use of the Software Product is related to the design,
development, production, or use of missiles, chemical, biological, or nuclear weapons, or other un-safeguarded or sensitive
nuclear uses.

d.

To any entity when Licensee knows, or has reason to know, that an illegal reshipment will take place.

Any questions regarding export/re-export of relevant Hexagon software product, customized software, Technical Data and/or thirdparty software obtained from Hexagon, its subsidiaries or distributors, should be addressed to Hexagon’s Export Compliance
Department, 305 Intergraph Way, Madison, Alabama 35758 USA or at exportcompliance@intergraph.com. Customer shall hold
harmless and indemnify Hexagon and a Hexagon Group Company for any causes of action, claims, costs, expenses and/or
damages resulting to Hexagon or a Hexagon Group Company from a breach by Customer.

Trademarks
Intergraph®, the Intergraph logo®, Intergraph Smart®, SmartPlant®, SmartMarine, SmartSketch®, SmartPlant Cloud®, PDS®,
FrameWorks®, I-Route, I-Export, ISOGEN®, SPOOLGEN, SupportManager®, SupportModeler®, SAPPHIRE®, TANK, PV Elite®,
CADWorx®, CADWorx DraftPro®, GTSTRUDL®, CAESAR II®, and HxGN SDx® are trademarks or registered trademarks of
Intergraph Corporation or its affiliates, parents, subsidiaries. Hexagon and the Hexagon logo are registered trademarks of Hexagon
AB or its subsidiaries. Other brands and product names are trademarks of their respective owners.
The following are trademarks and service marks owned by Intergraph Corporation d/b/a Hexagon or its subsidiaries worldwide:
hexagonppm.com/trademarks.

HxGN EAM Equipment Hierarchy

3

---

Overview

HxGN EAM Equipment Hierarchy
This brief provides conceptual information for the equipment hierarchy feature of the EAM
application. This brief is intended to supplement the documentation of this feature. It is not
comprehensive and may not include all the details about this functionality.

Intended audience
This brief is intended for capital planners, buyers, and operations managers who need to make
decisions regarding the replacement of capital assets.

---

Overview

Overview

Equipment Hierarchy in HxGN EAM is as infinite as it is implemented differently. Everybody does it
differently. Everybody has their reasons to do it the way they do it. Any decision on the equipment
hierarchy, or structure as it is often referred to, is the most important decision you will make
regarding the implementation of HxGN EAM.
This document describes the underlying principles of the hierarchy, which will give you a guideline
on which to base your decisions.

---

Equipment types

Equipment types

Equipment is identified by type. HxGN EAM recognizes three different types of equipment. You are
free to create more types as required, but every user type you create still must be associated to one
of the three system types. The three system types are position, asset, and system. There are also
locations. Many see locations as equipment as well, simply because you can write work orders
against locations as you can against positions, assets, and systems. While locations are not
technically equipment, they are included in this discussion of equipment types.

Positions
A position is often referred to as a functional position, a function, or a process location. A position is
the design of a certain function that is required. A function could be a 'process location' (pumping
100 gallons of water per minute) or a function could be a 'safe place for people to work' (building,
facility).
A position can be a fixed asset that never moves, like a road, bridge, or building. The fact that it
cannot move also means that it cannot be kept in the storeroom as a spare.

Assets
An asset is physical, touchable object that is maintained. A designed function (position) is still no
more than a piece of paper. You cannot replace the oil of a piece of paper. A position only starts
functioning after you have installed the physical pump or electric motor, after you have erected the
building, or created the road and the bridge.
Assets are also movable. An asset can be removed from its position (function) and replaced by
another asset to take over that position. Following the definitions of asset and position, this means
that the examples of a pump and motor are assets in HxGN EAM.
Assets are stockable. An old asset can be repaired and moved into the storeroom for later use on
the same or totally unrelated position. Assets can also be purchased as spare parts in case of a
quick replacement on a certain position.

---

Equipment types

Systems
A system is a grouping mechanism used to relate positions and assets, and systems themselves for
that matter, for a variety of purposes including the following:
a

Cost reporting, e.g., all cost for HVAC in a certain building or all costs for all the buildings on
the campus.

b

Easily combining the history of the individual positions and assets to the group.

c

Easily recognizing relationships. For example, if this position is down that means these
related positions and assets are also down.

This grouping mechanism makes it easier to find positions and assets.

Locations
A location is the physical location of a position or an asset. It describes where the position or asset
can be found. As such it is only relevant if it is not already obvious based on any of the other
attributes of the position or asset. Meaning there is no need for a location if everyone can find it
based on the code, description or any other attribute of the position or asset.
Note that this description does not include systems because systems represent a group of positions
and assets and therefore likely represent multiple locations. However, if you need a Location for a
system, feel free to associate it.

---

Equipment hierarchy

Equipment hierarchy

This section describes the parent / child relationships supported in HxGN EAM.

Positions
Relationship

Type

Quantity

Organization of Relationship

Child

Position

Infinite

If the Position is specific, the child can be the same or
common. Else child must be common.

Child

Asset

Infinite

Same as for the Position child.

Parent

Position

1

If the Position is common, the parent can be the same
or any specific. Else parent must be the same specific.

Parent

Asset

1

Same as for the Position parent.

Parent

System

Infinite

If the Position is common, the parent can be the same
or any specific. Else parent can be the same specific or
common.

The number of child assets for one parent position is infinite, but with the Tag Option this number
will be limited to one. The Tag Option has one major function in that when you associate the
position to the work order the child asset will automatically become part of the history.
For many organizations, the tag number is a recognizable number that is often used in
communications and as the equipment of the work order. The tag number is ideally a position in
HxGN EAM. To include the asset in the history without the Tag Option you must write the work
order one level deeper against the asset. The Tag Option does not require that you do this
manually.
The advantages are as follows:
•

You do not need to know which asset is attached to the position.

•

You do not need to know if the position even has an asset associated.

•

You do not need to drill down in the hierarchy and write the work order against the asset.

---

Equipment hierarchy

Assets
Relationship

Type

Quantity

Organization of Relationship

Child

Position

Infinite

If the Asset is specific, the child can be the same or
common. Else child must be common.

Child

Asset

Infinite

Same as for the Position child.

Parent

Position

1

If the Asset is common, the parent can be the same or
any specific. Else parent must be the same specific.

Parent

Asset

1

Same as for the Position parent.

Parent

System

Infinite

If the Asset is common, the parent can be the same or
any specific. Else parent can be the same specific or
common.

Systems
Relationship

Type

Quantity

Organization of Relationship

Child

Position

Infinite

If the System is common, the child can be the same or
any specific. Else child can be the same specific or
common.

Child

Asset

Infinite

Same as for the Position child.

Child

System

Infinite

Same as for the Position child.

Parent

System

Infinite

If the System is common, the parent can be the same
or any specific. Else parent can be the same specific or
common.

If a common system can have children of any organization associated and each organization has a
different currency associated, it must be clear that the costs that roll up to this common system can
also represent different currencies.

Locations
Location is not a hierarchical component. Therefore, the relationship is called Attribute in this
section.

---

Equipment hierarchy

Relationship

Type

Organization of Relationship

Attribute of

Position

If the Position is specific, the Location can be the same or
common. Else Location must be common.

Attribute of

Asset

Same as for the Position attribute.

Attribute of

System

Same as for the Position attribute.

---

Implementation strategy

Implementation strategy

Designing the hierarchy may be the most important aspect of your implementation. Keeping the
above definitions of the different equipment types in mind use the following guidelines:
1

The position is the basic building block of the hierarchy.
Note: You can never go wrong with this choice. For every asset that was ever created, build,
installed, there always was a design before that.

2

Only create an asset if it will be tracked. This means the pump, or the motor, may be removed
from their position for a repair. Another pump or motor will at that time be installed to take over
the function of that position. The old pump or motor can then be repaired if needed, placed in the
store (return or repair receipt transaction) and issued out some time later to any other position
that requires it.
Note: If you have no intention of moving the asset, do not create one. Just creating the position
is sufficient.

3

The system is not a primary hierarchy element.
Note: Systems can be used for secondary hierarchical relationships once the main hierarchy is
in place. The main hierarchy should consist of positions and assets.

4

The location should not be used to create work orders.
Note: Location is used as an aid in finding equipment. If work must be performed on a ‘location’
on a regular basis, then define that location as a position.

5

Only deviate from these rules if you have good reasons to do so.

6

If mistakes are made or you alter your strategy, the hierarchy fields can be updated on individual
equipment records. In addition, many of the hierarchy fields can be updated for a batch of
records at once using the right-click option for Update Field in List View.

---

Facilities example

Facilities example

Possible facilities example implemented based on above guidelines:
•

Building (Position)
o

o

Floor (Position)


Room (Position)
•

Chair (Asset)

•

PC (Asset)

Elevator (Position)


Elevator Motor (Position)
•

o

Electric Motor (Asset)

Mechanical Room (Position)


Boiler (Position)



Chiller (Position)



Water Pump (Position)
•



Pump (Asset)

Heat Exchanger (Position)