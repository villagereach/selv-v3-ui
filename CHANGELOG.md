1.3.1 / WIP
===================
Improvements:
- [SELV3-911](https://openlmis.atlassian.net/browse/SELV3-911)
  - Accepted the pre-2011 Mozambican plate format (AAA1234, written without separators like the current one) for the truck registration in the Confirm Shipment modal, alongside the current format (AAA123XX).

1.3.0 / 2026-11-16
===================
New functionality:
- [SELV3-845](https://openlmis.atlassian.net/browse/SELV3-845)
  - Added the Exchange Rate administration screen showing the current USD-MZN rate, its history, and a modal for entering a new rate.
  - Added the label of the EXCHANGE_RATE_MANAGE right on the role edit form, which showed the raw message key.
- [SELV3-846](https://openlmis.atlassian.net/browse/SELV3-846)
  - Extended the Confirm Shipment modal with additional shipment fields (number of volumes, number of ice packs, person responsible for packing, truck and trailer registration, security seal), submitted to the fulfillment extension endpoint.

Improvements:
- [SELV3-886](https://openlmis.atlassian.net/browse/SELV3-886)
  - Upgraded to the OpenLMIS 3.20.2 UI modules (reference-ui 5.2.16); SELV printouts are kept
  - Removed overrides now covered by core and the unused Equipment UI module
  - Orders can be cancelled from the shipment view, and the CANCELLED status is shown and filterable
  - Physical inventory: added barcode scanning, the Pack Size column and a Delete button for products added by mistake
  - Content Security Policy enabled again; external dashboards (Superset, PowerBI) are allowed via SUPERSET_URL and EXTERNAL_DOMAINS
  - Role page labels for the Cancel stock events and View price changes rights (until they come with core referencedata-ui)
  - The language selector offers only English and Portuguese
  - Portuguese uses "stock" instead of the Brazilian "estoque" on the role page, the proof of delivery and the requisition supplying facility column
  - Added a "New UI" button next to the language picker; it opens the new OpenLMIS UI served under the path given by the `NEW_UI_URL` environment variable (for example `/v2/`); the button is hidden where the variable is not set
  - A failing health check no longer removes the UI from Consul ([SELV3-891](https://openlmis.atlassian.net/browse/SELV3-891))
- [SELVSUP-72](https://openlmis.atlassian.net/browse/SELVSUP-72)
  - Confirming a shipment with all quantities equal to 0 is blocked with an error instead of a Yes/No prompt.

1.2.0 / 2026-06-09
===================
Changes:
- [SELV3-748](https://openlmis.atlassian.net/browse/SELV3-748)
  - Changed CCE Capacity endpoint.

Bug Fixes:
- [SELVSUP-61](https://openlmis.atlassian.net/browse/SELVSUP-61)
  - Fixed scrolling issue in Orders Summary modal.

1.1.16 / 2026-03-17
===================
Improvements:
- [SELVSUP-57](https://openlmis.atlassian.net/browse/SELVSUP-57)
  - Add sorting and filtering in the **Orders → Manage Proof of Delivery**.

1.1.15 / 2026-03-09
===================
Bug Fixes:
- [SELVSUP-51](https://openlmis.atlassian.net/browse/SELVSUP-51)
  - Fixed bug with date selection at confirm shipment when no physical inventory was created in the facility.

Improvements:
- [SELV3-814](https://openlmis.atlassian.net/browse/SELV3-814)
  - Added the ability to deactivate a batch of stock cards.
- [SELVSUP-17](https://openlmis.atlassian.net/browse/SELVSUP-17)
  - Get rid of hardcoded field names and use translations (reports).
- [SELVSUP-14](https://openlmis.atlassian.net/browse/SELVSUP-14)
  - Recalculate input quantity to doses

1.1.14 / 2025-04-29
===================
Improvements:
- [SELVSUP-41 & SELVSUP-42](https://openlmis.atlassian.net/browse/SELVSUP-42)
  - Added default reasons for Issue and Receive stock movements.
- [SELVSUP-20](https://openlmis.atlassian.net/browse/SELVSUP-20)
  - Added missing translations.

1.1.13 / 2025-02-02
===================
Improvements:
- [SELVSUP-6](https://openlmis.atlassian.net/browse/SELVSUP-6)
  - Added XLSX export support for the Stock on Hand report.
  - Updated all dropdowns in the search form to use the Select2 plugin for consistent styling, improved filtering, and clearable inputs.

1.1.12 / 2025-01-15
===================
New Features:
- [SELV3-752](https://openlmis.atlassian.net/browse/SELV3-752)
  - Introduced the Dashboard feature from reference-ui core version 5.2.10.

1.1.11 / 2024-12-17
===================
Bug Fixes:
- [SELVSUP-36](https://openlmis.atlassian.net/browse/SELVSUP-36)
  - Fixed an issue with editing the `Receibido` column.
