---
layout: project
title: Engineering Ethics and Institutional Failure
semester: senior fall
course: MAE 4300
description: Ethics in Engineering Analysis of the Boeing 737 MAX Incident
image: /assets/images/boeing737max.png
---

<div align="center">
  <p><em>An Analysis of the Boeing 737 MAX Disasters</em></p>
</div>

<hr>

## Introduction

The crashes of Lion Air Flight 610 in October 2018 and Ethiopian Airlines Flight 302 in March 2019, resulting in the loss of 346 lives, represent a profound failure of both engineering ethics and regulatory oversight. Driven by intense commercial pressure to compete with Airbus without triggering costly pilot simulator retraining, Boeing adapted the Maneuvering Characteristics Augmentation System (MCAS) from a previous military aircraft for the 737 MAX to compensate for the aerodynamic pitch-up tendency of its larger CFM LEAP-1B engines. Rather than treating MCAS as a safety-critical flight control system, Boeing designed it to rely on a single Angle of Attack (AOA) sensor, omitted mention of it from pilot manuals, and made the AOA Disagree alert functional only when airlines purchased an optional indicator. Examining this disaster through the lens of stakeholder perspectives, professional codes of ethics, institutional culture, and the Luegenbiehl ethical decision-making framework reveals how commercial incentives eroded public safety.

---

## Competing Stakeholder Perspectives and Value Definitions

A central ethical breakdown in the 737 MAX case stemmed from conflicting definitions of core values, such as *responsibility*, *communication*, *safety culture*, and *trust*, among Boeing, the Federal Aviation Administration (FAA), and the flying public.

* **Responsibility:** Boeing largely treated responsibility as corporate ownership over a marketable product while diffusing individual engineering accountability across fragmented teams. The FAA viewed responsibility through a contractual, procedural lens, delineating compliance checkboxes under delegated authority agreements. Conversely, crash victims' families and the flying public would likely define responsibility as active, end-to-end accountability from every engineer, manager, and regulator involved in designing, certifying, and maintaining an airworthy aircraft.
* **Communication and MCAS:** Internally, Boeing treated MCAS as a minor software adaptation of an existing speed-trim system, assuming that disclosing its full authority to pilots or regulators was unnecessary. This asymmetry of information left pilots blind to why the aircraft was repeatedly forcing the nose down. Notably, a Lion Air crew on the flight immediately preceding Flight 610 only survived because an off-duty third pilot in the jumpseat recognized the runaway stabilizer and cut out the electric trim switches. This critical incident went unrecorded for the next day's crew, an oversight that may have helped the crew address the alert had it been communicated to them. For families and pilots, ethical communication requires proactive, accessible disclosure of any system capable of overriding human control.
* **Trust and Safety Culture:** A corporate framing of trust, which is the framing that Boeing was working with, is aimed at protecting shareholder value and maintaining smooth commercial relationships with airlines and regulators. The FAA operated on institutional trust that its corporate partner would transparently report safety-critical hazards. Meanwhile, passengers placed implicit trust in both engineers and regulators to hold human life above profit. When corporate incentives superseded that public trust, the resulting "sub-par corporate safety culture" normalized cutting corners.

---

## Engineering Responsibility and the ASME Code of Ethics

Evaluating the actions of Boeing's engineers and authorized representatives (ARs) against the American Society of Mechanical Engineers (ASME) Code of Ethics exposes acute conflicts between organizational loyalty and professional duty.

<div style="border-left: 4px solid #2c5282; padding: 12px 16px; margin: 20px 0; background-color: rgba(44, 82, 130, 0.05);">
  <strong>Core Ethical Conflict (ASME Canon 1 vs. Canon 4):</strong> While Canon 4 directs engineers to act as faithful agents for their employers, ASME's interpretive criteria establish that Canon 1 (holding paramount the safety, health, and welfare of the public) holds absolute precedence.
</div>

* **Public Safety vs. Employer Loyalty (Canon 1 vs. Canon 4):** ASME Canon 1 mandates that engineers *"hold paramount the safety, health, and welfare of the public,"* whereas Canon 4 directs engineers to act as *"faithful agents or trustees"* for their employers while avoiding conflicts of interest. During the MAX development, Boeing's dual-hatted ARs (employees paid by Boeing while working for the FAA) were placed in an inherent conflict of interest. While Canon 4 demands loyalty to an employer, ASME's interpretive criteria make clear that Canon 1 holds absolute precedence: engineers must never approve or sign off on designs that are unsafe to the public.
* **Competence, Integrity, and Truthful Disclosure (Canons 2, 6, and 7):** Canon 2 restricts engineers to performing services within their competence, Canon 6 requires associating only with reputable enterprises (and refusing to let corporate structures cloak unethical acts), and Canon 7 requires issuing objective, truthful statements that include all pertinent information. In 2016, a Boeing test pilot took 10 seconds to diagnose and respond to an uncommanded MCAS activation in a simulator, calling the situation "catastrophic", and internal ARs raised concerns that went unheeded or were never relayed to the FAA. Furthermore, Boeing's functional hazard assessments assumed pilots would diagnose and counter unintended MCAS inputs within seconds, failing to model the cognitive overload caused by simultaneous stick-shaker activation, *IAS DISAGREE*, and *ALT DISAGREE* alerts triggered by a single faulty AOA sensor. By certifying a single-point-of-failure system without complete disclosure in flight manuals, engineers and management failed to uphold the integrity and transparency demanded by Canons 6 and 7.

---

## Institutional Forces and Anti-Safety Culture at Boeing and the FAA

The engineering failures of the 737 MAX did not occur in a vacuum; they were produced by systemic institutional pressures within both Boeing and the FAA.

At Boeing, an aggressive "move fast" commercial culture prioritized schedule adherence, cost containment, and avoiding simulator training requirements over thorough systems engineering. Management leveraged the 737's status as a derivative of the 1967 airframe to certify the MAX under legacy rules rather than subjecting the whole integrated aircraft to modern certification standards. When engineers flagged concerns regarding repeated MCAS activations or missing AOA alerts, which Boeing knew were inoperable on the majority of delivered planes in 2017, yet planned to defer fixing until 2020, management treated these issues as acceptable business risks rather than disqualifying safety hazards.

Simultaneously, the FAA suffered from severe regulatory capture and resource constraints. Under the Organization Designation Authorization (ODA) program, the FAA delegated vast certification authority to Boeing itself, creating an environment where the regulator relied on the manufacturer's assurances rather than conducting independent technical reviews. Congressional investigations revealed that when FAA technical and safety experts objected to Boeing's design approaches, FAA management routinely overruled them to side with Boeing and keep the program on schedule. This dynamic devastated internal morale: in an internal FAA safety culture survey, 49% of employees reported believing that safety concerns would not be addressed. Even after a December 2018 FAA risk assessment (TARAM) projected up to 15 additional fatal crashes over the fleet's lifetime if MCAS remained unchanged, the agency delayed grounding the aircraft until after the second tragedy in March 2019.

---

## Practical Constraints on Ethical Action
### *Luegenbiehl Framework Step 9*

While the ideal ethical resolution required Boeing engineers and ARs to refuse certification of MCAS until redundant sensors, clear flight-deck alerts, and mandatory pilot training were implemented, several real-world constraints complicated individual agency:

1. **Organizational Pressure and Job Security:** Within a hierarchical corporate environment that rewarded speed and cost-cutting, refusing to sign off on certification risked retaliation, marginalization, or termination.
2. **Information Silos and Fragmented Responsibility:** Engineers working on isolated subsystems often lacked visibility into how MCAS interacted with cockpit alerting systems or how Boeing's flight-crew documentation teams were omitting MCAS from manuals.
3. **Regulatory Ambiguity and Normalized Compliance:** Because the FAA permitted derivative certification and delegated oversight to Boeing, engineers were conditioned to equate meeting minimum regulatory paperwork with achieving actual system safety.
4. **Assumed Systemic Backstops:** Individual engineers reasonably assumed that flight-test teams, upper management, FAA specialists, or international aviation authorities would catch major human-factors flaws before aircraft entered commercial service.

---

## Multi-Level Prevention Strategies
### *Luegenbiehl Framework Step 10*

Preventing similar sociotechnical disasters requires coordinated reforms across individual, organizational, and systemic levels:

* **Individual Level:** Engineers must receive practical ethics training focused on navigating conflicts between employer loyalty (Canon 4) and public safety (Canon 1), alongside rigorous documentation habits so safety concerns are formally recorded rather than buried in informal communications. Strengthening ties to external professional societies can also provide engineers with independent ethical counsel when facing internal management pressure. It's hard to place individual responsibility upon employees for an organizational culture that discourages or doesn't support them in incorporating ethical judgements as part of their workflow, however.
* **Organizational Level:** Aerospace manufacturers must establish structurally independent safety review boards empowered to halt design approvals without executive interference. Engineering workflows must break down silos by requiring holistic, human-factors testing (i.e., evaluating how multiple simultaneous cockpit alerts affect real-world pilot response, and actually using this feedback in the design process) and instituting binding whistleblower protections that shield employees who escalate safety risks.
* **Systemic Level:** Regulators must eliminate conflicted self-certification by restoring independent FAA engineering oversight, ensuring FAA technical experts cannot be overruled by managers prioritizing industry timelines. Furthermore, the FAA and international counterparts (such as EASA) should revise derivative-aircraft rules so major aerodynamic and automated flight-control modifications trigger full modern certification reviews and standardized diagnostic alerting across all transport-category aircraft.
