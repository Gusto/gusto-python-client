# gusto_embedded_v_2026_06_15

Developer-friendly & type-safe Python SDK specifically catered to leverage *gusto_embedded_v_2026_06_15* API.

[![Built by Speakeasy](https://img.shields.io/badge/Built_by-SPEAKEASY-374151?style=for-the-badge&labelColor=f3f4f6)](https://www.speakeasy.com/?utm_source=gusto-embedded-v-2026-06-15&utm_campaign=python)
[![License: MIT](https://img.shields.io/badge/LICENSE_//_MIT-3b5bdb?style=for-the-badge&labelColor=eff6ff)](https://opensource.org/licenses/MIT)


<br /><br />
> [!IMPORTANT]
> This SDK is not yet ready for production use. To complete setup please follow the steps outlined in your [workspace](https://app.speakeasy.com/org/gusto/ruby-sdk). Delete this section before > publishing to a package manager.

<!-- Start Summary [summary] -->
## Summary

Gusto API: Welcome to Gusto's Embedded Payroll API documentation!
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [gusto_embedded_v_2026_06_15](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#gustoembeddedv20260615)
  * [SDK Installation](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#sdk-installation)
  * [IDE Support](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#ide-support)
  * [SDK Example Usage](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#sdk-example-usage)
  * [Authentication](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#authentication)
  * [Available Resources and Operations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#available-resources-and-operations)
  * [File uploads](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#file-uploads)
  * [Retries](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#retries)
  * [Error Handling](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#error-handling)
  * [Server Selection](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#server-selection)
  * [Custom HTTP Client](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#custom-http-client)
  * [Resource Management](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#resource-management)
  * [Debugging](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#debugging)
* [Development](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#development)
  * [Maturity](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#maturity)
  * [Contributions](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

> [!NOTE]
> **Python version upgrade policy**
>
> Once a Python version reaches its [official end of life date](https://devguide.python.org/versions/), a 3-month grace period is provided for users to upgrade. Following this grace period, the minimum python version supported in the SDK will be updated.

The SDK can be installed with *uv*, *pip*, or *poetry* package managers.

### uv

*uv* is a fast Python package installer and resolver, designed as a drop-in replacement for pip and pip-tools. It's recommended for its speed and modern Python tooling capabilities.

```bash
uv add gusto_embedded_v_2026_06_15
```

### PIP

*PIP* is the default package installer for Python, enabling easy installation and management of packages from PyPI via the command line.

```bash
pip install gusto_embedded_v_2026_06_15
```

### Poetry

*Poetry* is a modern tool that simplifies dependency management and package publishing by using a single `pyproject.toml` file to handle project metadata and dependencies.

```bash
poetry add gusto_embedded_v_2026_06_15
```

### Shell and script usage with `uv`

You can use this SDK in a Python shell with [uv](https://docs.astral.sh/uv/) and the `uvx` command that comes with it like so:

```shell
uvx --from gusto_embedded_v_2026_06_15 python
```

It's also possible to write a standalone Python script without needing to set up a whole project like so:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.10"
# dependencies = [
#     "gusto_embedded_v_2026_06_15",
# ]
# ///

from gusto_embedded_v_2026_06_15 import Gusto

sdk = Gusto(
  # SDK arguments
)

# Rest of script here...
```

Once that is saved to a file, you can run it with `uv run script.py` where
`script.py` can be replaced with the actual file name.
<!-- End SDK Installation [installation] -->

<!-- Start IDE Support [idesupport] -->
## IDE Support

### PyCharm

Generally, the SDK will work well with most IDEs out of the box. However, when using PyCharm, you can enjoy much better integration with Pydantic by installing an additional plugin.

- [PyCharm Pydantic Plugin](https://docs.pydantic.dev/latest/integrations/pycharm/)
<!-- End IDE Support [idesupport] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```python
# Synchronous Example
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto
import os


with Gusto(
    company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
) as gusto:

    res = gusto.ach_transactions.get_all(company_uuid="<id>", x_gusto_api_version=gusto_embedded_v_2026_06_15.XGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

    # Handle response
    print(res)
```

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto
import os

async def main():

    async with Gusto(
        company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
    ) as gusto:

        res = await gusto.ach_transactions.get_all_async(company_uuid="<id>", x_gusto_api_version=gusto_embedded_v_2026_06_15.XGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

        # Handle response
        print(res)

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name                  | Type | Scheme      | Environment Variable        |
| --------------------- | ---- | ----------- | --------------------------- |
| `company_access_auth` | http | HTTP Bearer | `GUSTO_COMPANY_ACCESS_AUTH` |

To authenticate with the API the `company_access_auth` parameter must be set when initializing the SDK client instance. For example:
```python
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto
import os


with Gusto(
    company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
) as gusto:

    res = gusto.ach_transactions.get_all(company_uuid="<id>", x_gusto_api_version=gusto_embedded_v_2026_06_15.XGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

    # Handle response
    print(res)

```

### Per-Operation Security Schemes

Some operations in this SDK require the security scheme to be specified at the request level. For example:
```python
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto
import os


with Gusto() as gusto:

    res = gusto.companies.put_v1_partner_managed_companies_company_uuid_disassociate(security=gusto_embedded_v_2026_06_15.PutV1PartnerManagedCompaniesCompanyUUIDDisassociateSecurity(
        system_access_auth=os.getenv("GUSTO_SYSTEM_ACCESS_AUTH", ""),
    ), company_uuid="<id>", x_gusto_api_version=gusto_embedded_v_2026_06_15.PutV1PartnerManagedCompaniesCompanyUUIDDisassociateHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

    # Handle response
    print(res)

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [AchTransactions](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/achtransactions/README.md)

* [get_all](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/achtransactions/README.md#get_all) - Get all ACH transactions for a company

### [BankAccounts](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/bankaccounts/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/bankaccounts/README.md#get) - Get all company bank accounts
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/bankaccounts/README.md#create) - Create a company bank account
* [verify](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/bankaccounts/README.md#verify) - Verify a company bank account
* [create_from_plaid_token](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/bankaccounts/README.md#create_from_plaid_token) - Create a bank account from a plaid processor token
* [delete_v1_companies_company_id_bank_accounts_bank_account_id](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/bankaccounts/README.md#delete_v1_companies_company_id_bank_accounts_bank_account_id) - Delete a company bank account

### [Companies](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md)

* [list_admins](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#list_admins) - Get all the admins at a company
* [create_admin](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#create_admin) - Create an admin for the company
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#get) - Get a company
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#update) - Update a company
* [get_custom_fields](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#get_custom_fields) - Get the custom fields of a company
* [get_onboarding_status](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#get_onboarding_status) - Get company onboarding status
* [finish_onboarding](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#finish_onboarding) - Finish company onboarding
* [put_v1_partner_managed_companies_company_uuid_disassociate](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#put_v1_partner_managed_companies_company_uuid_disassociate) - Disassociate a partner managed company
* [migrate](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#migrate) - Migrate company to embedded payroll
* [create_partner_managed](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#create_partner_managed) - Create a partner managed company
* [get_v1_partner_managed_companies_company_uuid_migration_readiness](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#get_v1_partner_managed_companies_company_uuid_migration_readiness) - Check company migration readiness
* [~~accept_terms_of_service~~](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#accept_terms_of_service) - Accept terms of service for an admin :warning: **Deprecated**
* [~~retrieve_terms_of_service~~](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#retrieve_terms_of_service) - Retrieve terms of service status for an admin :warning: **Deprecated**
* [get_v1_partner_managed_companies_company_uuid_terms_of_service](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#get_v1_partner_managed_companies_company_uuid_terms_of_service) - Get the terms of service status for a company
* [put_v1_partner_managed_companies_company_uuid_terms_of_service](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#put_v1_partner_managed_companies_company_uuid_terms_of_service) - Check terms of service status for a specific user
* [post_v1_partner_managed_companies_company_uuid_terms_of_service](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companies/README.md#post_v1_partner_managed_companies_company_uuid_terms_of_service) - Accept terms of service for a specific user

### [Companies.Suspensions](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/suspensions/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/suspensions/README.md#get) - Get suspensions for this company
* [suspend](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/suspensions/README.md#suspend) - Suspend a company's account

### [CompanyAttachment](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyattachmentsdk/README.md)

* [get_download_url](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyattachmentsdk/README.md#get_download_url) - Get a temporary url to download the Company Attachment file

### [CompanyAttachments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyattachments/README.md)

* [get_list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyattachments/README.md#get_list) - Get List of Company Attachments
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyattachments/README.md#create) - Create Company Attachment and Upload File
* [get_details](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyattachments/README.md#get_details) - Get Company Attachment Details

### [CompanyBenefits](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md)

* [get_all](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#get_all) - Get all supported benefits
* [get_supported](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#get_supported) - Get a supported benefit
* [get_requirements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#get_requirements) - Get benefit fields requirements by benefit type
* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#list) - Get benefits for a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#create) - Create a company benefit
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#get) - Get a company benefit
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#update) - Update a company benefit
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#delete) - Delete a company benefit
* [get_employee_benefits](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#get_employee_benefits) - Get all employee benefits for a company benefit
* [update_employee_benefits](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#update_employee_benefits) - Bulk update employee benefits for a company benefit
* [get_summary](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#get_summary) - Get company benefit summary by company benefit id.
* [get_v1_company_benefits_company_benefit_id_contribution_exclusions](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#get_v1_company_benefits_company_benefit_id_contribution_exclusions) - Get contribution exclusions for a company benefit
* [put_v1_company_benefits_company_benefit_id_contribution_exclusions](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companybenefits/README.md#put_v1_company_benefits_company_benefit_id_contribution_exclusions) - Update contribution exclusions for a company benefit

### [CompanyForms](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyforms/README.md)

* [get_all](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyforms/README.md#get_all) - Get all company forms
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyforms/README.md#get) - Get a company form
* [get_pdf](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyforms/README.md#get_pdf) - Get a company form pdf
* [sign](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/companyforms/README.md#sign) - Sign a company form

### [ContractorPayments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md)

* [get_v1_contractors_contractor_uuid_payments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md#get_v1_contractors_contractor_uuid_payments) - Get contractor payments
* [get_v1_contractor_payments_contractor_payment_id_pdf](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md#get_v1_contractor_payments_contractor_payment_id_pdf) - Get a contractor payment PDF
* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md#list) - Get contractor payments for a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md#create) - Create a contractor payment
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md#get) - Get a single contractor payment
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md#delete) - Cancel a contractor payment
* [preview](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md#preview) - Preview contractor payment debit date
* [get_receipt](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md#get_receipt) - Get a single contractor payment receipt
* [fund](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpayments/README.md#fund) - Fund a contractor payment [DEMO]

### [ContractorDocuments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractordocuments/README.md)

* [get_all](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractordocuments/README.md#get_all) - Get all contractor documents
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractordocuments/README.md#get) - Get a contractor document
* [get_pdf](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractordocuments/README.md#get_pdf) - Get the contractor document pdf
* [sign](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractordocuments/README.md#sign) - Sign a contractor document

### [ContractorForms](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorforms/README.md)

* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorforms/README.md#list) - Get all contractor forms
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorforms/README.md#get) - Get a contractor form
* [get_pdf](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorforms/README.md#get_pdf) - Get the contractor form pdf
* [generate1099](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorforms/README.md#generate1099) - Generate a 1099 form [DEMO]

### [ContractorPaymentGroups](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md)

* [preview](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md#preview) - Preview a contractor payment group
* [fund](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md#fund) - Fund a contractor payment group [DEMO]
* [get_list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md#get_list) - Get contractor payment groups for a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md#create) - Create a contractor payment group
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md#get) - Get a contractor payment group
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md#delete) - Cancel a contractor payment group
* [get_v1_contractor_payment_groups_id_partner_disbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md#get_v1_contractor_payment_groups_id_partner_disbursements) - Get partner disbursements for a contractor payment group
* [patch_v1_contractor_payment_groups_id_partner_disbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md#patch_v1_contractor_payment_groups_id_partner_disbursements) - Update partner disbursements for a contractor payment group
* [post_v1_contractor_payment_groups_contractor_payment_group_uuid_generated_documents_printable_contractor_payment_checks](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentgroups/README.md#post_v1_contractor_payment_groups_contractor_payment_group_uuid_generated_documents_printable_contractor_payment_checks) - Generate printable contractor payment checks (pdf)

### [ContractorPaymentMethod](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentmethodsdk/README.md)

* [get_bank_accounts](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentmethodsdk/README.md#get_bank_accounts) - Get all contractor bank accounts
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentmethodsdk/README.md#get) - Get a contractor's payment method
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentmethodsdk/README.md#update) - Update a contractor's payment method

### [ContractorPaymentMethods](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentmethods/README.md)

* [create_bank_account](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractorpaymentmethods/README.md#create_bank_account) - Create a contractor bank account

### [Contractors](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md)

* [get_address](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#get_address) - Get a contractor address
* [update_address](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#update_address) - Create or update a contractor's address
* [get_v1_companies_company_id_contractors_payment_details](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#get_v1_companies_company_id_contractors_payment_details) - List contractor payment details
* [post_v1_contractors_contractor_uuid_rehire](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#post_v1_contractors_contractor_uuid_rehire) - Schedule a contractor rehire
* [delete_v1_contractors_contractor_uuid_rehire](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#delete_v1_contractors_contractor_uuid_rehire) - Cancel a pending contractor rehire
* [post_v1_contractors_contractor_uuid_termination](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#post_v1_contractors_contractor_uuid_termination) - Schedule a contractor termination
* [delete_v1_contractors_contractor_uuid_termination](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#delete_v1_contractors_contractor_uuid_termination) - Cancel a pending contractor termination
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#get) - Get a contractor
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#update) - Update a contractor
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#delete) - Delete a contractor
* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#list) - Get contractors of a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#create) - Create a contractor
* [get_onboarding_status](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#get_onboarding_status) - Get the contractor's onboarding status
* [update_onboarding_status](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/contractors/README.md#update_onboarding_status) - Change the contractor's onboarding status

### [Departments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/departments/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/departments/README.md#get) - Get a department
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/departments/README.md#update) - Update a department
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/departments/README.md#delete) - Delete a department
* [add_people](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/departments/README.md#add_people) - Add people to a department
* [remove_people](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/departments/README.md#remove_people) - Remove people from a department
* [get_all](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/departments/README.md#get_all) - Get all departments of a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/departments/README.md#create) - Create a department

### [EarningTypes](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/earningtypes/README.md)

* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/earningtypes/README.md#list) - Get all earning types for a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/earningtypes/README.md#create) - Create a custom earning type
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/earningtypes/README.md#update) - Update an earning type
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/earningtypes/README.md#delete) - Deactivate an earning type

### [EmployeeAddresses](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#get) - Get an employee's home addresses
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#create) - Create an employee's home address
* [retrieve_home_address](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#retrieve_home_address) - Get an employee's home address
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#update) - Update an employee's home address
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#delete) - Delete an employee's home address
* [get_work_addresses](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#get_work_addresses) - Get an employee's work addresses
* [create_work_address](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#create_work_address) - Create an employee work address
* [retrieve_work_address](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#retrieve_work_address) - Get an employee work address
* [update_work_address](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#update_work_address) - Update an employee work address
* [delete_work_address](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeaddresses/README.md#delete_work_address) - Delete an employee's work address

### [EmployeeBenefits](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#get) - Get all benefits for an employee
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#create) - Create an employee benefit
* [retrieve](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#retrieve) - Get an employee benefit
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#update) - Update an employee benefit
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#delete) - Delete an employee benefit
* [get_ytd_benefit_amounts_from_different_company](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#get_ytd_benefit_amounts_from_different_company) - Get year-to-date benefit amounts from a different company
* [create_ytd_benefit_amounts_from_different_company](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#create_ytd_benefit_amounts_from_different_company) - Create year-to-date benefit amounts from a different company
* [get_v1_employees_employee_uuid_section603_high_earner_statuses](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#get_v1_employees_employee_uuid_section603_high_earner_statuses) - Get all Section 603 high earner statuses for an employee
* [post_v1_employees_employee_uuid_section603_high_earner_statuses](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#post_v1_employees_employee_uuid_section603_high_earner_statuses) - Create a Section 603 high earner status
* [get_v1_employees_employee_uuid_section603_high_earner_statuses_effective_year](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#get_v1_employees_employee_uuid_section603_high_earner_statuses_effective_year) - Get a Section 603 high earner status for a specific year
* [patch_v1_employees_employee_uuid_section603_high_earner_statuses_effective_year](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeebenefits/README.md#patch_v1_employees_employee_uuid_section603_high_earner_statuses_effective_year) - Update a Section 603 high earner status

### [EmployeeEmployments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md)

* [get_rehire](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#get_rehire) - Get an employee rehire
* [create_rehire](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#create_rehire) - Create an employee rehire
* [rehire](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#rehire) - Update an employee rehire
* [delete_rehire](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#delete_rehire) - Delete an employee rehire
* [get_history](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#get_history) - Get employment history for an employee
* [get_terminations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#get_terminations) - Get terminations for an employee
* [create_termination](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#create_termination) - Create an employee termination
* [delete_termination](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#delete_termination) - Delete an employee termination
* [update_termination](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#update_termination) - Update an employee termination
* [get_v1_terminations_employee_id](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeemployments/README.md#get_v1_terminations_employee_id) - Get an employee termination

### [EmployeeForms](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeforms/README.md)

* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeforms/README.md#list) - Get all employee forms
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeforms/README.md#get) - Get an employee form
* [get_pdf](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeforms/README.md#get_pdf) - Get the employee form pdf
* [sign](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeforms/README.md#sign) - Sign an employee form
* [generate_w2](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeeforms/README.md#generate_w2) - Generate a W2 form [DEMO]

### [EmployeePaymentMethod](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeepaymentmethodsdk/README.md)

* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeepaymentmethodsdk/README.md#create) - Create an employee bank account
* [update_bank_account](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeepaymentmethodsdk/README.md#update_bank_account) - Update an employee bank account
* [delete_bank_account](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeepaymentmethodsdk/README.md#delete_bank_account) - Delete an employee bank account
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeepaymentmethodsdk/README.md#get) - Get payment method for an employee
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeepaymentmethodsdk/README.md#update) - Update payment method for an employee

### [EmployeePaymentMethods](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeepaymentmethods/README.md)

* [get_bank_accounts](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeepaymentmethods/README.md#get_bank_accounts) - List employee bank accounts

### [Employees](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md)

* [get_custom_fields](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#get_custom_fields) - Get an employee's custom fields
* [get_v1_companies_company_id_employees_payment_details](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#get_v1_companies_company_id_employees_payment_details) - Get employee payment details for a company
* [get_time_off_activities](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#get_time_off_activities) - Get employee time off activities
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#get) - Get an employee
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#update) - Update an employee.
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#delete) - Delete an onboarding employee
* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#list) - Get employees of a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#create) - Create an employee
* [get_onboarding_status](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#get_onboarding_status) - Get the employee's onboarding status
* [update_onboarding_status](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#update_onboarding_status) - Update the employee's onboarding status
* [update_onboarding_documents_config](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#update_onboarding_documents_config) - Update employee onboarding documents config
* [create_historical](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employees/README.md#create_historical) - Create a historical employee

### [EmployeeTaxSetup](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeetaxsetup/README.md)

* [get_federal_taxes](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeetaxsetup/README.md#get_federal_taxes) - Get federal taxes for an employee
* [update_federal_taxes](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeetaxsetup/README.md#update_federal_taxes) - Update federal taxes for an employee
* [get_state_taxes](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeetaxsetup/README.md#get_state_taxes) - Get an employee's state taxes
* [update_state_taxes](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/employeetaxsetup/README.md#update_state_taxes) - Update an employee's state taxes

### [Events](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/events/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/events/README.md#get) - Get all events

### [ExternalPayrolls](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md#get) - Get external payrolls for a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md#create) - Create an external payroll for a company
* [list_tax_liabilities](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md#list_tax_liabilities) - Get tax liabilities
* [update_tax_liabilities](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md#update_tax_liabilities) - Update tax liabilities
* [finalize_tax_liabilities](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md#finalize_tax_liabilities) - Finalize tax liabilities options and convert into processed payrolls
* [retrieve](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md#retrieve) - Get an external payroll
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md#update) - Update an external payroll
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md#delete) - Delete an external payroll
* [calculate_taxes](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/externalpayrolls/README.md#calculate_taxes) - Get tax suggestions for an external payroll

### [FederalTaxDetails](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/federaltaxdetailssdk/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/federaltaxdetailssdk/README.md#get) - Get a company's federal tax details
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/federaltaxdetailssdk/README.md#update) - Update a company's federal tax details

### [Flows](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/flows/README.md)

* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/flows/README.md#create) - Create a flow

### [Garnishments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/garnishments/README.md)

* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/garnishments/README.md#list) - Get garnishments for an employee
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/garnishments/README.md#create) - Create a garnishment
* [get_child_support_data](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/garnishments/README.md#get_child_support_data) - Get child support garnishment data
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/garnishments/README.md#get) - Get a garnishment
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/garnishments/README.md#update) - Update a garnishment

### [GeneratedDocuments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/generateddocuments/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/generateddocuments/README.md#get) - Get a generated document

### [HistoricalEmployees](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/historicalemployees/README.md)

* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/historicalemployees/README.md#update) - Update a historical employee

### [HolidayPayPolicies](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/holidaypaypolicies/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/holidaypaypolicies/README.md#get) - Get a company's holiday pay policy
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/holidaypaypolicies/README.md#create) - Create a holiday pay policy for a company
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/holidaypaypolicies/README.md#update) - Update a company's holiday pay policy
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/holidaypaypolicies/README.md#delete) - Delete a company's holiday pay policy
* [add_employees](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/holidaypaypolicies/README.md#add_employees) - Add employees to a company's holiday pay policy
* [remove_employees](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/holidaypaypolicies/README.md#remove_employees) - Remove employees from a company's holiday pay policy
* [preview_paid_holidays](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/holidaypaypolicies/README.md#preview_paid_holidays) - Preview a company's paid holidays

### [I9Verification](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/i9verification/README.md)

* [get_authorization](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/i9verification/README.md#get_authorization) - Get an employee's I-9 authorization
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/i9verification/README.md#update) - Create or update an employee's I-9 authorization
* [get_document_options](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/i9verification/README.md#get_document_options) - Get an employee's I-9 verification document options
* [get_documents](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/i9verification/README.md#get_documents) - Get an employee's I-9 verification documents
* [create_documents](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/i9verification/README.md#create_documents) - Create an employee's I-9 authorization verification documents
* [delete_document](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/i9verification/README.md#delete_document) - Delete an employee's I-9 verification document
* [employer_sign](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/i9verification/README.md#employer_sign) - Employer sign an employee's Form I-9

### [IndustrySelection](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/industryselection/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/industryselection/README.md#get) - Get a company industry selection
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/industryselection/README.md#update) - Update a company industry selection

### [InformationRequests](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/informationrequests/README.md)

* [get_information_requests](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/informationrequests/README.md#get_information_requests) - Get all information requests for a company
* [submit](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/informationrequests/README.md#submit) - Submit information request responses

### [Introspection](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/introspection/README.md)

* [oauth_access_token](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/introspection/README.md#oauth_access_token) - Create a System Access Token or Refresh an Access Token
* [get_info](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/introspection/README.md#get_info) - Get info about the current access token

### [Invoices](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/invoices/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/invoices/README.md#get) - Retrieve invoicing data for companies

### [JobsAndCompensations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md)

* [get_compensations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#get_compensations) - Get compensations for a job
* [create_compensation](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#create_compensation) - Create a compensation
* [get_compensation](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#get_compensation) - Get a compensation
* [update_compensation](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#update_compensation) - Update a compensation
* [delete_compensation](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#delete_compensation) - Delete a compensation
* [get_job](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#get_job) - Get a job
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#update) - Update a job
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#delete) - Delete an individual job
* [get_jobs](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#get_jobs) - Get jobs for an employee
* [create_job](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/jobsandcompensations/README.md#create_job) - Create a job

### [Locations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/locations/README.md)

* [get_minimum_wages](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/locations/README.md#get_minimum_wages) - Get minimum wages for a location
* [retrieve](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/locations/README.md#retrieve) - Get a location
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/locations/README.md#update) - Update a location
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/locations/README.md#get) - Get all company locations
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/locations/README.md#create) - Create a company location

### [MemberPortalInvitations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/memberportalinvitations/README.md)

* [post_v1_employees_employee_id_member_portal_invitations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/memberportalinvitations/README.md#post_v1_employees_employee_id_member_portal_invitations) - Create an employee member portal invitation
* [get_v1_employees_employee_id_member_portal_invitations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/memberportalinvitations/README.md#get_v1_employees_employee_id_member_portal_invitations) - Get an employee member portal invitation
* [delete_v1_employees_employee_id_member_portal_invitations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/memberportalinvitations/README.md#delete_v1_employees_employee_id_member_portal_invitations) - Cancel an employee member portal invitation
* [post_v1_contractors_contractor_uuid_member_portal_invitations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/memberportalinvitations/README.md#post_v1_contractors_contractor_uuid_member_portal_invitations) - Create a contractor member portal invitation
* [get_v1_contractors_contractor_uuid_member_portal_invitations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/memberportalinvitations/README.md#get_v1_contractors_contractor_uuid_member_portal_invitations) - Get a contractor member portal invitation
* [delete_v1_contractors_contractor_uuid_member_portal_invitations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/memberportalinvitations/README.md#delete_v1_contractors_contractor_uuid_member_portal_invitations) - Cancel a contractor member portal invitation

### [Notifications](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/notifications/README.md)

* [get_company_notifications](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/notifications/README.md#get_company_notifications) - Get notifications for company
* [get_details](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/notifications/README.md#get_details) - Get a notification's details

### [PaymentConfigs](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/paymentconfigssdk/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/paymentconfigssdk/README.md#get) - Get a company's payment configs
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/paymentconfigssdk/README.md#update) - Update a company's payment configs

### [PayrollCancellations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrollcancellations/README.md)

* [post_v1_payroll_batches](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrollcancellations/README.md#post_v1_payroll_batches) - Create a payroll cancellation batch
* [get_v1_payroll_batches_payroll_batch_uuid](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrollcancellations/README.md#get_v1_payroll_batches_payroll_batch_uuid) - Get a payroll cancellation batch

### [PayrollDigests](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolldigests/README.md)

* [post_v1_payroll_digests](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolldigests/README.md#post_v1_payroll_digests) - Create a payroll digest batch
* [get_v1_payroll_digests_payroll_digest_uuid](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolldigests/README.md#get_v1_payroll_digests_payroll_digest_uuid) - Get a payroll digest batch

### [Payrolls](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md)

* [generate_printable_checks](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#generate_printable_checks) - Generate printable payroll checks (pdf)
* [get_pay_stubs](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#get_pay_stubs) - Get an employee's pay stubs
* [get_pay_stub](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#get_pay_stub) - Get an employee pay stub (pdf)
* [get_v1_companies_company_id_payrolls_id_partner_disbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#get_v1_companies_company_id_payrolls_id_partner_disbursements) - Get partner disbursements for a payroll
* [patch_v1_companies_company_id_payrolls_id_partner_disbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#patch_v1_companies_company_id_payrolls_id_partner_disbursements) - Update partner disbursements for a payroll
* [get_approved_reversals](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#get_approved_reversals) - Get approved payroll reversals
* [get_receipt](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#get_receipt) - Get a single payroll receipt
* [cancel](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#cancel) - Cancel a payroll
* [prepare](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#prepare) - Prepare a payroll for update
* [calculate](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#calculate) - Calculate a payroll
* [get_blockers](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#get_blockers) - Get all payroll blockers for a company
* [skip](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#skip) - Skip a payroll
* [submit](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#submit) - Submit payroll
* [calculate_gross_up](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#calculate_gross_up) - Calculate gross up for a payroll
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#get) - Get a single payroll
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#update) - Update a payroll by ID
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#delete) - Delete a payroll
* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#list) - Get all payrolls for a company
* [create_off_cycle](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payrolls/README.md#create_off_cycle) - Create an off-cycle payroll

### [PaySchedules](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md)

* [get_pay_periods](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#get_pay_periods) - Get pay periods for a company
* [get_unprocessed_termination_periods](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#get_unprocessed_termination_periods) - Get termination pay periods for a company
* [get_all](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#get_all) - Get the pay schedules for a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#create) - Create a new pay schedule
* [get_preview](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#get_preview) - Preview pay schedule dates
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#get) - Get a pay schedule
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#update) - Update a pay schedule
* [preview_assignment](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#preview_assignment) - Preview pay schedule assignments for a company
* [assign](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#assign) - Assign pay schedules for a company
* [get_assignments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/payschedules/README.md#get_assignments) - Get pay schedule assignments for a company

### [PeopleBatches](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/peoplebatches/README.md)

* [post_v1_companies_company_id_people_batches](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/peoplebatches/README.md#post_v1_companies_company_id_people_batches) - Create a people batch
* [get_v1_people_batches_people_batch_uuid](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/peoplebatches/README.md#get_v1_people_batches_people_batch_uuid) - Get a people batch

### [RecoveryCases](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/recoverycases/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/recoverycases/README.md#get) - Get all recovery cases for a company
* [redebit](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/recoverycases/README.md#redebit) - Initiate a redebit for a recovery case

### [Reimbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reimbursements/README.md)

* [get_v1_employees_employee_id_recurring_reimbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reimbursements/README.md#get_v1_employees_employee_id_recurring_reimbursements) - Get recurring reimbursements for an employee
* [post_v1_employees_employee_id_recurring_reimbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reimbursements/README.md#post_v1_employees_employee_id_recurring_reimbursements) - Create a recurring reimbursement
* [get_v1_recurring_reimbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reimbursements/README.md#get_v1_recurring_reimbursements) - Get a recurring reimbursement
* [put_v1_recurring_reimbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reimbursements/README.md#put_v1_recurring_reimbursements) - Update a recurring reimbursement
* [delete_v1_recurring_reimbursements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reimbursements/README.md#delete_v1_recurring_reimbursements) - Delete a recurring reimbursement

### [Reports](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reports/README.md)

* [post_v1_bulk_reports](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reports/README.md#post_v1_bulk_reports) - Create a bulk report batch
* [get_v1_bulk_reports_request_uuid](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reports/README.md#get_v1_bulk_reports_request_uuid) - Get a bulk report batch
* [post_v1_companies_company_id_reports_employees_annual_fica_wage](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reports/README.md#post_v1_companies_company_id_reports_employees_annual_fica_wage) - Create an employees annual FICA wage report
* [create_custom](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reports/README.md#create_custom) - Create a custom report
* [post_payrolls_payroll_uuid_reports_general_ledger](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reports/README.md#post_payrolls_payroll_uuid_reports_general_ledger) - Create a general ledger report
* [get_reports_request_uuid](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reports/README.md#get_reports_request_uuid) - Get a report
* [get_template](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reports/README.md#get_template) - Get a report template

### [ReverseWireTransactions](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reversewiretransactions/README.md)

* [get_reverse_wire_transactions](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/reversewiretransactions/README.md#get_reverse_wire_transactions) - Get all reverse wire transactions for a company

### [SalaryEstimates](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/salaryestimates/README.md)

* [post_v1_employees_employee_id_salary_estimates](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/salaryestimates/README.md#post_v1_employees_employee_id_salary_estimates) - Create a salary estimate for an employee
* [get_v1_salary_estimates_id](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/salaryestimates/README.md#get_v1_salary_estimates_id) - Get a salary estimate
* [put_v1_salary_estimates_id](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/salaryestimates/README.md#put_v1_salary_estimates_id) - Update a salary estimate
* [post_v1_salary_estimates_uuid_accept](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/salaryestimates/README.md#post_v1_salary_estimates_uuid_accept) - Accept a salary estimate
* [get_v1_salary_estimates_occupations](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/salaryestimates/README.md#get_v1_salary_estimates_occupations) - Search for BLS occupations

### [Signatories](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/signatories/README.md)

* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/signatories/README.md#list) - Get the signatories for a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/signatories/README.md#create) - Create a signatory
* [invite](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/signatories/README.md#invite) - Invite a signatory
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/signatories/README.md#update) - Update a signatory
* [delete](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/signatories/README.md#delete) - Delete a signatory

### [TaxFilings](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxfilings/README.md)

* [get_tax_filings](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxfilings/README.md#get_tax_filings) - Get all tax filings for a company
* [get_tax_filing](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxfilings/README.md#get_tax_filing) - Get a tax filing for a company

### [TaxPayments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxpayments/README.md)

* [get_tax_payments](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxpayments/README.md#get_tax_payments) - Get all tax payments for a company
* [get_tax_payment](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxpayments/README.md#get_tax_payment) - Get a tax payment for a company

### [TaxRequirements](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxrequirements/README.md)

* [get_all](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxrequirements/README.md#get_all) - Get all tax requirements for a company
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxrequirements/README.md#get) - Get tax requirements for a state
* [update_state](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/taxrequirements/README.md#update_state) - Update tax requirements for a state

### [TimeOffRequests](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md)

* [post_v1_companies_company_uuid_time_off_admin_approved_requests](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md#post_v1_companies_company_uuid_time_off_admin_approved_requests) - Create an admin-approved time off request
* [get_v1_companies_company_uuid_time_off_balances](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md#get_v1_companies_company_uuid_time_off_balances) - Get time off balances for a company
* [get_v1_companies_company_uuid_time_off_requests](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md#get_v1_companies_company_uuid_time_off_requests) - List time off requests for a company
* [post_v1_companies_company_uuid_time_off_requests](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md#post_v1_companies_company_uuid_time_off_requests) - Create a time off request
* [post_v1_companies_company_uuid_time_off_requests_preview](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md#post_v1_companies_company_uuid_time_off_requests_preview) - Preview a time off request
* [get_v1_time_off_requests_time_off_request_uuid](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md#get_v1_time_off_requests_time_off_request_uuid) - Get a time off request
* [delete_v1_time_off_requests_time_off_request_uuid](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md#delete_v1_time_off_requests_time_off_request_uuid) - Delete a time off request
* [put_v1_time_off_requests_time_off_request_uuid_approve](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md#put_v1_time_off_requests_time_off_request_uuid_approve) - Approve a time off request
* [put_v1_time_off_requests_time_off_request_uuid_decline](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffrequests/README.md#put_v1_time_off_requests_time_off_request_uuid_decline) - Decline a time off request

### [TimeOffPolicies](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md)

* [calculate_accruing_time_off_hours](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md#calculate_accruing_time_off_hours) - Calculate accruing time off hours
* [get_all](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md#get_all) - Get all time off policies for a company
* [create](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md#create) - Create a time off policy
* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md#get) - Get a time off policy
* [update](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md#update) - Update a time off policy
* [deactivate](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md#deactivate) - Deactivate a time off policy
* [add_employees](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md#add_employees) - Add employees to a time off policy
* [remove_employees](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md#remove_employees) - Remove employees from a time off policy
* [update_balance](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/timeoffpolicies/README.md#update_balance) - Update employee time off balances

### [TreasuryTippedOccupationCodes](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/treasurytippedoccupationcodes/README.md)

* [get_companies_company_uuid_treasury_tipped_occupation_codes](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/treasurytippedoccupationcodes/README.md#get_companies_company_uuid_treasury_tipped_occupation_codes) - Get Treasury Tipped Occupation Codes

### [Webhooks](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/webhooks/README.md)

* [list_subscriptions](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/webhooks/README.md#list_subscriptions) - List webhook subscriptions
* [create_subscription](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/webhooks/README.md#create_subscription) - Create a webhook subscription
* [get_subscription](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/webhooks/README.md#get_subscription) - Get a webhook subscription
* [update_subscription](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/webhooks/README.md#update_subscription) - Update a webhook subscription
* [delete_subscription](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/webhooks/README.md#delete_subscription) - Delete a webhook subscription
* [request_verification_token](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/webhooks/README.md#request_verification_token) - Request a verification token for a webhook subscription
* [verify](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/webhooks/README.md#verify) - Verify a webhook subscription
* [get_v1_webhooks_health_check](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/webhooks/README.md#get_v1_webhooks_health_check) - Get the webhooks health status

### [WireInRequests](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/wireinrequests/README.md)

* [get](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/wireinrequests/README.md#get) - Get a single Wire In Request
* [submit](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/wireinrequests/README.md#submit) - Submit a wire in request
* [list](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/docs/sdks/wireinrequests/README.md#list) - Get all Wire In Requests for a company

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start File uploads [file-upload] -->
## File uploads

Certain SDK methods accept file objects as part of a request body or multi-part request. It is possible and typically recommended to upload files as a stream rather than reading the entire contents into memory. This avoids excessive memory consumption and potentially crashing with out-of-memory errors when working with very large files. The following example demonstrates how to attach a file stream to a request.

> [!TIP]
>
> For endpoints that handle file uploads bytes arrays can also be used. However, using streams is recommended for large files.
>

```python
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto
import os


with Gusto(
    company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
) as gusto:

    res = gusto.company_attachments.create(company_id="<id>", document={
        "file_name": "example.file",
        "content": open("example.file", "rb"),
    }, category=gusto_embedded_v_2026_06_15.CompanyAttachmentCreateRequestBodyCategory.GEP_NOTICE, x_gusto_api_version=gusto_embedded_v_2026_06_15.PostV1CompaniesAttachmentHeaderXGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

    # Handle response
    print(res)

```
<!-- End File uploads [file-upload] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `RetryConfig` object to the call:
```python
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto
from gusto_embedded_v_2026_06_15.utils import BackoffStrategy, RetryConfig
import os


with Gusto(
    company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
) as gusto:

    res = gusto.ach_transactions.get_all(company_uuid="<id>", x_gusto_api_version=gusto_embedded_v_2026_06_15.XGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15,
        RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False))

    # Handle response
    print(res)

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `retry_config` optional parameter when initializing the SDK:
```python
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto
from gusto_embedded_v_2026_06_15.utils import BackoffStrategy, RetryConfig
import os


with Gusto(
    retry_config=RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False),
    company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
) as gusto:

    res = gusto.ach_transactions.get_all(company_uuid="<id>", x_gusto_api_version=gusto_embedded_v_2026_06_15.XGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

    # Handle response
    print(res)

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`GustoError`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/gustoerror.py) is the base class for all HTTP error responses. It has the following properties:

| Property           | Type             | Description                                                                             |
| ------------------ | ---------------- | --------------------------------------------------------------------------------------- |
| `err.message`      | `str`            | Error message                                                                           |
| `err.status_code`  | `int`            | HTTP response status code eg `404`                                                      |
| `err.headers`      | `httpx.Headers`  | HTTP response headers                                                                   |
| `err.body`         | `str`            | HTTP body. Can be empty string if no body is returned.                                  |
| `err.raw_response` | `httpx.Response` | Raw HTTP response                                                                       |
| `err.data`         |                  | Optional. Some errors may contain structured data. [See Error Classes](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#error-classes). |

### Example
```python
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto, models
import os


with Gusto(
    company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
) as gusto:
    res = None
    try:

        res = gusto.ach_transactions.get_all(company_uuid="<id>", x_gusto_api_version=gusto_embedded_v_2026_06_15.XGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

        # Handle response
        print(res)


    except models.GustoError as e:
        # The base class for HTTP error responses
        print(e.message)
        print(e.status_code)
        print(e.body)
        print(e.headers)
        print(e.raw_response)

        # Depending on the method different errors may be thrown
        if isinstance(e, models.NotFoundErrorObject):
            print(e.data.errors)  # List[gusto_embedded_v_2026_06_15.NotFoundErrorObjectErrors]
```

### Error Classes
**Primary errors:**
* [`GustoError`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/gustoerror.py): The base class for HTTP error responses.
  * [`NotFoundErrorObject`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/notfounderrorobject.py): Not Found     The requested resource does not exist. Make sure the provided ID/UUID is valid. *

<details><summary>Less common errors (13)</summary>

<br />

**Network errors:**
* [`httpx.RequestError`](https://www.python-httpx.org/exceptions/#httpx.RequestError): Base class for request errors.
    * [`httpx.ConnectError`](https://www.python-httpx.org/exceptions/#httpx.ConnectError): HTTP client was unable to make a request to a server.
    * [`httpx.TimeoutException`](https://www.python-httpx.org/exceptions/#httpx.TimeoutException): HTTP request timed out.


**Inherit from [`GustoError`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/gustoerror.py)**:
* [`UnprocessableEntityError1`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/unprocessableentityerror1.py): Unprocessable Entity    This may happen when the body of your request contains errors such as `invalid_attribute_value`, or the request fails due to an `invalid_operation`. See the [Errors Categories](https://docs.gusto.com/embedded-payroll/docs/error-categories) guide for more details. Applicable to 175 of 321 methods.*
* [`ConflictErrorObject`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/conflicterrorobject.py): Conflict    This may happen when the resource version provided does not match the current version — retrieve the latest version and retry — or when the request conflicts with another in-progress operation on the same resource. See the [Errors Categories](https://docs.gusto.com/embedded-payroll/docs/error-categories) guide for more details. Status code `409`. Applicable to 6 of 321 methods.*
* [`ForbiddenErrorObject`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/forbiddenerrorobject.py): Forbidden    The targeted company has been archived because its EIN was reassigned to a replacement company. Use the replacement company referenced in the error metadata. Status code `403`. Applicable to 1 of 321 methods.*
* [`PayrollBatchConflictError`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/payrollbatchconflicterror.py): Error response when a payroll cancellation idempotency key has already been used by the same partner. Status code `409`. Applicable to 1 of 321 methods.*
* [`PayrollDigestConflictError`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/payrolldigestconflicterror.py): Error response when a payroll digest idempotency key has already been used by the same partner. Status code `409`. Applicable to 1 of 321 methods.*
* [`PeopleBatchConflictError`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/peoplebatchconflicterror.py): Error response when a people batch idempotency key conflict occurs. Status code `409`. Applicable to 1 of 321 methods.*
* [`PayrollBlockersError`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/payrollblockerserror.py): Payroll Blockers Error  For detailed information, see the [Payroll Blockers guide](https://docs.gusto.com/embedded-payroll/docs/payroll-blockers). Status code `422`. Applicable to 1 of 321 methods.*
* [`ServiceUnavailableErrorObject`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/serviceunavailableerrorobject.py): Service Unavailable    A dependency of this endpoint is temporarily unavailable. The request is valid and is safe to retry. Use the `Retry-After` response header to decide how long to wait before retrying with backoff. Status code `503`. Applicable to 1 of 321 methods.*
* [`ResponseValidationError`](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/./src/gusto_embedded_v_2026_06_15/models/responsevalidationerror.py): Type mismatch between the response data and the expected Pydantic model. Provides access to the Pydantic validation error via the `cause` attribute.

</details>

\* Check [the method documentation](https://github.com/Gusto/gusto-python-client/blob/master/gusto_embedded_v_2026_06_15/#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Name

You can override the default server globally by passing a server name to the `server: str` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the names associated with the available servers:

| Name   | Server                       | Description |
| ------ | ---------------------------- | ----------- |
| `demo` | `https://api.gusto-demo.com` | Demo        |
| `prod` | `https://api.gusto.com`      | Prod        |

#### Example

```python
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto
import os


with Gusto(
    server="demo",
    company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
) as gusto:

    res = gusto.ach_transactions.get_all(company_uuid="<id>", x_gusto_api_version=gusto_embedded_v_2026_06_15.XGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

    # Handle response
    print(res)

```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `server_url: str` optional parameter when initializing the SDK client instance. For example:
```python
import gusto_embedded_v_2026_06_15
from gusto_embedded_v_2026_06_15 import Gusto
import os


with Gusto(
    server_url="https://api.gusto-demo.com",
    company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
) as gusto:

    res = gusto.ach_transactions.get_all(company_uuid="<id>", x_gusto_api_version=gusto_embedded_v_2026_06_15.XGustoAPIVersion.TWO_THOUSAND_AND_TWENTY_SIX_MINUS_06_MINUS_15)

    # Handle response
    print(res)

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Python SDK makes API calls using the [httpx](https://www.python-httpx.org/) HTTP library.  In order to provide a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration, you can initialize the SDK client with your own HTTP client instance.
Depending on whether you are using the sync or async version of the SDK, you can pass an instance of `HttpClient` or `AsyncHttpClient` respectively, which are Protocol's ensuring that the client has the necessary methods to make API calls.
This allows you to wrap the client with your own custom logic, such as adding custom headers, logging, or error handling, or you can just pass an instance of `httpx.Client` or `httpx.AsyncClient` directly.

For example, you could specify a header for every request that this sdk makes as follows:
```python
from gusto_embedded_v_2026_06_15 import Gusto
import httpx

http_client = httpx.Client(headers={"x-custom-header": "someValue"})
s = Gusto(client=http_client)
```

or you could wrap the client with your own custom logic:
```python
from gusto_embedded_v_2026_06_15 import Gusto
from gusto_embedded_v_2026_06_15.httpclient import AsyncHttpClient
import httpx

class CustomClient(AsyncHttpClient):
    client: AsyncHttpClient

    def __init__(self, client: AsyncHttpClient):
        self.client = client

    async def send(
        self,
        request: httpx.Request,
        *,
        stream: bool = False,
        auth: Union[
            httpx._types.AuthTypes, httpx._client.UseClientDefault, None
        ] = httpx.USE_CLIENT_DEFAULT,
        follow_redirects: Union[
            bool, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
    ) -> httpx.Response:
        request.headers["Client-Level-Header"] = "added by client"

        return await self.client.send(
            request, stream=stream, auth=auth, follow_redirects=follow_redirects
        )

    def build_request(
        self,
        method: str,
        url: httpx._types.URLTypes,
        *,
        content: Optional[httpx._types.RequestContent] = None,
        data: Optional[httpx._types.RequestData] = None,
        files: Optional[httpx._types.RequestFiles] = None,
        json: Optional[Any] = None,
        params: Optional[httpx._types.QueryParamTypes] = None,
        headers: Optional[httpx._types.HeaderTypes] = None,
        cookies: Optional[httpx._types.CookieTypes] = None,
        timeout: Union[
            httpx._types.TimeoutTypes, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
        extensions: Optional[httpx._types.RequestExtensions] = None,
    ) -> httpx.Request:
        return self.client.build_request(
            method,
            url,
            content=content,
            data=data,
            files=files,
            json=json,
            params=params,
            headers=headers,
            cookies=cookies,
            timeout=timeout,
            extensions=extensions,
        )

s = Gusto(async_client=CustomClient(httpx.AsyncClient()))
```
### httpx2 (Pydantic's httpx fork)

[httpx2](https://httpx2.pydantic.dev/) is Pydantic's maintained fork of `httpx`. To run this SDK on httpx2, call `alias_httpx()` at your program's entry point, before importing the SDK, so every `import httpx` — including the ones inside the SDK — resolves to `httpx2`:
```python
import httpx2

httpx2.alias_httpx()

from gusto_embedded_v_2026_06_15 import Gusto

s = Gusto()
```

An SDK can also be generated against httpx2 directly, so it depends on the fork instead of `httpx`, by setting `python.httpClientLibrary: httpx2` in `gen.yaml`.
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Resource Management [resource-management] -->
## Resource Management

The `Gusto` class implements the context manager protocol and registers a finalizer function to close the underlying sync and async HTTPX clients it uses under the hood. This will close HTTP connections, release memory and free up other resources held by the SDK. In short-lived Python programs and notebooks that make a few SDK method calls, resource management may not be a concern. However, in longer-lived programs, it is beneficial to create a single SDK instance via a [context manager][context-manager] and reuse it across the application.

[context-manager]: https://docs.python.org/3/reference/datamodel.html#context-managers

```python
from gusto_embedded_v_2026_06_15 import Gusto
import os
def main():

    with Gusto(
        company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
    ) as gusto:
        # Rest of application here...
        pass


# Or when using async:
async def amain():

    async with Gusto(
        company_access_auth=os.getenv("GUSTO_COMPANY_ACCESS_AUTH"),
    ) as gusto:
        # Rest of application here...
        pass
```
<!-- End Resource Management [resource-management] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass your own logger class directly into your SDK.
```python
from gusto_embedded_v_2026_06_15 import Gusto
import logging

logging.basicConfig(level=logging.DEBUG)
s = Gusto(debug_logger=logging.getLogger("gusto_embedded_v_2026_06_15"))
```

You can also enable a default debug logger by setting an environment variable `GUSTO_DEBUG` to `true`, `1`, `yes` or `on` (case-insensitive). Any other value leaves it off.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=gusto-embedded-v-2026-06-15&utm_campaign=python)
