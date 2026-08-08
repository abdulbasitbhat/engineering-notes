## RBAC and Setting System

```md
tags: [security, access-control, settings, design]
date: 2026-May-05 - 2026-June-31
title: RBAC System complete design from scratch
```

## Context
Role based access control is the next step after authentication mechanism. If an application has multiple users inside an environment eg tenant environment and needs access-controls for each user an RBAC system is needed.
Access rights can be assigned at three level. System, Roles, Users. Once a user logs in his permissions/functional-rights/settings can be checked as
If he permissions/functional-rights/settings assigned at User level, no need to check what permissions/functional-rights/settings he gets based on the Role he is assigned to or permissions/functional-rights/settings based on what System has.
So the heirarchy of override is User overrides Role overrides System.

Access Rights: (CRUD Rights)  
Delete: 4, Update: 3, Create: 2, Read: 1, None: 0  
If one has a higher CRUD right, all below will be too. Delete means all accesses.

Functional Rights:  
Yes/No  
General Admin  
Product Admin  
manage-users  
can-change-something etc.

Settings:  
Defaults (Default Country, Currency (Prepopulating)  
Base Settings (Base Currency)  
Preferences (Middle name in forms)

All follow almost similar table structure
settings, owner_settings
permissions, owner_permissions
functional-rights, owner_functionalrights

```
settings
ID, SortOrder, SettingName, Label, Description, System, Role, User, Hidden, InputType, ListSource, ListSourceId
1,1,default-country,Default Country,"Default County for forms", True, True, True, False, SingleSelectionDropdown, Country.Value, null
2,1,default-currency,Default Currency,"Default Currency for forms", True, True, True, False, SingleSelectionDropdown, Currency.Value, null
3,2,default-industry,Default Industry,"Default Industry for forms", True, True, False, False, SingleSelectionDropdown, CustomList.Value, 12

owner_settings
owner_id, owner_type, settings_id, settings_value
0, System, 1, afg                                                (system has default-country afg)
2, Role, 1, gb                                                    (Role 2 has default-country gb   overrides System)
77, User, 1, in                                                   (User 77 has default-country in   overrides System, Role if he had Role 2)
2, Role, 2, gbp
77, User, 3, manufacturing  (Wrong - setting not assignable for user)
3, Role, 3, manufacturing

OwnerType + ID means the setting value is set against

permissions
ID, SortOrder, Name, scope, Label, Description
1, 1, Company, Own, Company Own, "Manage CRUD for Owned Company Assets"
2, 1, Company, All, Company All, "Manage CRUD for Owned Company Assets and not owner as well"
3, 1, Contact, Own, Contact Own, "Manage CRUD for Owned Contact Assets"
4, 1, Contact, All, Contact All, "Manage CRUD for Owned Contact Assets and not owner as well"

owner_permissions
owner_id, owner_type, permission_id, permission_value
0, System, 1, 1                                              (at system level company-own assets are readable)
2, Role, 1, 4                                                   (Role 2 has company-own delete access   overrides System)
77, User, 1, 3                                                  (User 77 has company-own update   overrides System, Role if he had Role 2)
2, Role, 2, 1                                                   (Role 2 has contact-own read access   overrides System)
77, User, 2, 1                                                  (User 77 has contact-own read access   overrides System and Roles assigned to him)
3, Role, 2, 1                                                    (Role 3 has contact-own read access   overrides System)


functional-rights
ID, SortOrder, Name, Label, Description
1, 1, general-admin, General Admin, "Bypasses all functional rights. A tenant env will always have one, last one is not deletable"
2, 1, product-admin, Product Admin, "Can access products panel"
3, 1, manage-users, Product Admin, "Can access users panel"
4, 1, can-make-quote-active, Can activate Quote, "Can see activate button on quote screen and backend allows it"

owner_functionalrights
owner_id, owner_type, functionalRight_id, functional_value                                            
2, Role, 1, 1         (Role 1 has all access to everything, if only one member has this role, the member as well as role is not deletable, unless tenant env has any other somerwhere maybe at user level)                                        
77, User, 1, 0        (User 77 does not have general-admin access even if he belonged to Role 2)                                         
2, Role, 2, 1                                                 
77, User, 3, 1                                                 
3, Role, 4, 1                                                   
```
## FrontEnd  
Based on logged in user get all his functional-rights/permissions and user react context to hyderate it in app. Use ReactQuery to keep this in sync. Stale time 1 min. Also the error handler if her receives 403, this react query must invalidate.

## Backend  
User dotnet attributes on top of API controller. The attributes acts as filter and user same permissions/fr resolution service as front end user. This service is scoped HTTP req level, so we cache this function output.
This filter gates the API pretty well for FR but for permissions its coarse. Permissions need ownership checks, which need to be done at service layer of Company/Contact service. The permissions/functional-rights services aready expose enough functions for owner ship checks, filter rresposne and hide logic, cross reference logic, cascade loguc.
The services expose atomic functions to do this and for achieving all the permission flows (Cascade, cress reference, hide etc) we need to apply those atomic (single purpose) functions in service. All these create a pattern. Document them in a flow diagram (swimplane) and keep it as a reference for other assets(like if products becomes eligible to be guarded by permissions rather than functional-rights)


## Options
what else I considered, why not

## Decision
what I picked, why

## Tradeoffs
what I gave up, what I'd revisit

## Pattern
generic version, reusable, no real names/data

## Related
links to other notes


## Tags

`#pattern` `#decision` `#bug` `#concept` `#mistake`
`#stack:react` `#stack:dotnet` `#stack:java`

## Review

Every couple weeks, go back through recent work, pull out what's worth keeping. Rewrite from memory, don't dump.
