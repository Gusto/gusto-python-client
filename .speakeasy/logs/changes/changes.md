## Python SDK Changes:
* `gusto.jobs_and_compensations.get_compensations()`:  `response.[].title` **Changed** (Breaking ⚠️)
* `gusto.people_batches.post_v1_companies_company_id_people_batches()`: 
  * `request.batch[]` **Changed** (Breaking ⚠️)
    - `bank_accounts[].name` **Changed** (Breaking ⚠️)
    - `job.title` **Changed**
* `gusto.pay_schedules.get_all()`: `response.[]` **Changed** (Breaking ⚠️)
    - `auto_payroll_enablement_blockers` **Removed** (Breaking ⚠️)
    - `day_1` **Deprecated**
    - `day_2` **Deprecated**
    - `workweek_start_day` **Added**
* `gusto.historical_employees.update()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto.payrolls.prepare()`: `response` **Changed** (Breaking ⚠️)
    - `employee_compensations[].custom_withholdings` **Added**
    - `employee_compensations[].fixed_compensations[].breakdowns` **Added**
    - `employee_compensations[].hourly_compensations[].breakdowns` **Added**
    - `employee_compensations[].paid_time_off[].approved_request_hours` **Added**
    - `pay_period.end_date` **Changed** (Breaking ⚠️)
    - `pay_period.start_date` **Changed** (Breaking ⚠️)
    - `workweeks` **Added**
* `gusto.payrolls.cancel()`: `response.pay_period` **Changed** (Breaking ⚠️)
    - `end_date` **Changed** (Breaking ⚠️)
    - `start_date` **Changed** (Breaking ⚠️)
* `gusto.payrolls.create_off_cycle()`: 
  *  `request.employee_uuids` **Changed** (Breaking ⚠️)
  * `response` **Changed** (Breaking ⚠️)
    - `employee_compensations[].custom_withholdings` **Added**
    - `employee_compensations[].fixed_compensations[].breakdowns` **Added**
    - `employee_compensations[].hourly_compensations[].breakdowns` **Added**
    - `employee_compensations[].paid_time_off[].approved_request_hours` **Added**
    - `pay_period.end_date` **Changed** (Breaking ⚠️)
    - `pay_period.start_date` **Changed** (Breaking ⚠️)
    - `workweeks` **Added**
* `gusto.payrolls.list()`: `response.[].pay_period` **Changed** (Breaking ⚠️)
    - `end_date` **Changed** (Breaking ⚠️)
    - `start_date` **Changed** (Breaking ⚠️)
* `gusto.payrolls.update()`: 
  * `request.employee_compensations[]` **Changed**
    - `custom_withholdings` **Added**
    - `fixed_compensations[].breakdowns` **Added**
    - `hourly_compensations[].breakdowns` **Added**
  * `response` **Changed** (Breaking ⚠️)
    - `employee_compensations[].custom_withholdings` **Added**
    - `employee_compensations[].fixed_compensations[].breakdowns` **Added**
    - `employee_compensations[].hourly_compensations[].breakdowns` **Added**
    - `employee_compensations[].paid_time_off[].approved_request_hours` **Added**
    - `pay_period.end_date` **Changed** (Breaking ⚠️)
    - `pay_period.start_date` **Changed** (Breaking ⚠️)
    - `workweeks` **Added**
  * `errors[]` **Changed** (Breaking ⚠️)
    - `errors` **Removed** (Breaking ⚠️)
    - `metadata` **Removed** (Breaking ⚠️)
* `gusto.payrolls.get()`: `response` **Changed** (Breaking ⚠️)
    - `employee_compensations[].benefits[].company_contribution` **Changed** (Breaking ⚠️)
    - `employee_compensations[].benefits[].employee_deduction` **Changed** (Breaking ⚠️)
    - `employee_compensations[].custom_withholdings` **Added**
    - `employee_compensations[].deductions[].amount` **Changed** (Breaking ⚠️)
    - `employee_compensations[].fixed_compensations[].breakdowns` **Added**
    - `employee_compensations[].hourly_compensations[].breakdowns` **Added**
    - `employee_compensations[].paid_time_off[].approved_request_hours` **Added**
    - `employee_compensations[].pay_adjustments` **Added**
    - `employee_compensations[].taxes[].amount` **Changed** (Breaking ⚠️)
    - `pay_period.end_date` **Changed** (Breaking ⚠️)
    - `pay_period.start_date` **Changed** (Breaking ⚠️)
* `gusto.employees.create_historical()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto.employees.create()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto.employees.list()`: 
  *  `request.flsa_status` **Added**
  * `response.[]` **Changed** (Breaking ⚠️)
    - `company_name` **Added**
    - `jobs[].compensations[].title` **Changed** (Breaking ⚠️)
    - `jobs[].current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `jobs[].location.warnings` **Added**
    - `jobs[].treasury_tipped_occupation_codes` **Added**
* `gusto.employees.update()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto.employees.get()`: `response` **Changed** (Breaking ⚠️)
    - `additional_properties` **Added**
    - `all_home_addresses` **Added**
    - `company_name` **Added**
    - `current_home_address` **Added**
    - `jobs[].compensations[].title` **Changed** (Breaking ⚠️)
    - `jobs[].current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `jobs[].location.warnings` **Added**
    - `jobs[].treasury_tipped_occupation_codes` **Added**
* `gusto.contractor_payment_groups.get()`:  `response.contractor_payments[].contractor_uuid` **Changed** (Breaking ⚠️)
* `gusto.contractor_payment_groups.create()`:  `response.contractor_payments[].contractor_uuid` **Changed** (Breaking ⚠️)
* `gusto.contractor_payment_groups.fund()`:  `response.contractor_payments[].contractor_uuid` **Changed** (Breaking ⚠️)
* `gusto.jobs_and_compensations.create_job()`: 
  *  `request.title` **Changed**
  * `response` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto.jobs_and_compensations.get_jobs()`: `response.[]` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto.jobs_and_compensations.update()`: 
  *  `request.treasury_tipped_occupation_codes` **Added**
  * `response` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto.jobs_and_compensations.get_job()`: `response` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto.jobs_and_compensations.update_compensation()`:  `response.title` **Changed** (Breaking ⚠️)
* `gusto.jobs_and_compensations.get_compensation()`:  `response.title` **Changed** (Breaking ⚠️)
* `gusto.jobs_and_compensations.create_compensation()`:  `response.title` **Changed** (Breaking ⚠️)
* `gusto.treasury_tipped_occupation_codes.get_companies_company_uuid_treasury_tipped_occupation_codes()`: **Added**
* `gusto.member_portal_invitations.get_v1_employees_employee_id_member_portal_invitations()`: **Added**
* `gusto.contractor_payments.list()`: **Removed** (Breaking ⚠️)
* `gusto.contractor_payments.create()`: **Removed** (Breaking ⚠️)
* `gusto.contractor_payments.get()`: **Removed** (Breaking ⚠️)
* `gusto.contractor_payments.delete()`: **Removed** (Breaking ⚠️)
* `gusto.contractor_payments.preview()`: **Removed** (Breaking ⚠️)
* `gusto.contractor_payments.get_receipt()`: **Removed** (Breaking ⚠️)
* `gusto.contractor_payments.fund()`: **Removed** (Breaking ⚠️)
* `gusto.contractor_payments.get_v1_contractor_payments_contractor_payment_id_pdf()`: **Removed** (Breaking ⚠️)
* `gusto.ach_transactions.get_all()`:  `response.[].ach_trace_identifier` **Added**
* `gusto.companies.suspensions.suspend()`: `request.leaving_for` **Changed**
    - `enum(mercury)` **Added**
    - `enum(other_peo)` **Added**
    - `enum(rippling_peo)` **Added**
    - `enum(sequoia_one)` **Added**
    - `enum(toast)` **Added**
* `gusto.industry_selection.update()`:  `error.status[503]` **Added**
* `gusto.tax_requirements.get()`: `response.requirement_sets[].requirements[]` **Changed**
    - `default_value_applied` **Added**
    - `payroll_blocking` **Added**
* `gusto.federal_tax_details.get()`: `response` **Changed**
    - `has_ssa_employer_pin` **Added**
    - `ssa_employer_pin_collectable` **Added**
* `gusto.federal_tax_details.update()`: 
  *  `request.ssa_employer_pin` **Added**
  * `response` **Changed**
    - `has_ssa_employer_pin` **Added**
    - `ssa_employer_pin_collectable` **Added**
  *  `error.status[403]` **Added**
* `gusto.tax_payments.get_tax_payment()`: **Added**
* `gusto.tax_payments.get_tax_payments()`: **Added**
* `gusto.tax_filings.get_tax_filing()`: **Added**
* `gusto.tax_filings.get_tax_filings()`: **Added**
* `gusto.reverse_wire_transactions.get_reverse_wire_transactions()`: **Added**
* `gusto.payroll_cancellations.get_v1_payroll_batches_payroll_batch_uuid()`: **Added**
* `gusto.payroll_cancellations.post_v1_payroll_batches()`: **Added**
* `gusto.member_portal_invitations.delete_v1_contractors_contractor_uuid_member_portal_invitations()`: **Added**
* `gusto.contractors.get_address()`:  `response.warnings` **Added**
* `gusto.contractors.update_address()`:  `response.warnings` **Added**
* `gusto.contractors.post_v1_contractors_contractor_uuid_rehire()`:  `error.status[422]` **Added**
* `gusto.contractors.delete_v1_contractors_contractor_uuid_rehire()`:  `error.status[422]` **Added**
* `gusto.contractors.post_v1_contractors_contractor_uuid_termination()`:  `error.status[422]` **Added**
* `gusto.contractors.delete_v1_contractors_contractor_uuid_termination()`:  `error.status[422]` **Added**
* `gusto.contractors.get()`: `response` **Changed**
    - `additional_properties` **Added**
    - `company_name` **Added**
    - `work_email` **Added**
* `gusto.contractors.update()`: 
  *  `request.work_email` **Added**
  *  `response.work_email` **Added**
* `gusto.contractors.list()`: `response.[]` **Changed**
    - `additional_properties` **Added**
    - `company_name` **Added**
    - `work_email` **Added**
* `gusto.contractors.create()`: 
  *  `request.work_email` **Added**
  *  `response.work_email` **Added**
* `gusto.member_portal_invitations.get_v1_contractors_contractor_uuid_member_portal_invitations()`: **Added**
* `gusto.member_portal_invitations.post_v1_contractors_contractor_uuid_member_portal_invitations()`: **Added**
* `gusto.member_portal_invitations.delete_v1_employees_employee_id_member_portal_invitations()`: **Added**
* `gusto.contractor_payment_groups.patch_v1_contractor_payment_groups_id_partner_disbursements()`: 
  * `request.disbursements[].payment_method` **Changed**
    - `enum(correction_payment)` **Added**
    - `enum(historical_payment)` **Added**
* `gusto.earning_types.list()`: `response.default[]` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
* `gusto.earning_types.create()`: 
  * `request` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
  * `response` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
* `gusto.earning_types.update()`: 
  * `request` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
  * `response` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
* `gusto.companies.put_v1_partner_managed_companies_company_uuid_disassociate()`: **Added**
* `gusto.member_portal_invitations.post_v1_employees_employee_id_member_portal_invitations()`: **Added**
* `gusto.contractor_payments.fund()`: **Added**
* `gusto.contractor_payments.get_receipt()`: **Added**
* `gusto.employees.get_onboarding_status()`:  `response.blockers` **Added**
* `gusto.employees.update_onboarding_status()`:  `response.blockers` **Added**
* `gusto.contractor_payments.preview()`: **Added**
* `gusto.reports.create_custom()`: `request` **Changed**
    - `columns[].enum(additional_earnings)` **Added**
    - `columns[].enum(employee_state_income_tax)` **Added**
    - `date_filter_type` **Added**
    - `groupings` **Changed**
* `gusto.payrolls.get_approved_reversals()`:  `request.x_gusto_api_version` **Changed**
* `gusto.contractor_payments.delete()`: **Added**
* `gusto.contractor_payments.get()`: **Added**
* `gusto.contractor_payments.create()`: **Added**
* `gusto.contractor_payments.list()`: **Added**
* `gusto.payrolls.get_receipt()`: `request` **Changed**
    - `page` **Added**
    - `per` **Added**
* `gusto.contractor_payments.get_v1_contractor_payments_contractor_payment_id_pdf()`: **Added**
* `gusto.contractor_payments.get_v1_contractors_contractor_uuid_payments()`: **Added**
* `gusto.payrolls.skip()`:  `error.status[409]` **Added**
* `gusto.generated_documents.get()`: `request` **Changed**
    - `document_type.enum(printable_contractor_payment_checks)` **Added**
    - `x_gusto_api_version` **Changed**
* `gusto.contractor_payment_groups.post_v1_contractor_payment_groups_contractor_payment_group_uuid_generated_documents_printable_contractor_payment_checks()`: **Added**
* `gusto.employee_addresses.get()`:  `response.[].warnings` **Added**
* `gusto.employee_addresses.create()`:  `response.warnings` **Added**
* `gusto.employee_addresses.retrieve_home_address()`:  `response.warnings` **Added**
* `gusto.employee_addresses.update()`:  `response.warnings` **Added**
* `gusto.locations.retrieve()`:  `response.warnings` **Added**
* `gusto.locations.update()`:  `response.warnings` **Added**
* `gusto.locations.get()`:  `response.[].warnings` **Added**
* `gusto.locations.create()`:  `response.warnings` **Added**
* `gusto.reports.get_v1_bulk_reports_request_uuid()`: **Added**
* `gusto.pay_schedules.create()`: 
  * `request` **Changed**
    - `day_1` **Deprecated**
    - `day_2` **Deprecated**
    - `first_pay_period_end_day` **Added**
    - `first_pay_period_pay_day` **Added**
    - `second_pay_period_end_day` **Added**
    - `second_pay_period_pay_day` **Added**
    - `workweek_start_day` **Added**
  * `response` **Changed**
    - `day_1` **Deprecated**
    - `day_2` **Deprecated**
    - `first_pay_period_end_day` **Added**
    - `first_pay_period_pay_day` **Added**
    - `second_pay_period_end_day` **Added**
    - `second_pay_period_pay_day` **Added**
    - `workweek_start_day` **Added**
* `gusto.pay_schedules.get_preview()`: `request` **Changed**
    - `day_1` **Deprecated**
    - `day_2` **Deprecated**
    - `first_pay_period_end_day` **Added**
    - `first_pay_period_pay_day` **Added**
    - `pay_schedule_uuid` **Added**
    - `second_pay_period_end_day` **Added**
    - `second_pay_period_pay_day` **Added**
* `gusto.pay_schedules.get()`: `response` **Changed**
    - `day_1` **Deprecated**
    - `day_2` **Deprecated**
    - `first_pay_period_end_day` **Added**
    - `first_pay_period_pay_day` **Added**
    - `second_pay_period_end_day` **Added**
    - `second_pay_period_pay_day` **Added**
    - `workweek_start_day` **Added**
* `gusto.pay_schedules.update()`: 
  * `request` **Changed**
    - `day_1` **Deprecated**
    - `day_2` **Deprecated**
    - `first_pay_period_end_day` **Added**
    - `first_pay_period_pay_day` **Added**
    - `second_pay_period_end_day` **Added**
    - `second_pay_period_pay_day` **Added**
    - `workweek_start_day` **Added**
  * `response` **Changed**
    - `day_1` **Deprecated**
    - `day_2` **Deprecated**
    - `first_pay_period_end_day` **Added**
    - `first_pay_period_pay_day` **Added**
    - `second_pay_period_end_day` **Added**
    - `second_pay_period_pay_day` **Added**
    - `workweek_start_day` **Added**
* `gusto.time_off_policies.add_employees()`:  `error.status[409]` **Added**
* `gusto.time_off_policies.remove_employees()`:  `error.status[409]` **Added**
* `gusto.reports.post_v1_bulk_reports()`: **Added**
* `gusto.time_off_requests.post_v1_companies_company_uuid_time_off_requests_preview()`:  `response.negative_balance_limit_hours` **Added**
* `gusto.webhooks.list_subscriptions()`: `response.[].subscription_types[]` **Changed**
    - `enum(time_off_request)` **Added**
    - `enum(time_sheets_batch)` **Added**
* `gusto.webhooks.create_subscription()`: 
  * `request.subscription_types[]` **Changed**
    - `enum(time_off_request)` **Added**
    - `enum(time_sheets_batch)` **Added**
  * `response.subscription_types[]` **Changed**
    - `enum(time_off_request)` **Added**
    - `enum(time_sheets_batch)` **Added**
* `gusto.webhooks.get_subscription()`: `response.subscription_types[]` **Changed**
    - `enum(time_off_request)` **Added**
    - `enum(time_sheets_batch)` **Added**
* `gusto.webhooks.update_subscription()`: 
  * `request.subscription_types[]` **Changed**
    - `enum(time_off_request)` **Added**
    - `enum(time_sheets_batch)` **Added**
  * `response.subscription_types[]` **Changed**
    - `enum(time_off_request)` **Added**
    - `enum(time_sheets_batch)` **Added**
* `gusto.webhooks.verify()`: `response.subscription_types[]` **Changed**
    - `enum(time_off_request)` **Added**
    - `enum(time_sheets_batch)` **Added**
