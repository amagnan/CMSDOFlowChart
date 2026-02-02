# CMSDOFlowChart
```mermaid
flowchart TD
    A["Potential conflict or concerning behavior observed or experienced<br/>"]
    A --> B{"Could this violate the CERN Code of Conduct?<br/>"}

    B -- "No" --> C["Use respectful dialogue or local resolution where appropriate<br/>"]
    B -- "Yes" --> D{"Is there an allegation of a crime ?<br/>"}

    D -- "No" --> E["Seek informal conflict resolution first"]
    D -- "Yes" --> Z["Call the police (Switzerland: 117, France: 17, Europe: 112)"]

    Z --> Y["As a resource to the victim, contact Team Leader as well as SP team and/or CB chair team for emergency assistance"]

    Y --> X["Report to the SP team and/or CB chair team for keeping a record of the incident."]

    E --> F["Informal options:<br/>- Peer-to-peer discussion<br/>- Conveners or supervisors<br/>- Trusted collaborators<br/>- CERN Ombudsperson<br/>- Diversity & Inclusion Office"]

    F --> G{"Is the issue resolved to the satisfaction of all parties involved ? Retaliation is prohibited."}

    G -- "Yes" --> X

    X --> H["No further action required. Maintain a respectful,inclusive environment."]

    G -- "No" --> I["With victim’s consent, make a formal report to the SP team and/or CB chair team"]

    I --> J["Institute-level action: relevant Team Leaders (TLs) informed."]

    J --> K{"Is one of the TLs, SP team or CB chair team involved in the allegation ?"}

    K -- "Yes" --> W["SP team and/or CB chair team members not involved identify an appropriate replacement."]

    K -- "No" --> L["TLs (or replacement persons) take prompt action, within one month of the formal report. Goal: restore a safe, constructive working environment."]

    W --> L 

    
    L --> M{"Is the issue resolved to the satisfaction of all parties involved ? Retaliation is prohibited."}

    M -- "Yes" --> X

    M -- "No" --> N["Escalation: SP team and/or CB Chair declare issue unresolved: <br/> - Communicate challenges to the full CB <br/> - protect privacy <br/> - Seek remedial actions to prevent recurrence <br/> - Exceptional review (if needed) by DMOC"]
   

```
