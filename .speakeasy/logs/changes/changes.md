## Python SDK Changes:
* `gusto_app_integration.employees.get_by_id()`: `response` **Changed** (Breaking ⚠️)
    - `additional_properties` **Added**
    - `all_home_addresses` **Added**
    - `company_name` **Added**
    - `current_home_address` **Added**
    - `jobs[].compensations[].title` **Changed** (Breaking ⚠️)
    - `jobs[].current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `jobs[].location.warnings` **Added**
    - `jobs[].treasury_tipped_occupation_codes` **Added**
* `gusto_app_integration.contractor_payments.get_by_id()`:  `response.contractor_uuid` **Changed** (Breaking ⚠️)
* `gusto_app_integration.contractor_payments.get()`: `response` **Changed** (Breaking ⚠️)
    - `union(Contractor-Payment-Summary).contractor_payments[].payments[].contractor_uuid` **Changed** (Breaking ⚠️)
    - `union(Contractor-Payment-Summary-By-Dates).contractor_payments[].contractor_uuid` **Changed** (Breaking ⚠️)
* `gusto_app_integration.payrolls.prepare()`: `response` **Changed** (Breaking ⚠️)
    - `employee_compensations[].custom_withholdings` **Added**
    - `employee_compensations[].fixed_compensations[].breakdowns` **Added**
    - `employee_compensations[].hourly_compensations[].breakdowns` **Added**
    - `employee_compensations[].paid_time_off[].approved_request_hours` **Added**
    - `pay_period.end_date` **Changed** (Breaking ⚠️)
    - `pay_period.start_date` **Changed** (Breaking ⚠️)
    - `workweeks` **Added**
* `gusto_app_integration.payrolls.update()`: 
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
  *  `error.status[409]` **Added**
* `gusto_app_integration.payrolls.get()`: `response` **Changed** (Breaking ⚠️)
    - `employee_compensations[].custom_withholdings` **Added**
    - `employee_compensations[].fixed_compensations[].breakdowns` **Added**
    - `employee_compensations[].hourly_compensations[].breakdowns` **Added**
    - `employee_compensations[].paid_time_off[].approved_request_hours` **Added**
    - `employee_compensations[].pay_adjustments` **Added**
    - `pay_period.end_date` **Changed** (Breaking ⚠️)
    - `pay_period.start_date` **Changed** (Breaking ⚠️)
* `gusto_app_integration.payrolls.get_for_company()`: `response.[].pay_period` **Changed** (Breaking ⚠️)
    - `end_date` **Changed** (Breaking ⚠️)
    - `start_date` **Changed** (Breaking ⚠️)
* `gusto_app_integration.webhooks.verify()`: `response.subscription_types[]` **Changed** (Breaking ⚠️)
    - `enum(time_off_request)` **Added** (Breaking ⚠️)
    - `enum(time_sheets_batch)` **Added** (Breaking ⚠️)
* `gusto_app_integration.webhooks.update_subscription()`: 
  * `request.subscription_types[]` **Changed**
    - `enum(time_off_request)` **Added**
    - `enum(time_sheets_batch)` **Added**
  * `response.subscription_types[]` **Changed** (Breaking ⚠️)
    - `enum(time_off_request)` **Added** (Breaking ⚠️)
    - `enum(time_sheets_batch)` **Added** (Breaking ⚠️)
* `gusto_app_integration.webhooks.get_subscription()`: `response.subscription_types[]` **Changed** (Breaking ⚠️)
    - `enum(time_off_request)` **Added** (Breaking ⚠️)
    - `enum(time_sheets_batch)` **Added** (Breaking ⚠️)
* `gusto_app_integration.webhooks.create()`: 
  * `request.subscription_types[]` **Changed**
    - `enum(time_off_request)` **Added**
    - `enum(time_sheets_batch)` **Added**
  * `response.subscription_types[]` **Changed** (Breaking ⚠️)
    - `enum(time_off_request)` **Added** (Breaking ⚠️)
    - `enum(time_sheets_batch)` **Added** (Breaking ⚠️)
* `gusto_app_integration.webhooks.list_subscriptions()`: `response.[].subscription_types[]` **Changed** (Breaking ⚠️)
    - `enum(time_off_request)` **Added** (Breaking ⚠️)
    - `enum(time_sheets_batch)` **Added** (Breaking ⚠️)
* `gusto_app_integration.jobs.create_compensation()`:  `response.title` **Changed** (Breaking ⚠️)
* `gusto_app_integration.jobs_and_compensations.update_compensation()`:  `response.title` **Changed** (Breaking ⚠️)
* `gusto_app_integration.jobs_and_compensations.get_compensation()`:  `response.title` **Changed** (Breaking ⚠️)
* `gusto_app_integration.jobs_and_compensations.get_compensations_for_job()`:  `response.[].title` **Changed** (Breaking ⚠️)
* `gusto_app_integration.pay_schedules.list()`: `response.[]` **Changed** (Breaking ⚠️)
    - `auto_payroll_enablement_blockers` **Removed** (Breaking ⚠️)
    - `auto_payroll` **Removed** (Breaking ⚠️)
    - `day_1` **Deprecated**
    - `day_2` **Deprecated**
    - `workweek_start_day` **Added**
* `gusto_app_integration.employees.update()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto_app_integration.employees.get()`: 
  *  `request.flsa_status` **Added**
  * `response.[]` **Changed** (Breaking ⚠️)
    - `company_name` **Added**
    - `jobs[].compensations[].title` **Changed** (Breaking ⚠️)
    - `jobs[].current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `jobs[].location.warnings` **Added**
    - `jobs[].treasury_tipped_occupation_codes` **Added**
* `gusto_app_integration.employees.create()`: `response.jobs[]` **Changed** (Breaking ⚠️)
    - `compensations[].title` **Changed** (Breaking ⚠️)
    - `current_compensation_uuid` **Changed** (Breaking ⚠️)
    - `location.warnings` **Added**
    - `treasury_tipped_occupation_codes` **Added**
* `gusto_app_integration.employee_addresses.get()`:  `response.warnings` **Added**
* `gusto_app_integration.contractors.get_by_id()`: `response` **Changed**
    - `additional_properties` **Added**
    - `company_name` **Added**
    - `work_email` **Added**
* `gusto_app_integration.employee_addresses.list_home_addresses()`:  `response.[].warnings` **Added**
* `gusto_app_integration.employee_addresses.create()`:  `response.warnings` **Added**
* `gusto_app_integration.jobs_and_compensations.get()`: **Added**
* `gusto_app_integration.employee_addresses.update()`:  `response.warnings` **Added**
* `gusto_app_integration.locations.update()`:  `response.warnings` **Added**
* `gusto_app_integration.locations.get()`:  `response.warnings` **Added**
* `gusto_app_integration.locations.create()`:  `response.warnings` **Added**
* `gusto_app_integration.company_locations.list()`:  `response.[].warnings` **Added**
* `gusto_app_integration.earning_types.get()`: `response.default[]` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
* `gusto_app_integration.earning_types.create()`: 
  * `request` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
  * `response` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
* `gusto_app_integration.earning_types.update()`: 
  * `request` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
  * `response` **Changed**
    - `category` **Added**
    - `included_in_overtime_pay` **Added**
* `gusto_app_integration.contractors.get()`: `response.[]` **Changed**
    - `additional_properties` **Added**
    - `company_name` **Added**
    - `work_email` **Added**
* `gusto_app_integration.contractors.create()`: 
  *  `request.work_email` **Added**
  *  `response.work_email` **Added**
* `gusto_app_integration.pay_schedules.get()`: `response` **Changed**
    - `day_1` **Deprecated**
    - `day_2` **Deprecated**
    - `first_pay_period_end_day` **Added**
    - `first_pay_period_pay_day` **Added**
    - `second_pay_period_end_day` **Added**
    - `second_pay_period_pay_day` **Added**
    - `workweek_start_day` **Added**
* `gusto_app_integration.contractors.update()`: 
  *  `request.work_email` **Added**
  *  `response.work_email` **Added**
* `gusto_app_integration.companies.provision()`:  `request.x_gusto_api_version` **Changed**
* `gusto_app_integration.introspection.revoke()`:  `request.x_gusto_api_version` **Changed**
* `gusto_app_integration.reports.post_v1_companies_company_id_reports_employees_annual_fica_wage()`: **Removed** (Breaking ⚠️)
* `gusto_app_integration.contractors.get_v1_companies_company_id_contractors_payment_details()`: **Removed** (Breaking ⚠️)
* `gusto_app_integration.payrolls.get_v1_companies_payroll_blockers_company_uuid()`: **Added**
* `gusto_app_integration.time_tracking.get_time_tracking_time_sheets_batches_time_sheets_batch_uuid()`: **Added**
* `gusto_app_integration.time_tracking.post_companies_company_uuid_time_tracking_time_sheets_batches()`: **Added**
* `gusto_app_integration.jobs.create()`: **Added**
* `gusto_app_integration.jobs_and_compensations.get_jobs()`: **Added**
* `gusto_app_integration.time_off_policies.put_v1_time_off_policies_time_off_policy_uuid_add_employees()`:  `error.status[409]` **Added**
* `gusto_app_integration.jobs_and_compensations.delete()`: **Added**
* `gusto_app_integration.jobs_and_compensations.update_job()`: **Added**
