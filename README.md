# 🚛 Huinche

**The towing record insurers can trust.** Field app and dashboard for towing and roadside assistance companies: every job documented step by step, cryptographically sealed, and turned into the paperwork insurers need to pay.

<!-- ▼▼▼ DEMO VIDEO: drag your .mp4 here in the GitHub editor, then delete this line. ▼▼▼ -->

<p align="center"><b>🔗 Live demo available on request</b></p>

---

## The problem

In Chile (and most of Latin America) the person whose car gets towed almost never pays the tow truck. The **insurer** includes roadside assistance in the policy, subcontracts it to an **assistance company**, which subcontracts the job to a **small local towing company**. That last link, usually a business with 1 to 15 trucks, only gets paid if it can prove the job was done right: times, kilometers, photos before moving the car, inventory, pre-existing damage and signatures.

Today that proof lives in WhatsApp photos, paper forms and phone calls. Payments get delayed or rejected, and the most common dispute, *"the tow truck scratched my car"*, is lost for lack of evidence. On top of that, every assistance company asks for different documentation.

## What Huinche does

### 📱 Field app (for the driver)
The operator logs in with ID + PIN and the app walks them through the job:
- Timestamped, GPS-tagged photos taken **inside the app** (no old gallery photos), with a flashlight for night jobs.
- **AI reads the license plate and the odometer** from the photos.
- Vehicle inventory, pre-existing damage marked on a car diagram, and the customer's signature at pickup.
- Trip kilometers tracked by GPS, then delivery and the receiver's signature.
- **Works with zero signal** (tunnels, underground parking, rural roads): everything is saved and signed on the phone and syncs automatically when the connection returns.

### 🖥️ Owner dashboard
- **Live fleet map** and today's jobs.
- Alerts: missing photos, phones with unsynced data, truck documents about to expire.
- **Billing per client**, with Excel export.
- Every client (insurer or assistance company) is configurable: what they call the case number, required photos, required signatures, payment terms and rates.
- One-time invite links (copy, WhatsApp or QR) so drivers, office staff and clients fill in their own data.

### 📄 Automatic paperwork
Each job produces a **PDF report** ready for the insurer, downloadable one by one or as a ZIP per client together with the billing spreadsheet.

## Why insurers can trust it

This is the core of the product: the record is **tamper-evident**.

- Every action in the field is an event **signed with a cryptographic key unique to that phone** and chained to the previous one. Deleting, reordering or editing anything breaks the chain.
- Each photo is fingerprinted on the phone at the moment it is taken. If it is altered later, anywhere, it no longer matches.
- The database itself refuses to edit or delete the audit log.
- Every PDF report carries a **QR code**. Scanning it opens a public page that re-checks every signature and fingerprint on the spot and shows whether the record is authentic and intact.

The goal: a record so reliable that insurers end up requiring it from their towing providers.

## Who it is for

- **Towing and roadside assistance companies**, especially small fleets of 1 to 15 trucks.
- Their clients: **assistance companies, insurers, highway concessions and fleets** that need verifiable proof before paying.

## Status

🟡 **Working product, preparing pilot.** Field app (installable web app, runs on any basic Android), owner dashboard, PDF reports with public verification, and production deployment ready.

---

> 🔒 The source code is private. This repository shows what the product does and how it works.

**Pedro Pablo Vergara** · Industrial Engineering, Universidad Adolfo Ibáñez (Chile)
