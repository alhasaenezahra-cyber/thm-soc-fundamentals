# SOC Investigation Report

## Scope

This case study documents Level 1 alert triage during the TryHackMe SOC Fundamentals guided simulation. I investigated a high-severity alert for possible port scanning using the network records available in the training SIEM.

## Investigation

| Step | Work performed |
| --- | --- |
| Acknowledge | Reviewed the alert severity and activity category to establish the starting priority. |
| Correlate | Identified the two endpoints in the relevant records and compared traffic sent to several destination ports. |
| Check return traffic | Looked for traffic in the opposite direction and correlated it with the original endpoint pair. |
| Assess context | Compared the recorded activity with the operational context supplied in the exercise. |
| Document and close | Used the evidence to reach a classification and closed the alert in the simulator. |

## Observations and limits

Multiple destination ports were consistent with the activity that triggered the alert. Return traffic was visible, but the records alone did not establish that a service accepted a connection, that authentication succeeded or that an endpoint was compromised. My review covered the endpoint pair shown in the exercise. I did not independently verify packet contents, the wider network scope or authorisation records.

The simulator recorded the alert as closed. The [network diagram](Network_Diagram.svg) illustrates the relationship between endpoint traffic, telemetry and the analyst's review.

## Applying the method in production

I would verify the approved change record, source, target scope and time window before closing a similar alert. I would review nearby events for activity outside that scope, record the closure rationale and escalate any mismatch.
