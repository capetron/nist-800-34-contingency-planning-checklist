# NIST SP 800-34 Rev. 1 Contingency Planning Compliance Checklist

This checklist covers all seven steps of the NIST SP 800-34 contingency planning process. Use it to assess your organization's readiness and identify gaps in your contingency planning program.

Last Reviewed: March 2026

## Step 1: Develop the Contingency Planning Policy

- [ ] Contingency planning policy is formally documented and approved by senior management
- [ ] Policy defines roles and responsibilities for contingency planning personnel
- [ ] Policy defines the scope of systems and facilities covered
- [ ] Policy establishes resource requirements (budget, personnel, technology)
- [ ] Policy specifies training requirements for contingency planning personnel
- [ ] Policy mandates testing/exercise frequency (at least annual)
- [ ] Policy establishes plan maintenance and review schedule
- [ ] Policy defines minimum backup frequency for each system tier
- [ ] Policy addresses coordination with related plans (BCP, DRP, COOP, incident response)
- [ ] Policy is reviewed and updated at least annually

## Step 2: Conduct the Business Impact Analysis (BIA)

- [ ] All mission-critical business processes are identified and documented
- [ ] Information systems supporting each business process are mapped
- [ ] Impact of disruption is quantified over time (financial, operational, legal, reputational)
- [ ] Maximum Tolerable Downtime (MTD) is established for each business process
- [ ] Recovery Time Objective (RTO) is established for each information system
- [ ] Recovery Point Objective (RPO) is established for each information system
- [ ] RTO is verified to be less than MTD (allowing time for business process recovery)
- [ ] System dependencies and interdependencies are documented
- [ ] Single points of failure are identified
- [ ] Resource requirements for recovery are quantified (people, equipment, supplies)
- [ ] Systems are prioritized for recovery based on BIA results
- [ ] BIA results are reviewed and validated by system owners and business process owners
- [ ] BIA is updated whenever significant system or organizational changes occur

## Step 3: Identify Preventive Controls

- [ ] Uninterruptible Power Supply (UPS) is installed for critical systems
- [ ] Generator backup power is available and tested regularly
- [ ] Fire detection and suppression systems are operational
- [ ] Water/flood detection sensors are deployed in data center areas
- [ ] Environmental controls (HVAC, humidity) are monitored and alarmed
- [ ] Redundant network connectivity is provisioned
- [ ] Redundant storage (RAID or equivalent) is implemented for critical data
- [ ] Critical hardware components have identified spares or redundancy
- [ ] Offsite backup storage is operational and verified
- [ ] Physical security controls protect critical infrastructure
- [ ] Preventive controls are tested on a defined schedule
- [ ] Cost-benefit analysis has been performed for each preventive control

## Step 4: Create Contingency Strategies

- [ ] Recovery strategy is defined for each system based on BIA results
- [ ] Recovery site type is selected (cold, warm, hot, mobile, mirrored, cloud) based on RTO/RPO requirements
- [ ] Alternate processing site agreement is documented and current
- [ ] Alternate storage site agreement is documented and current
- [ ] Backup strategy aligns with RPO requirements for each system
- [ ] Backup media is stored at a geographically separate location
- [ ] Backup restoration is tested on a regular schedule
- [ ] Data replication technology is implemented where RPO requires near-zero data loss
- [ ] Alternate telecommunications services are arranged
- [ ] Equipment replacement strategy is documented (vendor agreements, spare inventory)
- [ ] Cost estimates for recovery strategies are documented and budgeted
- [ ] Recovery strategies address both total site loss and individual system failure scenarios

## Step 5: Develop the Information System Contingency Plan (ISCP)

### 5.1 Supporting Information
- [ ] ISCP document header includes system name, date, version, and plan owner
- [ ] System description and architecture are documented
- [ ] Contact information for all contingency planning personnel is current
- [ ] Roles and responsibilities are clearly defined (Contingency Planning Coordinator, recovery teams)
- [ ] Line of succession is established for key positions

### 5.2 Activation and Notification Phase
- [ ] Activation criteria are clearly defined (what constitutes a contingency event)
- [ ] Notification procedures are documented (who contacts whom, in what order)
- [ ] Notification contact list includes primary and alternate contacts
- [ ] Multiple notification methods are defined (phone, email, text, out-of-band)
- [ ] Damage assessment procedures are documented
- [ ] Activation authority is designated with alternates

### 5.3 Recovery Phase
- [ ] Recovery procedures are documented step-by-step
- [ ] Recovery procedures are written for personnel who may not be the primary operators
- [ ] Sequence of recovery activities aligns with BIA priority order
- [ ] Procedures for restoring data from backups are documented and tested
- [ ] Procedures for activating alternate processing site are documented
- [ ] Procedures for redirecting network traffic are documented
- [ ] Procedures for restoring applications and services are documented
- [ ] Procedures include validation checks to verify recovery success
- [ ] Recovery procedures address partial failures (not just total site loss)

### 5.4 Reconstitution Phase
- [ ] Procedures for returning to normal operations are documented
- [ ] Procedures for deactivating the alternate site are documented
- [ ] Procedures for verifying system integrity after recovery are documented
- [ ] Procedures for validating data integrity after recovery are documented
- [ ] Lessons learned process is defined for post-event review
- [ ] Procedures for updating the contingency plan based on lessons learned are documented

### 5.5 Plan Appendices
- [ ] Personnel contact list is current and stored securely
- [ ] Vendor contact list (hardware, software, telecommunications) is current
- [ ] Detailed system inventory (hardware, software, licenses) is maintained
- [ ] Network diagrams are current and stored with the plan
- [ ] Alternate site details (address, access procedures, configuration) are documented
- [ ] Service Level Agreements (SLAs) with recovery service providers are current
- [ ] Memoranda of Understanding (MOUs) with partner organizations are current

## Step 6: Plan Testing, Training, and Exercises (TT&E)

### Testing
- [ ] Contingency plan is tested at least annually
- [ ] Test type is appropriate to organizational maturity (checklist, tabletop, simulation, parallel, full interruption)
- [ ] Test scenarios are realistic and based on likely threat scenarios
- [ ] Test results are formally documented
- [ ] Deficiencies identified during testing are tracked to resolution
- [ ] Contingency plan is updated based on test results
- [ ] Backup restoration is tested as part of contingency plan testing
- [ ] Alternate site activation is tested (at minimum for critical systems)
- [ ] Communication procedures are tested during exercises
- [ ] Test results are reported to senior management

### Training
- [ ] Contingency planning training is provided to all personnel with contingency roles
- [ ] Training is provided within 30 days of personnel assignment to contingency roles
- [ ] Training is refreshed at least annually
- [ ] Training includes hands-on exercises, not just classroom instruction
- [ ] Training records are maintained

### Exercises
- [ ] Tabletop exercises are conducted at least annually
- [ ] Exercises include personnel from all relevant teams (IT, management, communications)
- [ ] Exercise scenarios are varied from year to year
- [ ] After-action reports are generated for each exercise
- [ ] Exercise findings are incorporated into plan updates

## Step 7: Plan Maintenance

- [ ] Contingency plan is reviewed and updated at least annually
- [ ] Plan is updated whenever significant system changes occur
- [ ] Plan is updated when personnel changes affect contingency roles
- [ ] Plan is updated when BIA results change
- [ ] Plan is updated after each test, training, or exercise event
- [ ] Plan is updated when new threats or vulnerabilities are identified
- [ ] Plan distribution list is maintained and current
- [ ] Version control is applied to all plan documents
- [ ] Outdated plan copies are recalled or destroyed
- [ ] Plan review and update responsibilities are assigned to specific personnel
- [ ] Plan maintenance activities are documented and tracked

## Quick Reference: Key Metrics

| Metric | Definition | Driven By |
|--------|-----------|-----------|
| MTD | Maximum Tolerable Downtime: total time a process can be unavailable | Business impact analysis |
| RTO | Recovery Time Objective: max time to restore system | MTD minus business recovery time |
| RPO | Recovery Point Objective: max acceptable data loss in time | Data criticality and change rate |
| WRT | Work Recovery Time: time to verify and resume business processes after IT recovery | Business process complexity |

**MTD = RTO + WRT** (Recovery Time Objective plus Work Recovery Time must not exceed Maximum Tolerable Downtime)

## Recovery Site Comparison

| Site Type | Recovery Time | Relative Cost | Pre-installed Hardware | Data Currency |
|-----------|--------------|---------------|----------------------|---------------|
| Cold Site | 1-3 weeks | Low | No | None (restore from backup) |
| Warm Site | Hours to days | Medium | Partial | Periodic backups |
| Hot Site | Minutes to hours | High | Full | Near-real-time |
| Mobile Site | Days | Medium-High | Full (transportable) | Varies |
| Mirrored Site | Near-zero | Very High | Full (synchronized) | Real-time |
| Cloud DR | Minutes to hours | Variable (pay-per-use) | On-demand | Configurable |

---

For professional assistance implementing NIST SP 800-34 contingency planning requirements, contact Petronella Technology Group, Inc. at 919-348-4912 or visit [petronellatech.com/compliance/packages/](https://petronellatech.com/compliance/packages/).
