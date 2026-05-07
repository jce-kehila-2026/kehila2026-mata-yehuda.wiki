## Risk Table

| #  | Description / Impact                                   | Prob (%) | Impact (L, M, H, VH) | Risk Code | Mitigation Plan / Contingency Plan                                | Status (to be checked periodically) |
|----|------------------------------------------------------|----------|----------------------|-----------|----------------------------------------------------------------|------------------------------------|
<html>
<body>
<!--StartFragment-->
  | Description / Impact | Prob (%) | Impact | Risk Code | Mitigation Plan / Contingency Plan | Status
-- | -- | -- | -- | -- | -- | --
1 | Activities may not appear correctly in the monthly calendar | 30 | Medium | R1 | Test calendar rendering with different dates and activity types | Open
2 | Users may register for activities that are already full | 40 | High | R2 | Add capacity validation before confirming registration | Open
3 | Payment process may fail when using Credit Card / PayPal / Bit | 35 | High | R3 | Use sandbox testing and display retry/error messages | Open
4 | Cash payments may not be updated correctly by staff members | 25 | Medium | R4 | Add manual payment confirmation and validation checks | Open
5 | Users may accidentally cancel their registration | 20 | Medium | R5 | Add confirmation message before cancellation | Open
6 | Unauthorized users may try to access the staff panel | 30 | High | R6 | Implement secure staff login and session validation | Open
7 | Incorrect statistics may be displayed due to invalid data filtering | 25 | Medium | R7 | Validate filters and test statistics calculations with sample data | Open
8 | Staff members may accidentally delete or modify activities incorrectly | 30 | High | R8 | Add confirmation dialogs and activity edit logs | Open
9 | Notifications may not reach users بسبب API/service issue | 25 | Medium | R9 | Add retry mechanism and manual resend option | Open
10 | Attendance records may not save correctly | 20 | Medium | R10 | Validate attendance updates before saving to the database | Open

<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment-->
  | Description / Impact | Prob (%) | Impact | Risk Code | Mitigation Plan / Contingency Plan | Status
-- | -- | -- | -- | -- | -- | --
1 | Activities may not appear correctly in the monthly calendar | 30 | Medium | R1 | Test calendar rendering with different dates and activity types | Open
2 | Users may register for activities that are already full | 40 | High | R2 | Add capacity validation before confirming registration | Open
3 | Payment process may fail when using Credit Card / PayPal / Bit | 35 | High | R3 | Use sandbox testing and display retry/error messages | Open
4 | Cash payments may not be updated correctly by staff members | 25 | Medium | R4 | Add manual payment confirmation and validation checks | Open
5 | Users may accidentally cancel their registration | 20 | Medium | R5 | Add confirmation message before cancellation | Open
6 | Unauthorized users may try to access the staff panel | 30 | High | R6 | Implement secure staff login and session validation | Open
7 | Incorrect statistics may be displayed due to invalid data filtering | 25 | Medium | R7 | Validate filters and test statistics calculations with sample data | Open
8 | Staff members may accidentally delete or modify activities incorrectly | 30 | High | R8 | Add confirmation dialogs and activity edit logs | Open
9 | Notifications may not reach users بسبب API/service issue | 25 | Medium | R9 | Add retry mechanism and manual resend option | Open
10 | Attendance records may not save correctly | 20 | Medium | R10 | Validate attendance updates before saving to the database | Open

<!--EndFragment-->
</body>
</html>
## Monitoring & Review

- **Weekly** review of high-risk items  
- **Monthly** review of medium-risk items  
- **Immediate** review upon incident occurrence



