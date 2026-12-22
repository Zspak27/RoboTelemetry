# RoboTelemetry — Test protocol and results register

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: Supplied RoboTelemetry_Source.zip / robotelemetry/index.html (local snapshot; deployed parity not verified). Static review only; runtime tests and applicant authorship are not established by this document.

Run against a recorded commit or local file hash. Record tester, date, browser, OS, actual output and screenshot/log reference. All runtime outcomes below are pending; static inspection is not a passed test.

| ID | Procedure | Expected result | Observed result |
|---|---|---|---|
| RT01 | Open HTML | Six robot rows and simulation notice | Pending |
| RT02 | Wait three seconds | Readings and chart update | Pending |
| RT03 | Pause without manual actions | Timer updates stop | Pending |
| RT04 | Select robot and inject fault | Selected robot status Fault; event logged | Pending |
| RT05 | Reset selected robot | Fault cleared and normal values restored approximately | Pending |
| RT06 | Select another robot | Diagnostics change | Pending |
| RT07 | Export CSV | Eight columns; source SIMULATED | Pending |
| RT08 | Reload | Session history resets | Pending |
| RT09 | Inspect narrow viewport | Table scroll and controls usable | Pending |

Tester: [blank]  
Date: [blank]  
Commit/hash: [blank]  
Independent reviewer: [blank]
