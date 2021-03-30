# Federal 1040 Roadmap

## Prioritizing implementation of schedules, and tracking their progress

We will assume the standard deduction for now, and prioritize features for people that take the standard deduction, which is x% of tax payers.

### Standard deduction items

* **Schedule B**: enumerates interest and/or dividend income, and is required if either interest or dividends received during the tax year exceed $1,500 from all sources or if the filer had certain foreign accounts.

   * Partially completed, remaining is Part III about foreign accounts

* **Schedule D**: is used to compute capital gains and losses incurred during the tax year. NOTE: Along with Schedule D, Form 8949 and its Instructions may be required.
   * Completed, except for non-covered transactions
   * **Form 8949** Needed for non-covered transactions 

* **Schedule C**: lists income and expenses related to self-employment, and is used by sole proprietors.

* **Schedule SE** is used to calculate the self-employment tax owed on income from self-employment (such as on a Schedule C or Schedule F, or in a partnership).

* **Schedule E** is used to report income and expenses arising from the rental of real property, royalties, or from pass-through entities (like trusts, estates, partnerships, or S corporations).

* **Schedule 1** is used to report most income from sources other than wages, interest, dividends, pensions (including retirement accounts), and Social Security, and is also used to calculate adjustments to income.

* **Schedule 2** is used to report certain other types of income, such as a child's unearned 

* **Schedule 4** is used for calculation of certain types of taxes, among them self-employment tax and uncollected Social Security and Medicare taxes.

* **Schedule 5** is used to add up tax payments, such as estimated tax payments or any payments made when an extension of time is filed.

### Credits

* **Schedule EIC** is used to document a taxpayer's eligibility for the Earned Income Credit.
   * In progress, see [PR #181](https://github.com/ustaxes/UsTaxes/pull/181)

* **Schedule 8812** is used to calculate the Child Tax Credit.
   * In progress, see [PR #191](https://github.com/ustaxes/UsTaxes/pull/191)

* **Schedule R** is used to calculate the Credit for the Elderly or the Disabled.

* **Schedule 3** is used to claim nonrefundable tax credits.

### Itemizing

* **Schedule A**: itemizes allowable deductions against income; instead of filling out Schedule A, taxpayers may choose to take a standard deduction of between $12,000 and $24,000 (for tax year 2018), depending on age, filing status, and whether the taxpayer and/or spouse is blind.

### Specialty things
These should be delayed without a compelling reason to priortize them, such as a convincing percentage of unsupported taxpayers.

* **Schedule F** is used to report income and expenses related to farming.

* **Schedule H** is used to report taxes owed due to the employment of household help.

* **Schedule J** is used when averaging farm income over a period of three years.

In 2014 there were two additions to Form 1040 due to the implementation of the Affordable Care Act – the premium tax credit and the individual mandate.[6]

### Miscellaneous

* **Schedule 6** allows the taxpayer to appoint a third party to discuss the return with the IRS.

**Note**: The list of schedules and their descriptions are [lifted directly from wikipedia](https://en.wikipedia.org/wiki/IRS_tax_forms).

# States roadmap

We should begin generating state returns. We will order them by perceived difficulty for now, as well as state population size. This will attempt to categorize them by complexity.

