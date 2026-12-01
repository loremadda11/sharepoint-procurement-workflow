# Illustrative approval logic

[Back to README](../README.md)

This is newly written, platform-neutral pseudocode. It is not the original Power Automate definition, not executable, and not a production-ready authorization implementation.

```text
on_approve(selected_document, authenticated_trigger_context):
    caller = identify_initiating_user(authenticated_trigger_context)
    document = read_document(selected_document)
    configuration = read_unique_active_project_configuration(document)
    register = read_restricted_approval_register(document)

    require approved_scope(document)
    require valid_configuration(configuration)
    require protected_and_consistent(register)
    require caller_is_in_expected_project_group(caller, configuration)
    require displayed_status_matches_register(document, register)

    if register.phase == AWAITING_BUYER:
        require caller in configuration.buyers
        require document_and_configuration_still_match_snapshot()
        record_buyer_approval(register, caller)
        update_buyer_indicator(document)
        notify(configuration.project_manager)

    else if register.phase == AWAITING_PM:
        require caller == configuration.project_manager
        require validated_buyer_record(register)
        require document_and_configuration_still_match_snapshot()
        record_pm_approval(register, caller)
        update_pm_indicator(document)
        notify(configuration.contracts_team)

    else:
        reject("No permitted approval transition")
```

The pseudocode describes the intended checks, not a guarantee of transactional behavior. Production must separately address atomicity, concurrency, notification retries, immutable document-revision binding and trusted runtime identity resolution. Missing or inconsistent data should fail closed rather than grant access or approve a document.
