# SC-300 Identity Lab — Integrated Learning Narrative  
## What We Configured, Why We Configured It, and What the Exam Is Really Testing

This lab was not about “setting up a tenant correctly.”
It was about **forcing Microsoft Entra to reveal its internal boundaries** so that exam questions stop feeling arbitrary.

Every configuration step was chosen because it exposes a **specific architectural fault line** that SC-300 questions repeatedly probe.

---

## Phase 0 — Establishing Administrative Authority

### What We Configured
We examined Security Defaults and deliberately chose to operate with them disabled, relying instead on Conditional Access.

### Why This Matters
Security Defaults exist because Microsoft cannot assume administrators understand identity systems. They provide a **coarse, opaque baseline**.

By disabling them, we intentionally:
- removed Microsoft’s hidden enforcement
- accepted responsibility for security outcomes
- made system behavior observable

### Exam Connection
Any SC-300 question that involves:
- custom Conditional Access
- named locations
- report-only testing

**implicitly assumes Security Defaults are disabled**, even if not stated.

This phase teaches you to identify *who owns enforcement*.

---

## Phase 1 — Users vs Roles: Identity Is Not Authority

### What We Configured
We created multiple users and selectively assigned directory roles (for example, Security Administrator).

### Why This Matters
Microsoft Entra treats users as **passive identity objects**.
What changes system behavior is **role context**.

Two users can:
- authenticate identically
- belong to the same tenant
- have radically different security treatment

Because the system evaluates **authorization context**, not identity alone.

### Exam Connection
SC-300 frequently asks why:
- one user is prompted for MFA
- another is blocked
- another can access admin blades

The answer is almost never “because they are different users.”
The answer is **role assignment and scope**.

---

## Phase 2 — App Registrations: Identity Before Access

### What We Configured
We created an App Registration and observed the automatic creation of its Enterprise Application.
We configured certificate-based authentication.

### Why This Matters
Microsoft separates:
- identity declaration (App Registration)
- runtime authorization (Enterprise Application)
- permission consent (Graph permissions)

This separation exists because identity lifecycles and permission lifecycles are different.

### Exam Connection
When SC-300 asks:
- “Which setting do you modify so an app can access X?”
- “Where do you assign permissions?”

It is testing whether you understand **identity objects are not authorization objects**.

This is the same pattern as:
- managed identity vs IAM
- user vs role
- app registration vs enterprise app

---

## Phase 3 — Delegated vs Application Permissions: Trust Radius

### What We Configured
We assigned both:
- delegated permissions (user context)
- application permissions (workload context)
and granted admin consent.

### Why This Matters
Delegated permissions say:
> “This app can do what the user could do.”

Application permissions say:
> “This app can act independently of users.”

This is a **trust expansion**, not a technical detail.

### Exam Connection
Any question mentioning:
- daemon apps
- background services
- client credentials flow

Is testing whether you recognize **user-bound vs directory-wide authority**.

“Maximize security” almost always implies:
- application permissions
- certificate authentication

---

## Phase 4 — Conditional Access: Signal Evaluation, Not Absolute Control

### What We Configured
We created Conditional Access policies using:
- named locations
- role scoping
- report-only mode

We observed behavior that did not align with naïve expectations.

### Why This Matters
Conditional Access does **not** own security outcomes.
It evaluates **signals** and proposes enforcement.

Other systems may:
- enforce MFA
- require registration
- override expectations

### Exam Connection
This phase explains why SC-300 questions often say:
- “evaluate the impact”
- “use report-only”
- “minimize disruption”

The exam is testing whether you understand that **CA is one signal processor among several**, not a master switch.

---

## Phase 5 — Identity Protection: Probability Over Rules

### What We Configured
We studied sign-in risk and user risk conceptually, then later implemented risk-based Conditional Access policies using those signals (in report-only).

### Why This Matters
Identity Protection does not ask:
> “Did a rule break?”

It asks:
> “How likely is compromise?”

That’s why:
- sign-in risk is event-based
- user risk is identity-based

And why remediation differs:
- MFA vs password reset

### Exam Connection
Any SC-300 question that mentions:
- password spray
- leaked credentials
- “automatically remediate”
- “minimize admin effort”

Is pointing to **risk-based control**, not static Conditional Access logic.

---

## Phase 6 — Access Reviews: Governance, Not Security

### What We Configured
We created:
- a security group
- members and owners
- a standalone access review with auto-removal

### Why This Matters
Security answers:
> “Can this happen?”

Governance answers:
> “Should this still be true?”

Access Reviews exist because permissions accumulate silently.

### Exam Connection
Questions about:
- periodic review
- removing stale access
- least privilege over time

Are **never Conditional Access questions**.
They are governance questions.

Owners decide.
Systems enforce.
Admins define process.

---

## Phase 7 — Workload Identities: Pattern Recognition Phase

### What We Configured
We consolidated understanding of:
- app identity
- workload authentication
- permission scope

### Why This Matters
At this point the repeating architectural pattern becomes clear:

Identity → Authorization → Scope → Enforcement

Humans, apps, and workloads all follow it.

### Exam Connection
SC-300 often swaps nouns but keeps the pattern.
If you recognize the pattern, the question collapses.

---

## Phase 7.5 — Risk-Based Conditional Access: Integration Layer

### What We Configured
We created Conditional Access policies that consume:
- sign-in risk
- user risk
and left them in report-only.

### Why This Matters
Microsoft moved “risk policies” into Conditional Access.
The **model stayed the same**, the UI changed.

### Exam Connection
SC-300 does not test blade names.
It tests whether you know:
- which signal
- which response

“Sign-in risk policy” = CA policy with sign-in risk condition.

---

## Phase 8 — Defender for Cloud Apps: Post-Authentication Control

### What We Studied (Conceptual)
We examined:
- Cloud Discovery
- App risk scoring
- Conditional Access App Control
- Session vs access policies

### Why This Matters
Identity decides **who gets in**.
Defender for Cloud Apps decides **what they can do once inside**.

Conditional Access cannot:
- block downloads
- control copy/paste
- manage session behavior

### Exam Connection
Questions involving:
- unmanaged devices
- session control
- data exfiltration

Require **Defender for Cloud Apps**, not CA alone.

---

## Final Synthesis — What This Lab Actually Taught

This lab demonstrates that Microsoft Entra is:

- layered
- distributed
- probabilistic
- governance-aware

SC-300 is not testing memorization.
It is testing whether you can:

1. Identify which system owns the decision
2. Understand why enforcement might come from elsewhere
3. Choose the least disruptive, most scalable control

Once you see those boundaries, the exam stops feeling random.

That is the real outcome of this lab.
