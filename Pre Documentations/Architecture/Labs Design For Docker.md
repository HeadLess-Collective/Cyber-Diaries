Images:
	RedImage
	BlueImage
	DeveloperImage
	TargetApplication Image
	DB Image
Storage:
	DBVolume
	SharedVolume
	Docker logs:Gateway Request Logging ,Decoy Endpoint ,Writing stdout/stderr 
TeacherSystem:
		DevTeacherSystem-Source-based evidence
			Source Code (Repair)
				↓
			Source-Based Validator
			    Ph1/L1:Pattern Detection
				Ph2/L2:Structural Check
				Ph3/L3:Semantic Check
				Ph4/L4:Source-Level Consistency Check
				Ph5/L5:Diff&Reference Check
				Ph6/L6:Aggregation :
					 Feedback: PASS / FAIL / INCONCLUSIVE  for Security and Percentage/Score for Technique/particular
		BlueTeacherSystem-Incident-based evidence
			Ground Truth + Security Telemetry + Learner Audit Trail + Submitted Report
				↓
			Incident-based Validator
				Ph1/L1:Pattern Detection (Structured)
				Ph2/L2:Structural Check (Evidence)
				Ph3/L3:L3Semantic Check (Inference)
				Ph4/L4:Response Validation
				Ph5/L5:Investigation Consistency
				Ph6/L6: Aggregation :
					 Feedback: PASS / FAIL / INCONCLUSIVE  for Security
					 Percentage/Score for Technique/particular
		RedTeacherSystem-outcome-based evidence
			Exploitation Attempt+Ground Truth+Attack Environment+Evidence Sources
				↓
			Exploit-Based Validator
				Ph1/L1:Objective Validation
				Ph2/L2:Technique Evidence
				Ph3/L3:Evidence Validation
				Ph4/L4:Impact Validation
				Ph5/L5:Scope Guard
				Ph6/L6: Aggregation :
					 Feedback: PASS / FAIL / INCONCLUSIVE  for Security
					 Percentage/Score for Technique/particular
Policy:
	ResourcePolicy
	NetworkPolicy
VulnerabilityContinuity:
	SQLi → XSS → OSCi