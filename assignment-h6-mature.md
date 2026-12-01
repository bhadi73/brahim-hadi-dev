Assignment **h6 Mature – Brahim Hadi \#1504665**

# x) Read and summarize

## Traficom: [Cybermeter - User guide](https://terokarvinen.com/kybermittari/files/Kybermittari_Cybermeter_User_Guide_V1.pdf):

### Summary and checklist of the assessment process (p 10)

> The process has five phases:

1.  **Initiate the assessment**

    - Management decides to run an assessment and defines what it covers and appoints an assessment sponsor & a facilitator.

2.  **Prepare**

    - The sponsor and facilitator define the area to assess and its critical dependencies, such as systems, processes and data.

    - They pick the internal specialists who need to take part.

    - They agree on the method and schedule.

3.  **Conduct the assessment**

    - The facilitator and participants work through the Cybermeter self-assessment tool, following the agreed method.

4.  **Identify development activities**

    - The facilitator analyses the results. The group sets a target level and identifies and prioritises improvements, which are recorded in development plans.

5.  **Perform activities and update the assessment**

    - The organisation carries out the improvements, for example as part of a wider development plan.

    - It then updates the assessment and reassesses if needed. The guide recommends reassessing every one to two years.

### Three Cybermeter maturity model:

1.  **Cybermeter (Kybermittari):** Finland's national model from NCSC-FI/Traficom, with 11 domains, 52 objectives and levels 0 to 3.

2.  **C2M2 (Cybersecurity Capability Maturity Model):** from the U.S. Department of Energy. It's the main basis for Cybermeter's structure and levels.

3.  **NIST Cybersecurity Framework (CSF):** from the U.S. National Institute of Standards and Technology. Cybermeter uses it to cross-reference its results. Strictly speaking it's a framework, not a maturity model.

### The Cybermeter maturity report (p 23)

1.  It is a detailed report for analysing results and guiding internal improvement, written for security and risk specialists.

2.  The Bar chart shows a 0–3 maturity level for each of the 11 domains.

3.  Each domain's current level is shown next to the previous assessment and a reference group.

4.  The detail table lists the level of every objective in each domain, so it's clear exactly where to improve.

5.  Scoring uses the lighter Cybermeter rules from section 3.3, which ask for about half of a level's practices at levels 2–3, where C2M2 asks for all of them.

### Traficom: [Kybermittari spreadsheet](https://terokarvinen.com/kybermittari/files/Kybermittarin%20arviointity%C3%B6kalu_v2.1_20230829.xlsx) (The actual tool)

- Have a brief overview:

> This is the Kybermittari (Cybermeter) assessment tool, version 2.1 from 29 August 2023. It's the Excel workbook that needs to be filled in during an assessment session
>
> It is a Traficom/NCSC-FI's free self-assessment spreadsheet for rating an organisation's cybersecurity maturity on levels 0 to 3. We can switch the language between Finnish, Swedish and English on the Summary tab (after editing the file).
>
> The Summary tab is the starting point: We describe the organisation and the function being assessed, including its processes, systems, suppliers and dependencies.
>
> It has 11 domain tabs.

a) Make-belief analysis. Write a short story for choosing a couple of subpoints in Kybermittari.\
– A Kybermittari session at Ibolus (Imaginary story)
=================================================================================================

> Ibolus is a small consultancy company that helps small companies with their Salesforce solutions. The scope being assessed is client project delivery. The domain is ASSET, and the objective is **2 – Manage Information Asset Inventory**.

## The people at the table

- **Gabor:** founder and facilitator, responsible for sales, contracts and finance

- **Juraj:** Salesforce architect, who builds and administers the client orgs

## The session

> **Gabor:** Practice **2a**: do we have a list of our important data?
>
> **Juraj:** Yes. The shared sheet lists our clients, contracts and Salesforce orgs. *4 – Fully implemented.*
>
> **Gabor:** **2b**: does it include data an attacker would want?
>
> **Juraj:** Our admin logins to client orgs. One stolen login opens a client's customer data. I added them last month. *3 – Mostly implemented.*
>
> **Gabor:** **2c**: we rate our data High, Medium or Low. *3 – Mostly implemented.*
>
> **Gabor:** **2d**: do those ratings consider how an attacker could misuse the data?
>
> **Juraj:** No, only what the data is worth to us. *2 – Partially implemented*, a development area.
>
> **Gabor:** **2e**: do we record owners, storage locations and backups?
>
> **Juraj:** Owners, yes. But client exports sit on our laptops with no backups. *2 – Partially implemented*, also a development area.

## The result

> **Gabor:** So objective 2 is **MIL 1**.
>
> **Juraj:** Two of the four level 2 practices are done. That's exactly half, and Kybermittari needs *more than* half.
>
> **Gabor:** Then fixing either 2d or 2e gets us to MIL 2.

## What they ended up with

| **Practice** | **Answer** | **Development area** |
|----|----|----|
| 2a – Information assets are inventoried | 4 – Fully implemented |  |
| 2b – Inventory includes assets an attacker could use | 3 – Mostly implemented |  |
| 2c – Assets categorised by defined criteria | 3 – Mostly implemented |  |
| 2d – Criteria consider how an attacker could misuse the data | 2 – Partially implemented | Yes |
| 2e – Inventory records owner, storage, backups and security requirements | 2 – Partially implemented | Yes |

> **Result:** objective 2 is at **MIL 1**. Two of the four level 2 practices count as implemented (50%), and Kybermittari requires more than 50%.
>

 
# b)How could Kybermittari process be really useless? How could it be really useful?\
> \
> **It is useless when:**

- Answers are polished to look good instead of being honest.

- Answers rest on opinion, not evidence.

- Only IT takes part, so business and legal views are missing.

- The scope is too big or vague to mean anything.

- Gaps are flagged but nobody owns or fixes them.

> **It can be useful when:**

- Answers are honest, even when they show gaps.

- People with different expertise take part.

- The scope is one clear, critical service.

- Gaps become a short action list with owners and deadlines.

- It's repeated every one to two years to track progress.

# c) Competition. What approaches, models or tools could compete with Kybermittari? Are there any benefits or downsides for those?

> Kybermittari has a few competitors, such as NIST CSF 2.0 and ISO/IEC 27001. ISO/IEC 27001 which seems the best-known one to compare.
>
> **ISO/IEC 27001**: the international standard for an information security management system (ISMS).
>
> **Benefits**

- It's recognised worldwide and leads to an official certificate.

- Clients and partners trust it, which helps win deals.

- It covers the whole management system, not just a self-check.

> **Downsides**

- It's expensive and slow. You need external auditors and yearly audits, and getting certified usually takes months.

- It's heavy for very small companies.

- It's pass or fail, so it doesn't show maturity levels the way Kybermittari's 0–3 scale does.

> In short, Kybermittari is a free, quick way to find your gaps. ISO 27001 is the costly but official proof that you've closed them.
>
> Reference:\
> - Official ISO page:
>
> <https://www.iso.org/standard/27001>
>
> \- Traficom Cybermeter – User guide: <https://terokarvinen.com/kybermittari/files/Kybermittari_Cybermeter_User_Guide_V1.pdf>
>
> \- Traficom Kybermittari spreadsheet: https://terokarvinen.com/kybermittari/files/Kybermittarin%20arviointity%C3%B6kalu_v2.1_20230829.xlsx
