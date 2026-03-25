# CareChain
## 🚨 The Problem

India records **1.5 lakh+ road accident deaths annually**. A significant percentage of victims arrive at hospitals **unconscious and unidentified** — with no medical history, no allergy information, and no emergency contact details.

### The Gap

```
                                              Patient arrives unconscious
                                                          ↓
                                              Hospital has NO information
                                                          ↓
                                            Doctors treat blindly — risk of:
                                      • Fatal drug reactions (unknown allergies)
                                    • Wrong blood transfusion (unknown blood group)
                                   • Missed critical conditions (epilepsy, diabetes)
                                                          ↓
                                             Family unreachable for hours
                                                          ↓
                                              Critical treatment delayed
```

**Existing systems like ABHA (Ayushman Bharat Health Account) require the patient to be conscious and cooperative to share their records.** There is no verified mechanism for emergency access when the patient cannot consent.

Studies show unidentified patients in Indian emergency rooms had a **median identification time of 76 hours** from admission — meaning hospitals wait up to three days to get a patient's name.

### Who is affected

| Stakeholder | Problem |
|---|---|
| **Patients** | Cannot advocate for themselves when unconscious |
| **Hospitals** | Lack life-saving information at the critical moment |
| **Police / Responders** | No verified way to connect an unidentified person to their medical profile |
| **Families** | Not notified until hours later |

---

## 💡 The Solution

**CareChain** is a tri-party verified emergency medical identity platform — the only system that works even when the patient is **unconscious**.

<!-- 📸 INSERT IMAGE: System flow diagram -->
<!-- Recommended: A clean diagram showing Patient → Hospital → Police → Access flow -->
<!-- File suggestion: /assets/diagrams/system-flow.png -->

### How it works in 60 seconds

1. **Patient registers** — gets a unique `CareChain ID` (e.g. `CC-4421-KA`) linked to their encrypted medical profile
2. **Emergency occurs** — hospital enters/scans the patient's CareChain ID
3. **Hospital submits access request** — tagged as Emergency or General Checkup
4. **Police station verifies** — authenticated via shared station credentials, approves or rejects
5. **Records unlocked** — hospital views full medical profile only after police approval
6. **SMS sent** — emergency contact notified automatically
7. **Audit log created** — every access event permanently recorded

### Why it's different

Unlike ABHA, unlike blockchain-based EMR systems, unlike traditional hospital records — CareChain is the **only system** that:
- Works when the patient is **unconscious**
- Requires **dual verification** (hospital + police) for emergency access
- Gives patients **full control** over their session lifecycle
- Works with **existing infrastructure** — no blockchain, no special hospital hardware

---

## ✨ Key Features

**Patient**
- Unique CareChain ID with emergency overview — blood group, allergies, conditions
- Full profile management with blood group selector (18 options including rare groups)
- View, verify, or dispute hospital-added records and prescriptions
- Approve / deny / end hospital access sessions

**Hospital**
- Patient lookup by name, father, mother, location, or CareChain ID
- Emergency mode (police verification) and General Checkup mode (patient approval)
- Add medical records — diagnosis, treatment, operative report, discharge summary
- Add prescriptions — multi-drug with dosage, frequency, and duration
- Cross-hospital record view on general approval

**Police Station**
- Shared station login — one email and password per station
- Approve or reject hospital emergency requests in real time
- Search patients for emergency identification
- Full patient record access for on-ground response

---
