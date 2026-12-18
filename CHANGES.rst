:orphan:

Changes
=======

2.9.42 (unreleased)
-------------------

- Nothing changed yet.


2.9.41 (2026-12-18)
-------------------

- Products.urban 2.9.37 (2026-12-18)

    Bug fixes:

    - Fix INoticeSettings url registry
      [jchandelle] (URB-3940)
    - Add `urban.events` and `urban.schedule` as profile dependencies
      [daggelpop] (URB-3942)


2.9.40 (2026-12-17)
-------------------

- Products.urban 2.9.36 (2026-12-17)

    New features:

    - Add view utils to fix delib link
      [jchandelle] (SUP-58063)
    - Implement `PPEIE_DESIGNATION_COMMUNES`
      [daggelpop] (URB-3670)
    - Restrict `generateSingletonDocument` to `IUrbanEventOpinionRequest`
      [jchandelle] (URB-3812)
    - Add IAppealAcknowledgmentEvent, IAppealAnalysisEvent and IAppealDecisionEvent event type marker interfaces related to the appeal procedure
      [WBoudabous] (URB-3874)

    Bug fixes:

    - Fix decisions vocabulary mapping values
      [WBoudabous] (SUP-57588)
    - Fix BadRequest during NOTICe import when a notification contains several documents with the same filename
      [WBoudabous] (SUP-58299)
    - Fix markLicencesCreatedViaNotice: only check licences with NOTICE events created after `NOTICE_START_DATE`, skip already marked licences and move it to `notice/utils.py`
      [WBoudabous] (URB-3595)
    - Fix KeyError on references during NOTICe import
      Uncheck hasEnvironmentImpactStudy in Article 65
      Show bound_licences in Article 65
      Hide explosive_possession_reference in Article 65
      Set no validity delay when importing Env from NOTICE
      [daggelpop] (URB-3779)
    - Add reference FT to Misc Demand Environment
      [daggelpop] (URB-3780)
    - Fix task due date computation crash when a delay field still has its default value, e.g. on licences created by NOTICe
      [WBoudabous] (URB-3862)
    - Fix encoding and zpretty tag error
      [jchandelle] (URB-3923)

- plonetheme.imioapps 2.71 (2026-12-15)

    - URB-3780: Add icons for Article 65 and Misc Demand Environment
      [daggelpop]

- plonetheme.imioapps 2.70 (2026-11-26)

    - Renamed `concatenate-annexes-batch-action` button icon style to
      `export-pdf-batch-action` as the batch action was renamed in `imio.annex`.
      [gbastien]

- plonetheme.imioapps 2.69 (2026-11-19)

    - Highlight with a light yellow background the label (`label.horizontal`)
      of a field targeted by an anchor (`#form-widgets-x` or `#formfield-form-widgets-x`).
      [gbastien]

- plonetheme.imioapps 2.68 (2026-11-17)

    - `plonemeetingskin`: do not add the `backTo` icon to the `backTo_validated_from_waiting_advices`
      WF action button as it is actually validating the item.
      [gbastien]

- plonetheme.imioapps 2.67 (2026-11-16)

    - Use same icon as `download-annexes-batch-action` for the
      `download-elements-annexes-batch-action` (download annexes of selected elements
      as a Zip file from a dashboard).
      [gbastien]
    - Moved the `imio.annex` orderable checkbox widget (`orderable_checkbox_widget`)
      CSS from `Products.PloneMeeting` and added odd/even background colors to
      the options.
      [gbastien]

- plonetheme.imioapps 2.66 (2026-08-24)

    - Color state of esign session in `orange` when `errored` or `refused` and
      in `grey` when `finalized`.
      [gbastien]

- plonetheme.imioapps 2.65 (2026-06-18)

    - PARAF-476: added styles for `span.signer-not-signed`, `span.signer-signed`
      and `span.signer-refused`.
      [gbastien]

- plonetheme.imioapps 2.64 (2026-05-29)

    - PARAF-445: Add style for the 'draft_full' state.
      [sgeulette]
    - Use help cursor for `question-circle icon` in  `@@parapheo` quick look column.
      [gbastien]

- urban.events 1.0.6 (2026-12-17)

    New features:

    - Import Misc Demand Environment events
      [daggelpop] (URB-3670)
    - Add ordering for event configs for Article 65
      [daggelpop] (URB-3779)
    - Add function to fix description null value in JSON
      [jchandelle] (URB-3805)
    - Add here/mayAddTransferOfLicenceEvent TAL condition on cession event configs
      and add the missing codt_uniquelicence event configs in the Liege profile
      [WBoudabous] (URB-3826)
    - Refactor event config import in upgrade steps into a shared install_event_configs method
      Add appeal event configs (depot, accuse de reception, affichage, analyse, avis de la CAR, renonciation) for all CODT and environmental licences, and set the decision of appeal marker on recourse decision events
      [WBoudabous] (URB-3874)

    Bug fixes:

    - Replace null description in event configs
      [daggelpop] (URB-3767)
    - Change `description` value to empty string
      Fix event import function
      [jchandelle] (URB-3805)
    - Translate the abandon register modification event config title
      [WBoudabous] (URB-3914)

- urban.schedule 1.0.5 (2026-12-17)

    Bug fixes:

    - Add creation conditions to the transfer in progress and provision of security in progress tasks so they are only created when the related event exists.
      [WBoudabous] (URB-3876)

- Add `Products.PloneHotfix20261215`
  [mpeeters]


2.9.39 (2026-11-27)
-------------------

- Products.urban 2.9.35 (2026-11-27)

    New features:

    - Check transfer of licence on ACTE_CESSION_COMMUNE NOTICe notification
      [WBoudabous] (URB-3826)

    Bug fixes:

    - Skip cron import if NOTICe isn't set up
      [daggelpop] (URB-3702)


2.9.38 (2026-11-27)
-------------------

- Fix broken tag 2.9.37
  [mpeeters]


2.9.37 (2026-11-26)
-------------------

- Products.urban 2.9.34 (2026-11-26)

    New features:

    - Add cron4plone instruction for notice import
      Switch NOTICe API default URL to production
      [daggelpop] (URB-3702)
    - Import buttons for GESPER forms
      [daggelpop] (URB-3722)
    - Add upgrade step to unhide CODT_UniqueBorderingLicences folder
      [jchandelle] (URB-3781)
    - Add basic auth to NOTICe API requests
      [daggelpop] (URB-3814)

    Bug fixes:

    - Add upgrade step to reindex getDecisionDate on existing licences
      [WBoudabous] (SUP-52501)
    - Set digital deposit type on the deposit event of licences created from NOTICe.
      [WBoudabous] (URB-3445)

- urban.events 1.0.5 (2026-11-26)

    New features:

    - Fix empty RichText description on imported event configs and add an upgrade step to fix existing ones
      [WBoudabous] (URB-3568)
    - Add the modification registry decision event config for unique, unique bordering and environmental (class 1 and 2) licences, used by the DECISION_REGISTRE_COMMUNE notice notification
      [WBoudabous] (URB-3674)
    - Add abandon register modification event config
      [WBoudabous] (URB-3676)
    - Add the provision of security event config for unique, unique bordering and environmental (class 1 and 2) licences
      [WBoudabous] (URB-3678)
    - Add event configs for Article 65
      [daggelpop] (URB-3779)

- urban.schedule 1.0.4 (2026-11-26)

    New features:

    - Add start and end conditions for the provision of security task.
      [WBoudabous] (URB-3678)


2.9.36 (2026-11-13)
-------------------

- imio.pm.wsclient 2.0.8 (2026-11-13)

    - URB-3817: Fix upgrade step
      [jchandelle]


2.9.35 (2026-11-11)
-------------------

- Add `Products.PloneHotfix20261110`
  [mpeeters]

- Products.urban 2.9.33 (2026-11-11)

    New features:

    - Put a default value for `claimType` for claimant when copy from recipient
      [jchandelle] (SUP-56440)
    - Add referenceIaDocs and urlIaDocs fields to the event configuration
      [WBoudabous] (URB-3242)
    - Implement `PM_ENVOI_RS_HD_COMMUNE`
      [daggelpop] (URB-3312)
    - Add dematerialized encoding warning on NOTICE folder
      [WBoudabous] (URB-3595)
    - Handle NOTICE DECISION_REGISTRE_COMMUNE notifications and add the IModificationRegistryDecisionEvent marker for the matching event
      [WBoudabous] (URB-3674)
    - Handle NOTIFICATION_ABANDON_COMMUNE Notification
      [WBoudabous] (URB-3676)
    - Implement ACTE_CONSTITUTION_SURETE_COMMUNE NOTICe notification and add provision of security and release of security event markers
      [WBoudabous] (URB-3678)
    - Add validation on opinion NOTICe forms
      [daggelpop] (URB-3776)
    - Add licence type Article65
      [daggelpop] (URB-3779)
    - Map NOTICE proposed decision codes to existing external decision terms on imported summary report events
      [WBoudabous] (URB-3796)
    - Send asynchronously successful NOTICe import emails
      [daggelpop] (URB-3804)

    Bug fixes:

    - Fix decisionDate filter: ensure getDecisionDate indexer always returns a DateTime (including PloneMeeting data).
      [WBoudabous] (SUP-52501)
    - Use reception date for incoming notice event dates
      [daggelpop] (URB-3660)
    - Fix variable definition
      [daggelpop] (URB-3804)

2.9.34 (2026-10-17)
-------------------

- Products.urban 2.9.32 (2026-10-16)

    New features:

    - Add new marker interface for event
      [jchandelle] (SUP-56325)
    - Implement notifications `ARRET_PLAN_MODIF_COMMUNE`, `ARRET_PLAN_MODIF_COMMUNE_MANUELLE`
      [daggelpop] (URB-3550)
    - Add handling of ABANDON_COMMUNE_MANUELLE, PM_ABANDON_COMMUNE_EP, and PM_ABANDON_COMMUNE_EP_FTFD notification.
      [WBoudabous] (URB-3568)
    - Implement ACTE_CESSION_COMMUNE NOTICe notification and add cession type vocabulary
      [WBoudabous] (URB-3636)
    - Handle PM_EP_COURRIER_COMMUNE notification
      [WBoudabous] (URB-3640)
    - Add due date to imported summary report events
      [daggelpop] (URB-3659)
    - Add event marker interfaces for the special conditions revision events (deposit, project, decision), tacit refusal, information, abandon and cession events
      [WBoudabous] (URB-3669)
    - Add a random sleep to cron-based NOTICe listing calls
      [daggelpop] (URB-3769)

    Bug fixes:

    - Fix interface for walloonregion_decision_date starting date for task
      [jchandelle] (SUP-45885)
    - Fix list 220 to support unicode characters.
      [WBoudabous] (SUP-46077)
    - Add prefix to urban configs forms
      [jchandelle] (SUP-56733)
    - Set `urbanConfigId` property for PUL
      [daggelpop] (URB-3735)
    - Close incoming notice events regardless of their workflow
      [WBoudabous] (URB-3777)
    - Forcing send mail rules title in form modal title
      [jchandelle] (URB-3787)
    - Fix automatic owner encoding for housing
      [WBoudabous] (URBBDC-3374)

- urban.events 1.0.4 (2026-10-17)

    New features:

    - Add the Prise de connaissance de la cession event config for unique and environmental (class 1 and 2) licences
      [WBoudabous] (URB-3636)
    - Add special conditions revision events (deposit, project, decision), tacit refusal, information, abandon and cession events
      [wboudabous] (URB-3669)

- urban.schedule 1.0.3 (2026-10-17)

    New features:

    - Add start and end conditions for the cession task.
      [WBoudabous] (URB-3636)


2.9.33 (2026-09-06)
-------------------

- URB-3652: Add `host` parameter to clock-server
  [mpeeters]


2.9.32 (2026-09-03)
-------------------

- Products.urban 2.9.31 (2026-09-03)

    New features:

    - Add a configurable subject (objet) to licences, backfilled for existing Housing licences, for future use in notary letters and divisions
      [WBoudabous] (URBBDC-3225)

    Bug fixes:

    - Remove extra scheme from parent url variable interpolation
      [daggelpop] (URB-3652)


2.9.31 (2026-09-02)
-------------------

- Products.urban 2.9.30 (2026-09-02)

    New features:

    - Implement notifications ABANDON_COMMUNE, PM_ABANDON_COMMUNE and PM_ABANDON_COMMUNE_FTFD
      [WBoudabous] (URB-3567)
    - Add 3rd observation state to Housing workflow
      [WBoudabous] (URBBDC-3278)


2.9.30 (2026-08-22)
-------------------

- Products.urban 2.9.29 (2026-08-21)

    New features:

    - Add upgrade step to hide `CODT_UniqueBorderingLicences` folder
      [jchandelle] (SUP-52184)

    Bug fixes:

    - Avoid double import of NOTICe notification
      [daggelpop] (URB-3711)
    - Reorder actions in NOTICe forms: send documents first, then send the response
      [daggelpop] (URB-3730)


2.9.29 (2026-08-12)
-------------------

- Products.urban 2.9.28 (2026-08-12)

    Bug fixes:

    - Clarify translations for NOTICE response buttons
      [daggelpop] (URB-3658)
    - Fix decision display form
      [daggelpop] (URB-3720)

- urban.events 1.0.3 (2026-08-12)

    New features:

    - Import event config for free notification
      [daggelpop] (URB-3561)


2.9.28 (2026-07-24)
-------------------

- Products.urban 2.9.27 (2026-07-24)

    New features:

    - Implement reception of NOTICE free notification
      [daggelpop] (URB-3561)
    - Store and index `referenceFT_PM`, coming from TWICE
      [daggelpop] (URB-3703)

    Bug fixes:

    - Fix an issue with unicode in upgrade step title
      [mpeeters] (URB-3445)
    - Fill missing keys for specific code mapping
      [daggelpop] (URB-3703)

    Internal:

    - Fix a missing upgrade step number
      [mpeeters] (URB-3470)
    - Add missing logging during upgrade step
      [mpeeters] (URB-3528)


2.9.27 (2026-07-15)
-------------------

- Products.urban 2.9.26 (2026-07-15)

    Internal:

    - Increase metadata version to last upgrade step (2916 -> 2918)
      [daggelpop] (URB-3650)


2.9.26 (2026-07-14)
-------------------

- Products.urban 2.9.25 (2026-07-14)

    New features:

    - Add NOTICE form error handling
      [daggelpop]
      Add mailing content rule for NOTICE form errors
      [daggelpop] (URB-3650)

    Bug fixes:

    - Handle an empty list of NOTICe notifications
      [daggelpop] (URB-3704)
    - Handle parentheses in street searches
      [daggelpop] (URB-3709)


2.9.25 (2026-07-13)
-------------------

- Products.urban 2.9.24 (2026-07-13)

    New features:

    - Handle PM_RS_PAS_ENVOYE_SFD and PM_ENVOI_RS_HD_SFD_COMMUNE notification
      [WBoudabous] (URB-3313)
    - Handle PM_RS_PAS_ENVOYE notification
      [WBoudabous] (URB-3314)
    - Add upgrade step to check existing vocabulary terms, create missing ones and add required mappings
      [WBoudabous] (URB-3528)
    - Add a marker for the free notification event type
      [WBoudabous] (URB-3594)
    - Handle PM_NOTIF_IRRECEVABLE_COMMUNE notification
      [WBoudabous] (URB-3639)
    - Handle PM_PROROGATION_COURRIER_COMMUNE notification
      [WBoudabous] (URB-3641)
    - Handle PM_ENVOI_DECISION_FT_COURRIER_COMMUNE  PM_RS_DECISION_COMMUNE and PM_REFUS_TACITE_COMMUNE notifications
      [WBoudabous] (URB-3642)
    - Add college opinion code to GESPER EP & AP final responses
      [daggelpop]
      Validate the presence of a college opinion code in GESPER EP & AP final forms
      [daggelpop]
      Validate the presence of a college decision code in ARNE decision form
      [daggelpop] (URB-3657)

    Bug fixes:

    - Add missing translation for urban_bound_roaddecrees
      [WBoudabous] (SUP-53078)
    - Add  missing translation of warning_add_a_proprietary
      [WBoudabous] (URB-2540)
    - Avoid handling the same incoming NOTICE notification twice
      Hide NOTICE response forms from events with a final notification
      [daggelpop] (URB-3683)
    - Handle irregular parcel data from NOTICe
      [daggelpop] (URB-3705)


2.9.24 (2026-06-10)
-------------------

- Products.urban 2.9.23 (2026-06-10)

    Bug fixes:

    - Add getLastMissingPartTransmitToSPW method to fix broken merge fields in Avis préalable du Collège template
      [Wiemboudabous] (SUP-53434)
    - Revert "SUP-53131: Change widget for prevent reset value when editing (#562)"
      [jchandelle] (SUP-53692)
    - Add missing configuration values for transfer to DPA forms
      [daggelpop] (URB-3562)
    - Fix missing result in TLPE response
      [daggelpop] (URB-3645)
    - Handle empty XML rubrics
      [daggelpop] (URB-3646)
    - Fix ARNE response types
      [daggelpop] (URB-3647)


2.9.23 (2026-06-02)
-------------------

- Products.urban 2.9.22 (2026-06-02)

    Bug fixes:

    - Add external method to fix changesDescription field in parceling
      [jchandelle] (SUP-46704)
    - Fix `getInquiryRadius` method to retrieve correct radius
      [jchandelle] (SUP-51548)
    - Fix `getDecisionDate` indexer because of webservice change
      [jchandelle] (SUP-52184)
    - Change widget for prevent reset value when editing
      [jchandelle] (SUP-53131)
    - Fix typos in NOTICE translations
      [daggelpop] (URB-3303)


2.9.22 (2026-05-31)
-------------------

- Products.urban 2.9.21 (2026-05-31)

    New features:

    - Handle `NOTIF_COMPLETUDE1_NON_RECEVABLE_COMMUNE` as inadmissible
      [ndemonte] (URB-3304)
    - Add specific code mapping for 2 types
      [ndemonte] (URB-3448)
    - Add utils class to manage content rules
      Handle context wrappers in Parent Licence Type rule condition
      Set up NOTICE mailing content rules
      [ndemonte] (URB-3480)
    - Handle `TRANSFERT_DOSSIER_PM` notification
      [ndemonte] (URB-3562)
    - Handle `TRANSFERT_DOSSIER_DRC` notification
      [ndemonte] (URB-3581)
    - Search for NOTICE adresses by street name only, as a fallback
      [ndemonte] (URB-3611)
    - Use custom exceptions for common NOTICe errors
      [ndemonte] (URB-3623)


2.9.21 (2026-05-22)
-------------------

- plonetheme.imioapps 2.63 (2026-04-18)

    - SUP-51607: Add the event icon for every event types
      [mpeeters]
    - SUP-51123 Change state color for authorized and refused
      [jchandelle]

- plonetheme.imioapps 2.62 (2026-04-14)

    - `plonemeetingskin`: styles for insert barcode batch action button.
      [gbastien]

- plonetheme.imioapps 2.61 (2026-03-27)

    - Style `imio.esign` sessions table and highlight `draft` session.
      [gbastien]

- plonetheme.imioapps 2.60 (2026-03-24)

    - Applied odd/even on files displayed in collapsible of the sessions view.
      [gbastien]

- plonetheme.imioapps 2.59 (2026-03-16)

    - Style for eseal column (imio.esign).
      [sgeulette]
    - Added styles for collapsible viewlet (odd/even when several sessions).
      [gbastien]

- plonetheme.imioapps 2.58 (2026-03-03)

    - Some more styles related to `imio.esign`.
      [gbastien]

- plonetheme.imioapps 2.57 (2026-02-06)

    - Added `collapsible` related styles.
      [gbastien]
    - Added `imio.esign` related styles.
      [gbastien]

- plonetheme.imioapps 2.56 (2026-01-23)

    - SUP-36249 Change state color for inspection in urban
      [jchandelle
    - SUP-49910: Fix missing icon
      [jchandelle]

- plonetheme.imioapps 2.55 (2025-12-22)

    - Add missing CKEditor style from liege
      [jchandelle]
    - Fixed `skin.js` that was not setting correct CSS `top` value for faceted table
      sticky behavior, the faceted table header was no more sticky.
      [gbastien]
    - Added some padding top before `Forgot password?` sentence on login form.
      [gbastien]

- plonetheme.imioapps 2.54 (2025-12-01)

    - Make sure large images do not add horizontal scroll in tooltipsters.
      [gbastien]
    - Fixed not used and mismatch use of `evenRowBackgroundColor` and
      `oddRowBackgroundColor`.
      [gbastien]


2.9.20 (2026-05-12)
-------------------

- Products.urban 2.9.20 (2026-05-12)

    Bug fixes:

    - Avoid content lookup with a unicode path
      [ndemonte] (URB-3470)

- Products.urban 2.9.19 (2026-05-12)

    New features:

    - Add new content type `CODT_UniqueBorderingLicence`
      Handle `DEMANDE_EP_EXTRA` notification
      [daggelpop] (URB-3470)
    - Add content rule events for successful and broken NOTICe handling
      [daggelpop] (URB-3480)

- urban.events 1.0.2 (2026-05-12)

    New features:

    - Add events for EnvClassBordering and CODT_UniqueBorderingLicence
      [daggelpop] (URB-3470)


2.9.19 (2026-04-19)
-------------------

- Products.urban 2.9.18 (2026-04-19)

    Bug fixes:

    - Add migration for updating manageableLicences notice folder manager
      [wboudabous] (URB-3600)


2.9.18 (2026-04-10)
-------------------

- Products.urban 2.9.17 (2026-04-10)

    Bug fixes:

    - Fix missing import
      [jchandelle] (SUP-52327)


2.9.17 (2026-04-09)
-------------------

- Products.urban 2.9.16 (2026-04-09)

    Bug fixes:

    - Fix housing security and local role
      [jchandelle] (URB-3573)


2.9.16 (2026-04-02)
-------------------

- Products.urban 2.9.15 (2026-04-02)

    Bug fixes:

    - Fix utility view for fixing event config link
      [jchandelle] (SUP-51567)


2.9.15 (2026-03-27)
-------------------

- Products.urban 2.9.14 (2026-03-27)

    New features:

    - Add utility view to fix missing event link to config
      [jchandelle] (SUP-51502)


2.9.14 (2026-03-20)
-------------------

- Products.urban 2.9.13 (2026-03-20)

    New features:

    - Use `referenceFT` as backup for NOTICE licence lookup
      [daggelpop] (URB-3525)

    Bug fixes:

    - Fix encoding in work location in EnvClassBordering licence
      [jchandelle] (SUP-51303)
    - Ignore missing activated fields on events
      [daggelpop] (URB-3578)


2.9.13 (2026-02-26)
-------------------

- Products.urban 2.9.12 (2026-02-26)

    Bug fixes:

    - Recover `UrbanEventCollege` portal type in relevant EventConfig
      [daggelpop] (URB-3540)


2.9.12 (2026-02-23)
-------------------

- Products.urban 2.9.11 (2026-02-20)

    Bug fixes:

    - URB-3485 Add architect folder view
      [jchandelle] (URB-3485)
    - Change documentation url
      [jchandelle] (URB-3531)


2.9.11 (2026-02-19)
-------------------

- Products.urban 2.9.10 (2026-02-19)

    Bug fixes:

    - Fix keydate getter in case date not found
      [jchandelle] (SUP-51022)
    - Fix broken eventType data introduced by a previous upgrade step
      [daggelpop]
      Fix and add logger in external method to fix missing event types
      [jchandelle] (SUP-51053)

- Pin package `dm.historical` to `2.0.4`
  [ndemonte]


2.9.10 (2026-02-18)
-------------------

- Products.urban 2.9.9 (2026-02-18)

    Bug fixes:

    - Add the key `pod_portal_types` in drop key in import config view
      [jchandelle] (URB-3521)


2.9.9 (2026-02-17)
------------------

- Products.urban 2.9.8 (2026-02-17)

    Bug fixes:

    - Avoid an error when event title contains special char
      [mpeeters] (SUP-50992)


2.9.8 (2026-02-16)
------------------

- Products.urban 2.9.7 (2026-02-16)

    Bug fixes:

    - Fix encoding in table column
      [jchandelle] (URB-3484)

    Internal:

    - Remove unused vocabulary
      [jchandelle] (URB-3520)

- Products.urban 2.9.6 (2026-02-16)

    Bug fixes:

    - Fix unicode error
      [jchandelle] (SUP-36370)

- Products.urban 2.9.5 (2026-02-16)

    New features:

    - Add upgrade step to cook javascript resources
      Handle redirect on Notice response forms
      Hide portlets on Notice response forms
      Condition Notice response actions' visibility on presence of notice ID on licence
      Remove `noticeId` fields
      [daggelpop] (URB-2524)


2.9.7 (2026-02-10)
------------------

- Products.urban 2.9.4 (2026-02-10)

    Bug fixes:

    - Fix broken release
      [mpeeters] (PR-509)
    - Fix history view with missing `site_url` required parameter
      [jchandelle] (SUP-50324)


2.9.6 (2026-02-08)
------------------

- Products.urban 2.9.3 (2026-02-07)

    New features:

    - Show form data sent to Notice
      Refactor Notice responses with forms
      Add Notice folder manager (for new installations)
      Expand REST API to include Notice data
      Rename college decision in Notice forms
      [daggelpop] (PR-509)
    - Include decision in Summary Report response
      [daggelpop] (URB-3311)
    - Add Notice response to send documents
      Add vocabulary of licence documents available to send to Notice
      Refactor LicenceDocumentsVocabulary for easier subclassing
      [daggelpop] (URB-3514)
    - Add housing vocabulary
      [jchandelle] (URBBDC-3221, URBBDC-3222, URBBDC-3271)

    Bug fixes:

    - Fix base class for housing and roaddecree
      [jchandelle] (SUP-50162)

- imio.pm.wsclient 2.0.7 (2026-02-03)

    - SUP-50498: Fix an issue in `PloneMeetingInfosViewlet.getPloneMeetingLinkedInfos`
      when there is no userInNameOF.
      [aduchene]


2.9.5 (2026-01-22)
------------------

- Products.urban 2.9.2 (2026-01-22)

    Bug fixes:

    - Fix a portlet error when notice WS url is not defined
      [mpeeters] (URB-2652)

- imio.schedule 3.0.4 (2026-01-22)

    Bug fixes:

    - Move create dashboard collection function in utils
      Add way to force dashboard creation
      Change dashboard collection function
      [jchandelle] (URBBDC-3205)

- imio.schedule 3.0.3 (2025-11-25)

    Bug fixes:

    - Fix a possible issue while comparing `datetime.date` and `datetime.datetime`
      [mpeeters] (SUP-48926)

- imio.schedule 3.0.2 (2025-10-06)

    Bug fixes:

    - Fix an issue where images were escaped for assign user column
      [mpeeters] (URBBDC-3204)

- imio.schedule 3.0.1 (2025-10-01)

    Bug fixes:

    - Avoid an error during upgrade steps with collections recreated after a move or a delete
      [mpeeters] (URBBDC-3204)

- urban.events 1.0.1 (2026-01-22)

    Bug fixes:

    - Fix python requirement
      [mpeeters] (URB-3482)

- urban.events 1.0.0 (2026-01-22)

    New features:

    - Add event config and upgrade step for roaddecree and housing
      [jchandelle] (URBBDC-3142)

- urban.schedule 1.0.2 (2026-01-22)

    Bug fixes:

    - Fix python requirement
      [mpeeters] (URB-3482)

- urban.schedule 1.0.1 (2026-01-22)

    Bug fixes:

    - Add task config and fix upgrade step for roaddecree
      [jchandelle] (URBBDC-3142)


2.9.4 (2026-01-21)
------------------

- Products.urban 2.9.1 (2026-01-21)

    Bug fixes:

    - Cleanup unwanted lines that were keeped by git merge
      [mpeeters] (URB-2652)


2.9.3 (2026-01-20)
------------------

- Add `numpy` as an extra required dependency by default
  [mpeeters]


2.9.2 (2026-01-20)
------------------

- Pin `imio-pm-wsclient` in addition of `imio.pm.wsclient`
  [mpeeters]


2.9.1 (2026-01-20)
------------------

- Remove Products.urban from auto-checkout
  [mpeeters]


2.9.0 (2026-01-20)
------------------

- Products.urban 2.9.0 (2026-01-20)

    New features:

    - Implement Notice MVP
      [ndemonte, wboudabous, mpeeters] (URB-2652)

    Bug fixes:

    - Add external method to fix `subdividerName` in parcellings
      [jchandelle] (SUP-46704)
    - Fix `get_all_rules_for_this_event` to filter on rule type
      [jchandelle] (URB-3481)

- imio.pm.wsclient 2.0.6 (2026-01-16)

    - SUP-49033: Add option to choose to select by default all annexes (default behavior)
      [jchandelle]
    - Updated translations
      [sgeulette]

- imio.pm.wsclient 2.0.5 (2025-11-24)

    - SUP-48907: Add an upgrade step to force the refresh of js registry
      [mpeeters]

- imio.pm.wsclient 2.0.4 (2025-11-24)

    - SUP-48907: Fix overlay for send to plone meeting combined with imio.actionspanel
      [mpeeters]


2.8.0 (2026-01-18)
------------------

- Products.urban 2.8.0 (2026-01-18)

    Bug fixes:

    - Add an upgrade step to install RoadDecree type
      [mpeeters]
      Add check for new type install to avoid double install
      [jchandelle] (URB-2658)
    - Fix import config and ordering content script
      [jchandelle] (URBBDC-3142)
    - URBBDC-3204: Fix a performance issue with rendering of actions when `suspend_freeze` is is the transitions
      [mpeeters] (URBBDC-3204)

    Internal:

    - Black & isort
      [mpeeters] (URBBDC-3142)
    - Make dependency for numpy optional before a replacement
      [mpeeters] (URBBDC-3257)

- URB-3405: Add back dependency to `suds_jurko` this fix an issue with the catalog
  [mpeeters]


2.8.0b1 (2025-10-27)
--------------------

- Upgrade to zc.buildout 3.4 to be compatible with PEP-625
  [mpeeters]

- Products.urban 2.8.0b1 (2025-10-27)

    New features:

    - Activate `RoadDecree` in config.py.
      [aduchene] (URB-3151)


2.8.0a5 (2025-09-23)
--------------------

- Products.urban 2.8.0a5 (2025-09-23)

    New features:

    - [WBoudabous]
      Add translation for the buildingType field in the housing procedure.
      Fix setuphandler to return the existing config folder instead of None. (URBBDC-3142)


2.8.0a4 (2025-09-22)
--------------------

- Products.urban 2.8.0a4 (2025-09-22)

    New features:

    - Use imio.pm.wsclient 2.x version (REST).
      [aduchene]
      Add `get_last_plonemeeting_date`, `get_last_college_date` and `get_last_college_date` to CODT_BaseBuildLicence.
      [aduchene]
      Refactor PloneMeeting WS methods to use imio.pm.wsclient 2.x version.
      [aduchene] (URB-3151)
    - Add building procedure's
      [WBoudabous, aduchene] (URBBDC-3142)

- imio.pm.wsclient 2.0.3 (2025-08-07)

    - Fixed generated actions translations.
      [chris-adam]
    - Fixed permissions in `upgrade_to_200`.
      [WBoudabous]

- imio.pm.wsclient 2.0.2 (2025-06-03)

    - Fixed annexes with invalid characters in title.
      [chris-adam]

- imio.pm.wsclient 2.0.1 (2025-05-26)

    - Improve `_rest_getDecidedMeetingDate` to make only one request.
      [aduchene]
    - Include some metadata_fields in `PloneMeetingInfosViewlet` to have proper translations.
      [aduchene]
    - Updated upgrade step 2.0.0 to include rolemap.xml.
      [chris-adam]
    - Remove "ignore_validation_for" and "ignore_not_used_data" field display from form.
      [chris-adam]
    - By default, send all annexes to plone meeting.
      [chris-adam]

- imio.pm.wsclient 2.0.0b2 (2024-10-16)

    - Fix translation of overlay title
      [mpeeters]
    - Avoid an error if the user can not access to meetings
      [mpeeters]
    - Upgrade config for REST api
      [mpeeters]
    - Fixed all unit tests.
      [aduchene]
    - Add a new helper method `_rest_getDecidedMeetingDate` to get the actual decided meeting date.
      [aduchene]

- imio.pm.wsclient 2.0.0b1 (2022-11-18)

    - Migrate to REST api
      [mpeeters]

- imio.pm.wsclient 2.0.0 (2025-03-27)

    - Used UID key in `vocabularies.proposing_groups_for_user_vocabulary`.
      [sgeulette]
    - Fixed categories for user vocabulary after REST api migration and meeting dates vocabulary display.
      [chris-adam]
    - Use IMIO/gha actions and our own runners for the CI.
      [aduchene]
    - Fixed meeting dates vocabulary cache.
      [chris-adam]


2.8.0a3 (2025-08-27)
--------------------

- Products.urban 2.8.0a3 (2025-08-27)

    New features:

    - Added buildingType attribute to the housing procedure.
      [WBoudabous] (URBBDC-3221)
    - Added buildingPart attribute to the housing procedure.
      [WBoudabous] (URBBDC-3222)
    - Updated translations for workflow states in the housing procedure.
      [WBoudabous] (URBBDC-3229)

- plonetheme.imioapps 2.53 (2025-08-21)

    - URBBDC-3142: Change icon for Housing procedure.
      [aduchene, WBoudabous]

- plonetheme.imioapps 2.52 (2025-06-25)

    - URBBDC-3142: Add icon for EmptyBuildings procedure.
      [aduchene]
    - SUP-44304. Change current state style in urban.
      [jchandelle]
    - Fixed edit bar height some times smaller than buttons.
      [gbastien]

- plonetheme.imioapps 2.51 (2025-03-11)

    - If current URL contains `imio-acceptation`,
      highlight `portal-header` (turn it red).
      [gbastien]

- plonetheme.imioapps 2.50 (2024-09-25)

    - Fixed faceted dashboard header height to avoid 1px blank space between
      global header and dashboard table header when scrolling
      (sticky dashboard table header).
      [gbastien]

- plonetheme.imioapps 2.49 (2024-06-07)

    - Use horizontal scroll when tooltipster is too large.
      [gbastien]

- plonetheme.imioapps 2.48 (2024-05-27)

    - Be more defensive when changing header color to red for test instances
      to avoid elements containing imio-test in id url being wrongly skinned.
      [gbastien]


2.8.0a2 (2025-08-07)
--------------------

- Products.urban 2.8.0a2 (2025-08-07)

    New features:

    - Added a taxation field.
      [WBoudabous] (URBBDC-3223)


2.8.0a1 (2025-08-03)
--------------------

- Products.urban 2.8.0a1 (2025-08-03)

    New features:

    - Add translation for nonapplicable state in Division
      [jchandelle] (SUP-39760)
    - Added merge fields for observation and Vocabulary events.
      Added merge fields for dimension.
      Deactivated the "Road Decree" licence type.
      [WBoudabous] (URBBDC-3218)
    - Add nature of the building vocabulary.
      [WBoudabous] (URBBDC-3221)
    - Add part of the building vocabulary.
      [WBoudabous] (URBBDC-3222)
    - Remove the fields "usage", "policeTicketReference", and "referenceProsecution" from the Housing schema.
      [WBoudabous] (URBBDC-3224)
    - Reorder fields description, use_bound_licence_infos in the housing shema.
      [WBoudabous] (URBBDC-3226)
    - Updated the "inspection_context" field for the Housing procedure:
      Moved it to the "urban_inspection" schemata.
      Switched to a new dynamic vocabulary: "inspectioncontexts".
      [WBoudabous] (URBBDC-3227)
    - Update housing workflow.
      [WBoudabous] (URBBDC-3229)

    Bug fixes:

    - Add RoadDecree to URBAN_TYPES to be able to use it in the tests.
      [aduchene] (URB-3293)

    Internal:

    - Black
      [mpeeters] (URBBDC-3142)


2.7.44 (2025-08-12)
-------------------

- Products.urban 2.7.43 (2025-08-12)

    Bug fixes:

    - Fix patrimony certificates interface
      [jchandelle] (SUP-46330)


2.7.43 (2025-07-08)
-------------------

- Products.urban 2.7.42 (2025-07-08)

    New features:

    - Add option to add complementary delay to task
      Add value for SPW cyberattack
      [jchandelle] (URB-3337)

    Bug fixes:

    - Revert: Add building procedure's
      [WBoudabous, aduchene] (URBBDC-3142)


2.7.42 (2025-06-18)
-------------------

- Products.urban 2.7.41 (2025-06-18)

    New features:

    - Add translation for nonapplicable state in Division
      [jchandelle] (SUP-39760)
    - Add building procedure's
      [WBoudabous, aduchene] (URBBDC-3142)


2.7.41 (2025-06-10)
-------------------

- Products.urban 2.7.40 (2025-06-10)

    Bug fixes:

    - Revert "URB-3293 - Add RoadDecree to URBAN_TYPES (#340)"
      [mpeeters] (URB-3293)


2.7.40 (2025-06-07)
-------------------

- Products.urban 2.7.39 (2025-06-07)

    New features:

    - Add way to easily hide licence type
      [jchandelle] (SUP-33793)
    - Change display of inquiry view
      [jchandelle] (SUP-44199)
    - Add a message in case we can't link pod template
      [jchandelle] (SUP-44861)

    Bug fixes:

    - Fix history parcel view when missing capakey
      [jchandelle] (SUP-36370)
    - Fix filename encoding in mail sending
      [jchandelle] (SUP-43946)
    - Fix recipient import in inquiry event
      [jchandelle] (SUP-44583)
    - Fix 220 viewlet house number encoding
      jchandelle (SUP-44642)
    - Fix link pod template in import config
      [jchandelle] (SUP-44861)


2.7.39 (2025-05-27)
-------------------

- urban.schedule 1.0.0 (2025-05-27)

    New features:

    - Add creation conditions `deposit_past_20days`, `deposit_under_20days` and `deposit_number_match`.
      Add ending condition `is_suspended_ending`.
      Update recurrence conditions for amended plans.
      [mpeeters] (URB-3154)
    - Add possiblity to specify key to update when updating config
      [jchandelle] (URB-3331)

    Internal:

    - Do not import file that are not JSON
      [mpeeters] (URB-3154)

- imio.schedule 3.0.0 (2025-05-27)

    Breaking changes:

    - Fix interpretation logic of conditions that was wrong in few case (e.g. AND, OR, AND) (URB-3154)

    New features:

    - Allow additional delay to be a TAL expression
      [mpeeters] (URB-3005)
    - Add debug functionality
      [mpeeters] (URB-3070)

    Internal:

    - Black
      [mpeeters] (SUP-27104)
    - Fix tests
      [mpeeters] (URB-3005)

- Products.urban 2.7.38 (2025-05-27)

    New features:

    - Add debug functionality for schedule task
      [mpeeters] (URB-3070)

    Bug fixes:

    - Add RoadDecree to URBAN_TYPES so it can be used in the tests.
      [aduchene] (URB-3293)

    Internal:

    - Move `urban.schedule.condition.deposit_past_20days` into urban.schedule package
      [mpeeters] (URB-3154)


2.7.38 (2025-04-29)
-------------------

- Products.urban 2.7.37 (2025-04-29)

    Bug fixes:

    - Fix encoding in mail send notification
      [jchandelle] (SUP-43917)


2.7.37 (2025-04-24)
-------------------

- Products.urban 2.7.36 (2025-04-24)

    Bug fixes:

    - Fix logging syntax error
      [jchandelle] (SUP-44123)
    - Disable getProxy function behind a env var
      [jchandelle] (URB-3230)


2.7.36 (2025-04-03)
-------------------

- Products.urban 2.7.35 (2025-04-03)

    New features:

    - Add environment fieldset to every licence type
      Add habitation fieldset to `MiscDemand`, `PreliminaryNotice` and `ProjectMeeting`
      [daggelpop] (SUP-33774)
    - Add message explaining how to format CSV for inquiry
      [jchandelle] (URB-2876)
    - Move centrality in first position in the fieldset
      [daggelpop] (URB-3017)
    - Add patrimony fieldset to multiple licence types
      [daggelpop] (URB-3121)
    - Add stringinterp to get foldermanager email
      [jchandelle] (URB-3283)
    - Add button to inquiry to get neighbors address
      [jchandelle] (URB-3286)

    Bug fixes:

    - Fix handling EnvironmentRubricTerm in import config
      [jchandelle] (URB-3296)


2.7.35 (2025-03-27)
-------------------

- Products.urban 2.7.34 (2025-03-27)

    Bug fixes:

    - Fix licence type condition in content rules
      [jchandelle] (SUP-43534)

- Products.urban 2.7.33 (2025-03-27)

    Bug fixes:

    - Fix event send mail notification title encoding
      [jchandelle] (SUP-43533)


2.7.34 (2025-03-24)
-------------------

- Products.urban 2.7.32 (2025-03-24)

    Bug fixes:

    - Fix view for fixing task uid and add possiblity to call on licence folder
      [jchandelle] (SUP-43189)


2.7.33 (2025-03-12)
-------------------

- Products.urban 2.7.31 (2025-03-12)

    New features:

    - Add possibility to get template merged when import
      [jchandelle] (SUP-39711)

    Bug fixes:

    - Ensure 'in_progress'state covers 'complete' and 'deposit' states in statistics calculation.
      [WBoudabous] (SUP-42045)
    - Fix lost value in licence duplication
      [jchandelle] (SUP-42578)
    - Clarify `Copy to claimant`
      [daggelpop] (SUP-42931)
    - Add External method to fix annoncements tasks
      [jchandelle] (URB-2680)

    Internal:

    - Fix ViewPageTemplateFile import
      [jchandelle] (SUP-41619, URB-3237)


2.7.32 (2025-02-07)
-------------------

- Products.urban 2.7.30 (2025-02-07)

    New features:
    
    - Add utility view to fix task_config_UID on task
      [jchandelle] (SUP-41619)
    - Add utils view to closed task depending filter
      [jchandelle] (URB-3237)
    - Add reorder to event attachment
      [jchandelle] (URBBDC-1111)
    
    Bug fixes:
    
    - Fix external decision values
      [daggelpop]
      Handle default vocabulary values for a non-array field
      [daggelpop] (SUP-40288)
    - Fix urban vocabularies following configuration order 
      [WBoudabous] (SUP-41929)
    - Add missing translation in schedule config
      [WBoudabous] (URB-3142)


- urban.vocabulary 1.0a3 (2025-02-07)

    Bug fixes:
    
    - Fix urban vocabularies following configuration order
      [WBoudabous] (SUP-41929)


2.7.31 (2025-02-04)
-------------------

- Products.urban 2.7.29 (2025-02-04)

    Bug fixes:

    - Fix encoding in error message for import csv from carto
      Fix logic and pattern for import csv from carto
      [jchandelle] (URB-3250)


2.7.30 (2025-02-02)
-------------------

- Products.urban 2.7.28 (2025-02-02)
    
    Bug fixes:
    
    - Fix missing indentation
      [jchandelle] (URB-3250)


2.7.29 (2025-01-31)
-------------------

- Products.urban 2.7.27 (2025-01-31)

    New features:
    
    - Add compatibility with csv from carto to inquiry event
      [jchandelle] (URB-3250)
    
    Bug fixes:
    
    - Fix sending zem document by mail
      [jchandelle] (SUP-40979)
    - Revert "URB-3151 - imio.pm.wsclient 2.x + roaddecree (classic) (#258)"
      [daggelpop] (SUP-42300)


2.7.28 (2025-01-23)
-------------------


- Products.urban 2.7.26 (2025-01-23)

    Bug fixes:

    - Fix retrieval vocabulary in upgrade step
      [jchandelle] (URB-2680)


2.7.27 (2025-01-21)
-------------------


- Products.urban 2.7.25 (2025-01-21)

    Bug fixes:

    - Fix upgrade step
      [jchandelle] (URB-2680)


2.7.26 (2024-12-03)
-------------------


- Products.urban 2.7.24 (2024-12-03)

    New features:
    
    - Add merge field for rubric description
      [jchandelle] (SUP-38659)
    - Create new trigger for decision date reindex
      [jchandelle] (URB-2366)
    - Add bound licences field to patrimony certificates
      [daggelpop] (URB-3046)
    - Add latest new vocabulary terms for form_composition
      [dmshd] (URB-3126)
    - Use imio.pm.wsclient 2.x version (REST).
      [aduchene]
      Add `get_last_plonemeeting_date`, `get_last_college_date` and `get_last_college_date` to CODT_BaseBuildLicence.
      [aduchene] (URB-3151)
    - Implement `.getSecondDeposit()`
      [dmshd] (URB-3152)
    - Remove permission to create integrated licences
      [daggelpop] (URB-3165)
    
    Bug fixes:
    
    - Allow corporate tenant in inspections
      [daggelpop] (SUP-33621)
    - Fix follup event creation in ticket
      [jchandelle] (SUP-36493)
    - Fix missing getLastAcknowledgment for division
      [jchandelle] (SUP-37911)
    - Add centrality to every licence & make it a multiselect
      [daggelpop] (URB-3017)
    - Add patrimony fieldset to patrimony certificate
      [daggelpop]
      Migrate patrimony certificates to their correct object class (instead of misc demand)
      [daggelpop] (URB-3121)


- urban.schedule 1.0.0a8 (2024-12-03)

    New features:
    
    - Add two new creation conditions `IsPloneMeetingCollegeDone` and `IsPloneMeetingCouncilDone`.
      [aduchene]
      Add two new start dates `PloneMeetingCollegeDecidedDate` and `PloneMeetingCouncilDecidedDate`.
      [aduchene]
      Add roaddecree tasks for liege.
      [aduchene] (URB-3150)
    - Add roaddecree tasks for classic.
      [aduchene] (URB-3151)


2.7.25 (2024-11-17)
-------------------

- Products.urban 2.7.23 (2024-11-15)

    Bug fixes:
    
    - Fix frozen_suspension state
      [jchandelle] (SUP-39511)
    - Fix Task config
      [jchandelle] (URB-2680)
    - Fix existing c13 title upgrade
      [daggelpop] (URB-3090)
    - Fix import pod templates
      [jchandelle] (URB-3190)


2.7.24 (2024-10-25)
-------------------

- Products.urban 2.7.22 (2024-10-25)

    New features:

    - Add new condition in content rules for licence type
      [jchandelle] (URB-3020)
    - Add banner on top of event after mail send
      [jchandelle] (URB-3204)

    Bug fixes:

    - Fix comment retrieval in transition form
      [daggelpop] (SUP-35563)
    - Fix address comparison in _areSameAdresses
      [dmshd] (SUP-39098)
    - Fix an issue when there was too many connection open that raised a SQLAlchemy error
      [laulaz] (SUP-39919)
    - Fix content rules for event type
      [jchandelle] (SUP-40117)
    - Translate `suspension` terms in French
      [daggelpop] (URB-3007)
    - Fix opinion condition text
      [jchandelle] (URB-3020)
    - Fix missing function to have multiple inquiry on CODT commercial licence
      [jchandelle] (URB-3130)
    - Fix export import des config
      [jchandelle] (URB-3190)

- urban.schedule 1.0.0a7 (2024-10-25)

    Bug fixes:

    - Update schedule config for reception (skip existing)
      [daggelpop] (URB-3005)


2.7.23 (2024-10-09)
-------------------

- Products.urban 2.7.21 (2024-10-09)

    Bug fixes:

    - Handle null value in `EventTypeConditionExecutor`
      [daggelpop] (SUP-39901)
    - Translate `suspend` in French
      [daggelpop] (URB-3007)
    - Update content rule title
      [dmshd] (URB-3198)


2.7.22 (2024-10-04)
-------------------

- Products.urban 2.7.19 (2024-10-04):

    Bug fixes:


    - Fix getInquiryRadius method
      [jchandelle] (URB-2983)


2.7.21 (2024-10-04)
-------------------

- Products.urban 2.7.18 (2024-10-04):

    New features:


    - Add translation and add contextual title to the form from send email action
      [jchandelle] (URB-3020)


    Bug fixes:


    - Fix missing extending validity date
      [jchandelle] (URB-3153)


    Internal:


    - Add a new field "additional reference" and configure faceteed navigation
      [fngaha] (URB-2595)

    - improve the functionality of searching for owners within a defined radius.
      [fngaha] (URB-2983)


2.7.20 (2024-10-01)
-------------------

- Products.urban 2.7.17 (2024-10-01):

    New features:


    - Translate all untranslated & empty msgtr
    - Replace None occurences by "Aucun(e)"
    - Improve / translate "See more..." link text
    - Improve truncated "Voir..." link text
      [dmshd] (URB-2503)
    
    - Add centrality to commercial licence
      [daggelpop] (URB-3017)
    
    - Add 3 surface fields to commercial licence
      [daggelpop] (URB-3117)
    
    - Add field `D.67 CoPat` to patrimony fieldset
      daggelpop (URB-3167)


    Bug fixes:


    - Fix merge field getStreetAndNumber
      [jchandelle] (SUP-38082)
    
    - Fix mail message encoding
      [jchandelle] (SUP-39227)
    
    - Fix space causing bug
      [dmshd] (URB-2676)
    
    - Fix typo in french translation
      [dmshd] (URB-3128)

    - Fix event_type condition for content rules
      [jchandelle] (URB-3182)


    Internal:


    - Set buildout cache directories.

      I had a network problem and I had to rerun from the beginning. Took a long time. I searched for a way to fasten and discovered that I could set the cache directories. I set the cache directories as the iA.Delib team does it at iMio.

      [dmshd] (URB-3135-define_buildout_cache_directories)
    - Ignore .python-version (pyenv file) and sort lines in .gitignore file.
      [dmshd] (URB-3135-ignore-python-version-file-and-sort-lines)


- urban.schedule 1.0.0a5 (2024-10-01)

    Bug fixes:


    - Add amended plans translations
      [daggelpop] (URB-3005)


2.7.19 (2024-07-25)
-------------------

- Products.urban 2.7.16 (2024-07-25)
    
    Bug fixes:

    - Fix faceted widget id collision
      [daggelpop] (URB-3090)

2.7.18 (2024-07-05)
-------------------

- Products.urban 2.7.15 (2024-07-05)

    New features:

    - Add rule action for sending mail with attachments
      Add rule condition for corresponding event type and opinion to ask
      Add action for sending mail from event context with document in attachement
      [jchandelle] (URB-3020)
    - Change limit year of date widget to current year + 25
      [jchandelle] (URB-3153)

    Bug fixes:

    - Fix getValidityDate indexation
      [jchandelle]
      Fix validity filter title
      [jchandelle] (URB-3090)
    - Give dynamic group reader roles for obsolete licences
      [daggelpop] (URB-3131)

- Add bigbang variables on instance-debug
  [daggelpop]

2.7.17 (2024-06-27)
-------------------

- Products.urban 2.7.14 (2024-06-27)

    New features:

    - Adapt vocabulary default config values for 2024 CODT reform
      [daggelpop] (URB-3003)
    - Add frozen state
      [jchandelle] (URB-3007)
    - Allow linking to patrimony certificates
      [daggelpop] (URB-3063)
    - Add validity date filter and index
      [jchandelle] (URB-3090)
    - Add new terms to foldercategories vocabulary
      [daggelpop] (URB-3096)
    - Rename Patrimony certificate
      [daggelpop] (URB-3116)
    - Add `get_bound_licences` and `get_bound_patrimonies` to CODT_BaseBuildLicence
      [daggelpop] (URB-3125)

    Bug fixes:

    - Mark PatrimonyCertificate as allowed type for bound_licences field in CODT build licences
      [daggelpop] (URB-3046)

- urban.events 1.0.0a5 (2024-06-27)

    New features:

    - URB-3005: Add `recepisse-de-plans-modificatifs` to standard config
      [daggelpop]
      URB-3005: Move `recepisse-de-plans-modificatifs` config to appropriate package
      [daggelpop] (URB-3005)

- urban.schedule 1.0.0a4 (2024-06-27)

    New features:

    - Add start_date and conditional adapter for amended plans
      [daggelpop]
      Add task config for amended plans
      [daggelpop]
      Add config for `recepisse-de-plans-modificatifs` event
      [daggelpop]
      Adapt `AcknowledgmentLimitDate` for `IntentionToSubmitAmendedPlans`
      [daggelpop]
      Change opinion FD delay for codt 2024 change
      [jchandelle] (URB-3005)

- plonetheme.imioapps 2.47 (2024-04-10)

    - URB-3007. Make caduc and abandoned workflow state grey in urban
      [jchandelle]
    - Add justice contact icon
      [ndemonte]
    - Added style for `concatenate-annexes` batch action button icon.
      [gbastien]
    - Avoid `'NoneType' object has no attribute 'get'` in `ImioSearch.filter_query`
      if `query` is `None`.
      [gbastien]

- plonetheme.imioapps 2.46 (2024-03-01)

    - Added .apButtonAction_download background image.
      [sgeulette]

- plonetheme.imioapps 2.45 (2024-01-02)

    - Fixed change introduced in release `2.44` with tag `h1` in overlays that
      was impacting other overlays.
      Moreover removed border bottom of `History` title in history overlay.
      [gbastien]

- plonetheme.imioapps 2.44 (2023-11-27)

    - Now that element's title (pretty link) is displayed in `@@historyview`,
      display `h1` in overlay the same size it is display out of an overlay.
      [gbastien]


2.7.16 (2024-05-28)
-------------------

- Products.urban 2.7.13 (2024-05-28)

    New features:

    - Add external method to add back deleted licence folder
      [jchandelle] (URB-3086)

    Bug fixes:

    - Fix unicode error on street name merge field
      [fngaha] (SUP-34184)
    - Avoid to display disabled vocabulary entries with no start or end validity date
      [mpeeters] (SUP-36742)
    - Fix error at EnvClassBordering creation
      [jchandelle] (URB-3108)


2.7.15 (2024-04-25)
-------------------

- imio.schedule 2.2.2 (2024-04-25)

    New features:

    - Allow additional delay to be a TAL expression
      [mpeeters] (URB-3005)

    Internal:

    - Black
      [mpeeters] (SUP-27104)
    - Fix tests
      [mpeeters] (URB-3005)


2.7.14 (2024-04-25)
-------------------

- Products.urban 2.7.12 (2024-04-25)

    Bug fixes:

    - Fix wrong files export
      [jchandelle] (MURBMONA-48)


2.7.13 (2024-04-25)
-------------------

- Products.urban 2.7.11 (2024-04-25)

    Bug fixes:

    - Add event sub file in export content
      Add missing portal_type to export sub content
      [jchandelle] (MURBMONA-48)

    Internal:

    - Add `withtitle` parameter to the getApplicantsSignaletic method
      [fngaha] (SUP-33759)
    - Improve merge fields
      Provide a merge field that only returns streets
      Adapt the getStreetAndNumber method field to be able to receive a separation parameter between the street and the number
      [fngaha] (SUP-34184)
    - Update the translation of empty fields
      [fngaha] (URB-3079)


2.7.12 (2024-04-10)
-------------------

- Products.urban 2.7.10 (2024-04-10)

    New features:

    - Add view for import urban config
      [jchandelle] (SUP-36419)

- imio.schedule 2.2.1 (2024-04-10)

    - Fix object deserializer
      [jchandelle]


2.7.11 (2024-04-07)
-------------------

- Products.urban 2.7.9 (2024-04-07)

    Bug fixes:

    - Avoid an error if a vocabulary term was removed
      [mpeeters] (SUP-36403,SUP-36406)
    - Fix logic on some methods to exclude invalid vocabulary entries
      [mpeeters] (URB-3002)

    Internal:

    - Add tests for new vocabulary logic (start and end validity)
      [mpeeters] (URB-3002)


2.7.10 (2024-04-02)
-------------------

- Products.urban 2.7.8 (2024-04-02)

    Bug fixes:

    - Add `state` optional parameter to `getLastAcknowledgment` method to fix an issue with schedule start date
      [mpeeters] (SUP-36274)
    - Avoid an error if an advice was not defined
      [mpeeters] (SUP-36276)


2.7.9 (2024-04-01)
------------------

- Products.urban 2.7.7 (2024-04-01)

    Bug fixes:

    - Fix an error in calculation of prorogated delays
      [mpeeters] (URB-3008)

    Internal:

    - Add tests for buildlicence and CU2 completion schedule
      [mpeeters] (URB-3005)

- collective.ugprade 1.3 (2018-04-18)

    - Add zope global request to PortalUpgrader.
      [bsuttor]


2.7.8 (2024-03-30)
------------------

- urban.schedule 1.0.0a3 (2024-03-30)

    New features:

    - Store checking completion task config for liege.
      Store reception task config for CODT Buildlicence and CU on Urban classic.
      [daggelpop, mpeeters] (URB-3005)

    Internal:

    - Add french translations for conditions.
      Handle specific configuration for Liege and Urban classic.
      Improve import of config by adding `match_filename` optional parameter to only import one config filename.
      [mpeeters] (URB-3005)

- imio.schedule 2.2.0 (2024-03-30)

    - URB-3005: Add a deserializer for objects that also handle vocabulary specificities
      [mpeeters]
    - URB-3005: Add converters for schedule objects
      [mpeeters]

- imio.urban.core 0.3 (2024-03-30)

    - URB-3005: Do not index description in `SearchableText` for event configs
      [mpeeters]


2.7.7 (2024-03-25)
------------------

- Products.urban 2.7.6 (2024-03-25)

    Bug fixes:

    - Fix an issue with upgrade step numbers
      [mpeeters] (URB-3002)


2.7.6 (2024-03-24)
------------------

- Products.urban 2.7.5 (2024-03-24)

    New features:

    - Add caduc workflow state
      [jchandelle] (URB-3007)
    - Add `getIntentionToSubmitAmendedPlans` method for documents
      [mpeeters] (URB-3008)
    - Add a link field on CODT build licences
      [mpeeters] (URB-3046)

    Bug fixes:

    - Move methods to be available for every events.
      Change `is_CODT2024` to be true if there is no deposit but current date is greater than 2024-03-31.
      [mpeeters] (URB-3008)

- urban.events 1.0.0a4 (2024-03-23)

    New features:

    - Update or fix TAL Condition on CODT 2024 new events.
      Fix `eventType` attribute on Urban classic.
      [mpeeters] (URB-3006)


2.7.5 (2024-03-20)
------------------

- Products.urban 2.7.4 (2024-03-20)

    Bug fixes:

    - Invert Refer FD delay 30 <-> 40 days
      [mpeeters] (URB-3008)

- Products.urban 2.7.3 (2024-03-20)

    New features:

    - Add `is_not_CODT2024` method that can be used in templates
      [mpeeters] (URB-3008)

    Bug fixes:

    - Fix update of vocabularies
      [mpeeters] (URB-3002)


2.7.4 (2024-03-18)
------------------

- urban.events 1.0.0a3 (2024-03-18)

    Bug fixes:

    - Fix an error with event config on Urban Classic
      [mpeeters] (URB-3006)


2.7.3 (2024-03-18)
------------------

- Products.urban 2.7.2 (2024-03-18)

    New features:

    - Add `getCompletenessDelay`, `getCompletenessDelay` and `getFDAdviceDelay` methods that can be used in templates
      [mpeeters] (URB-3008)


2.7.2 (2024-03-14)
------------------

- Products.urban 2.7.1 (2024-03-14)

    Bug fixes:

    - Fix delay vocabularies value order
      [mpeeters] (URB-3003)


2.7.1 (2024-03-14)
------------------

- urban.events 1.0.0a2 (2024-03-14)

    Bug fixes:

    - Fix enum dependency
      [jchandelle] (URB-3006)

- urban.schedule 1.0.0a2 (2024-03-14)

    Bug fixes:

    - Fix import uid and @id and fix existing content handling
      Fix enum dependency
      [jchandelle] (URB-3005)


2.7.0 (2024-03-14)
------------------

- Products.urban 2.7.0 (2024-03-14)

    New features:

    - Add `is_CODT2024` and `getProrogationDelay` methods that can be used in template
      [mpeeters] (URB-2956)
    - Adapt vocabulary logic to include start and end validity dates
      [mpeeters] (URB-3002)
    - Adapt vocabulary terms for 2024 CODT reform
      [daggelpop] (URB-3003)
    - Add `urban.schedule` dependency
      [mpeeters] (URB-3005)
    - Add event fields `videoConferenceDate`, `validityEndDate` & marker `IIntentionToSubmitAmendedPlans`
      [daggelpop] (URB-3006)

    Bug fixes:

    - Avoid an error if the closing state is not a valid transition
      [mpeeters] (SUP-35736)

    Internal:

    - Provided prorogation field for environment license
      [fngaha] (URB-2924)
    - Update applicant mailing codes :
      Replace mailed_data.getPersonTitleValue(short=True), mailed_data.name1, mailed_data.name2 by mailed_data.getSignaletic()
      [fngaha] (URB-2947)

- imio.urban.core 0.2 (2024-03-13)

    - Fix the default value for internal service [URB-3006]
      [mpeeters]

    - Add attachment to parceling type [SUP-19414]
      [jchandelle]

- urban.events 1.0.0a1 (2024-03-13)

    New features:

    - Add function to import event config and create
      new CODT reform events at profile import.
      Split configuration files between urban classic and liege.
      [jchandelle, daggelpop, mpeeters] (URB-3006)

- urban.schedule 1.0.0a1 (2024-03-12)

    New features:

    - Add conditions to determine if the current content is under the new reform or not
      [mpeeters] (URB-3004)
    - Add upgrade step to import schedule config
      Adapt `urban.schedule.start_date.acknowledgment_limit_date` to handle the new rules of the CODT reform
      [jchandelle, mpeeters] (URB-3005)


2.6.35 (2024-02-15)
-------------------

- urban.restapi 1.0.0b6 (2024-02-08)

    - Fix endpoint address for fail street code search [MURBFMAA-20]
      [jchandelle]


2.6.34 (2024-02-13)
-------------------

- Update installed profiles by collective.bigbang (URB-3016)
  [mpeeters]

- Products.urban 2.6.25 (2024-02-13)

    Bug fixes:

    - Fix an issue with installation through collective.bigbang
      [mpeeters] (URB-3016)


2.6.33 (2024-02-13)
-------------------

- Products.urban 2.6.24 (2024-02-13)

    Bug fixes:

    - Add upgrade step to reindex uid catalog
      [jchandelle] (URB-3015)


2.6.32 (2024-02-09)
-------------------

- Products.urban 2.6.23 (2024-02-09)

    Bug fixes:

    - Fix reference validator for similar ref
      [jchandelle] (URB-3012)


2.6.31 (2024-02-05)
-------------------

- Products.urban 2.6.22 (2024-02-05)

    New features:

    - Add index for street code
      [jchandelle] (MURBFMAA-20)

- urban.restapi 1.0.0b5 (2024-02-05)

    - Add possibility to search street with code in @address
      [jchandelle]


2.6.30 (2024-01-18)
-------------------

- Pin `zodbupdate` to `0.5`
  [mpeeters]


2.6.29 (2024-01-18)
-------------------

- Add `collective.upgrade` as a dependency
  [mpeeters]


2.6.28 (2023-12-26)
-------------------

- Products.urban 2.6.21 (2023-12-26)

    New features:

    - Add prosecution ref and ticket ref to Inspection
      [ndemonte] (SUP-27127)
    - Underline close due dates
      [ndemonte] (URB-2515)
    - Add stop worksite option to inspection report
      [jchandelle] (URB-2827)
    - Remove reference FD field from preliminary notice
      [jchandelle] (URB-2831)

    Bug fixes:

    - Validate CSV before claimant import
      [daggelpop] (SUP-33538)
    - Fix an issue with Postgis `ST_MemUnion` by using `ST_Union` instead that also improve performances
      [mpeeters] (SUP-34226)
    - Fix integrated licence creation by using unicode for regional authorities vocabulary
      [jchandelle] (URB-2869)

- imio.schedule 2.1.0 (2023-12-26)

    - Underline close due dates [URB-2515]
      [ndemonte]


2.6.27 (2023-12-12)
-------------------

- Products.urban 2.6.20 (2023-12-12)

    Bug fixes:

    - Fix street number with specia character in unicode
      [jchandelle] (URB-2948)


2.6.26 (2023-12-04)
-------------------

- Products.urban 2.6.19 (2023-12-04)

    Bug fixes:

    - Fix an issue with Products.ZCTextIndex that was interpreting `NOT` as token instead of a word for notary letter references
      [mpeeters] (MURBARLA-25)


2.6.25 (2023-11-23)
-------------------

- Products.urban 2.6.18 (2023-11-23)

    Bug fixes:

    - Add `fix_schedule_config` external method ta fix class of condition objects
      [mpeeters] (SUP-33739)


2.6.24 (2023-11-16)
-------------------

- Products.urban 2.6.17 (2023-11-16)

    Bug fixes:

    - Adapt opinion request worklflow to bypass guard check for managers
      [mpeeters] (SUP-33308)

    Internal:

    - Provide getFirstAcknowledgment method
      [fngaha] (SUP-32215)

- Add a script to get/set css resource order [URB-2930]
  [mpeeters]


2.6.23 (2023-11-06)
-------------------

- Products.urban 2.6.16 (2023-11-06)

    Bug fixes:

    - Fix serializer to include disable street in uid resolver
      [jchandelle] (MURBMSGA-37)
    - Fix street search to include disable street
      [jchandelle] (URB-2696)

- urban.restapi 1.0.0b4 (2023-11-06)

    - Fix street search to include disable street
      [jchandelle]


2.6.22 (2023-10-12)
-------------------

- Products.urban 2.6.15 (2023-10-12)

    Internal:

    - Fix tests
      [mpeeters] (URB-2855)
    - Improve performances for add views
      [mpeeters] (URB-2903)


2.6.21 (2023-09-19)
-------------------

- collective.archetypes.select2 1.0a2 (2023-09-19)

    - Fix an issue when some data are encoded in utf8 [SUP-32523]
      [mpeeters]

- urban.restapi 1.0.0b3 (2023-09-19)

    - Add imio.restapi dependency
      [jchandelle]

    - Adapt street retrieval key [SUP-31682]
      [jchandelle]


2.6.20 (2023-09-13)
-------------------

- Products.urban 2.6.14 (2023-09-13)

    Bug fixes:

    - Avoid an error if a vocabulary value was removed, instead log the removed value and display the key to the user
      [mpeeters] (SUP-32338)

    Internal:

    - Reduce logging for sql queries
      [mpeeters] (URB-2788)
    - Fix tests
      [mpeeters] (URB-2855)

- Upgrade requests and dependencies to fix issue with new certificates [URB-2855]


2.6.19 (2023-09-05)
-------------------

- Products.urban 2.6.13 (2023-09-05)

    Bug fixes:

    - Move catalog import in urban type profile
      [jchandelle] (URB-2868)
    - Fix facet config xml
      [jchandelle] (URB-2870)

- collective.faceted.task 1.0.2 (2023-09-05)

    - Fix facet config xml on new urban install [URB-2870]
      [jchandelle]

- collective.faceted.datewidget 1.0.1 (2023-09-05)

    - Fix widget vocabulary to be compatible with new requirements from eea.facetednavigation [URB-2868, URB-2870]
      [jchandelle]


2.6.18 (2023-09-01)
-------------------

- Products.urban 2.6.12 (2023-09-01)

    Bug fixes:

    - Fix new urban instance install
      [jchandelle] (URB-2868)
    - Fix facet xml configuration
      [jchandelle] (URB-2870)

- imio.schedule 2.0.2 (2023-09-01)

    - Add specificity to upgradestep check [URB-2868]
      [jchandelle]

- collective.faceted.task 1.0.1 (2023-09-01)

    - Fix new urban instance install [URB-2868, URB-2870]
      [jchandelle]


2.6.17 (2023-08-29)
-------------------

- Products.urban 2.6.11 (2023-08-29)

    Bug fixes:

    - Fix icon tag in table
      [jchandelle] (SUP-31983)

- Increase cron tick to 30 minutes (1800 seconds) [URB-2873]
  [mpeeters]


2.6.16 (2023-08-28)
-------------------

- Products.urban 2.6.10 (2023-08-28)

    Bug fixes:

    - Avoid an error if a task was not correctly removed from catalog
      [mpeeters] (URB-2873)


2.6.15 (2023-08-27)
-------------------

- Products.urban 2.6.9 (2023-08-27)

    Bug fixes:

    - Fix UnicodeDecodeError on getFolderManagersSignaletic(withGrade=True)
      [fngaha] (URB-2871)

- Add `plone.app.ldap` as a default dependency for instances that requires ldap [URB-2872]
  [mpeeters]


2.6.14 (2023-08-24)
-------------------

- Products.urban 2.6.8 (2023-08-24)

    Bug fixes:

    - fix select2 widget on folder manager
      [jchandelle] (SUP-31898)
    - Fix opinion schedules assigned user column
      [mpeeters] (URB-2819)

- plonetheme.imioapps 2.43 (2023-08-24)

    - Fix document generation actions on dashboard for urban [URB-2863]
      [mpeeters]
    - Fix faceted autocomplete widget width in urban [URB-2866]
      [jchandelle]
    - Removed styling rule for `.tooltipster-base img` as image `height/width`
      is now forced to `16px` in `collective.iconifiedcategory`.
      [gbastien]

- plonetheme.imioapps 2.42 (2023-07-07)

    - `get_state_infos` was moved from `imio.helpers.content` to
      `imio.helpers.workflow`, adapted import accordingly.
      [gbastien]

- plonetheme.imioapps 2.41 (2023-06-27)

    - Style table header the same way for HTML tables and DX/AT datagrid fields.
      [gbastien]

- imio.prettylink 1.21 (2023-08-24)

    - Adapted call to `imio.helpers.cache.obj_modified` as parameter `asstring=False`
      was removed, we just use the default result type that is `float`.
      [gbastien]

- imio.actionspanel 1.63 (2023-08-24)

    - Use `uid_catalog` if available for delete by uid view [SUP-31827]
      [mpeeters]

- imio.dashboard 2.12 (2023-07-07)

    - `get_transitions` was moved from `imio.helpers.content` to `imio.helpers.workflow`.
      [gbastien]

- imio.dashboard 2.11 (2023-03-22)

    - Changes for WCA compatibility.
      [odelaere]

- imio.helpers 0.74 (2023-08-24)

    - Fixed `cache.obj_modified` when checking annotations, take care that `_p_mtime`
      is not changed on `__annotations__` when a value changes in a stored annotation
      that is a `PersistentMapping`.
      Also removed parameter `asstring=False`, when `asdatetime=False`, returned
      value is float which is convenient to be used in a cachekey.
      [gbastien]
    - Add `catalog` parameter on `content.uuidsToObjects`, `content.uuidsToObject`,
      `content.uuidsToCatalogBrains` and `uuidsToCatalogBrain` to allow query on
      other catalogs (e.g. uid_catalog)
      [mpeeters]

- imio.helpers 0.73 (2023-07-20)

    - Be more defensive in `content.get_user_fullname`, in some case, a userid
      is found in `mutable_properties` but there is no properties associated with it.
      [gbastien]
    - Improved `transmogrifier.clean_value` giving a replacement value
      [sgeulette]

- imio.helpers 0.72 (2023-07-12)

    - In `submitFormHelperOnsuccessDefault` JS function, only manage `blob` if
      `content-type` is `application/xxx`.
      [gbastien]
    - Added `content.sort_on_vocab_order` that will sort a list of `values`
      respecting a given `vocabulary` terms order. This relies on `sort_by_indexes`
      from `imio.pyutils` that is now a dependency.
      [gbastien]

- imio.helpers 0.71 (2023-07-07)

    - Modified `transmogrifier.relative_path` to add option to keep leading slash
      (True by default).
      [sgeulette]
    - In `content.get_user_fullname`, if `fullname` not found at the end,
      finally fallback to `portal_membership.getMemberInfo`, this is sometimes
      necessary when using LDAP.
      [gbastien]
    - Removed backward compatible imports for `get_state_infos`, `get_transitions`
      and `do_transitions` moved from `content` to `workflow`.
      [gbastien]

- imio.helpers 0.70 (2023-06-21)

    - Added `security.check_zope_admin` (moved from `Products.CPUtils`).
      [gbastien]
    - Improved `transmogrifier.filter_keys`
      [sgeulette]
    - Added `workflow.update_role_mappings_for` helper to update WF role mappings
      for a given object.
      [gbastien]

- imio.helpers 0.69 (2023-05-31)

    - Monkeypatch `CatalogTool._listAllowedRolesAndUsers` to add `ram.cache` decorator.
      [gbastien]

- imio.helpers 0.68 (2023-05-12)

    - Added `split_text` in transmogrifier module.
      [sgeulette]
    - Added `workflow.get_leading_transitions` that will return every WF transitions
      leading to a given `state_id`.
      [gbastien]

- imio.helpers 0.67 (2023-03-29)

    - Added `clean_value`, `correct_path`, `filter_keys`, `get_obj_from_path` in transmogrifier module.
      [sgeulette]
    - Added `key_val`, `pool_tuples`, `str_to_date` in transmogrifier module.
      [sgeulette]
    - Renamed `text_int_to_bool` to `str_to_bool`
      [sgeulette]

- imio.pyutils 0.30 (2023-07-24)

    - Added `system.read_recursive_dir` to get files recursively (with relative or full name).
      [sgeulette]

- imio.pyutils 0.29 (2023-05-12)

    - Improved `utils.all_of_dict_values` to include optionally a label.
      [sgeulette]
    - Added `setup_logger` to modify a given logger independently
      [sgeulette]
    - Added `full_path` to prefix filename with path if necessary
      [sgeulette]

- imio.pyutils 0.28 (2023-03-29)

    - Added `utils.one_of_dict_values` that gives the first non empty value of a list of keys.
      [sgeulette]
    - Added `utils.all_of_dict_values` that returns a not empty values list from a dict following a keys list
      [sgeulette]

- imio.pyutils 0.27 (2023-02-27)

    - Added `utils.sort_by_indexes` that will sort a list of values
      depending on a list of indexes.
      [gbastien]

- imio.pyutils 0.26 (2022-12-12)

    - Added `stop` to print error and exit.
      [sgeulette]

- imio.pyutils 0.25 (2022-09-16)

    - Added `get_git_tag`.
      [sgeulette]

- imio.pyutils 0.24 (2022-08-19)

    - Added `utils.time_start` and `utils.time_elapsed` to print elapsed time from start.
      Intended to be easily used when debugging...
      [sgeulette]


2.6.13 (2023-08-14)
-------------------

- Products.urban 2.6.7 (2023-08-14)

    Bug fixes:

    - Hide old document generation links viewlet
      [mpeeters] (URB-2864)

- imio.pm.wsclient 1.18 (2023-08-14)

    - Fix an issue when there is a form instead of `onclick` attribute on input buttons
      [mpeeters]


2.6.12 (2023-08-10)
-------------------

- Products.urban 2.6.6 (2023-08-10)

    Bug fixes:

    - Fix an issue with autocomplete view results format that was generating javascript errors
      [mpeeters] (SUP-31682)


2.6.11 (2023-08-10)
-------------------

- eea.jquery 11.3 - (2021-11-01)

    * Change: Explicitly load zcml of dependencies, instead of using includeDependencies
      [avoinea]

- eea.facetednavigation 14.8.1 (2023-08-10)

    * Fix displayed value for autocomplete widget
      [mpeeters]

- eea.facetednavigation 14.8 - (2022-09-15)

    * Change: Add support for AJAX filtering with multiselect widget
      [avoinea]
    * Cleanup: Remove hard-coded message on ajax error
      [avoinea]
    * Bug fix: SEO improvments
      [avoinea]

- eea.facetednavigation 14.7 - (2021-10-29)

    * Change: Release community contrib
      [avoinea]

- eea.facetednavigation 14.6 - (2021-07-19)

    * Change: Make Alphabetic Widget countable again
      [avoinea]

- collective.fingerpointing 1.8.2 (2020-03-16)

    - Fix typo in French translation.
      [laulaz]

    - In ``workflow_logger`` display full path of object instead just object id.
      [gbastien]


- collective.fingerpointing 1.8.1 (2019-11-22)

    - Do not fail running ``plone-compile-resources`` together with fingerpointing installed in Plone 5.2.
      [jensens]

    - Completed french translations.
      [gbastien]

- collective.fingerpointing 1.8 (2018-10-11)

    - Avoid ``TypeError`` when View Audit Log (fixes `#91 <https://github.com/collective/collective.fingerpointing/issues/91>`_).
      [jianaijun]

    - Update Chinese Simplified translation.
      [jianaijun]

- collective.fingerpointing 1.7 (2018-04-23)

    - Drop support for Plone 5.0.
      [hvelarde]

    - Avoid ``ComponentLookupError`` when adding a Plone site (fixes `#85 <https://github.com/collective/collective.fingerpointing/issues/85>`_).
      [hvelarde]

    - Do not fail while logging uninstall profile information.
      [hvelarde]

    - Fix uninstall of control panel configlet under Plone 5.1.
      [hvelarde]

- collective.fingerpointing 1.6 (2018-03-28)

    - Avoid ``TypeError`` on PAS events (fixes `#78 <https://github.com/collective/collective.fingerpointing/issues/78>`_).
      [hvelarde]

- collective.fingerpointing 1.6rc2 (2018-03-22)

    - Fix profile version number.
      [hvelarde]

- collective.fingerpointing 1.6rc1 (2018-03-22)

    - Update i18n, Brazilian Portuguese and Spanish translations.
      [hvelarde]

    - Code clean up and refactor, avoid ``UnicodeEncodeError`` on registry subscriber (refs. `#74 <https://github.com/collective/collective.fingerpointing/issues/74>`_).
      [hvelarde]

    - Log Generic Setup profile imports; this is useful to audit add-on installs/uninstalls (implements `#32 <https://github.com/collective/collective.fingerpointing/issues/32>`_).
      [hvelarde]

    - Do label `Size` translatable, completed french translations.
      [gbastien]

- collective.fingerpointing 1.5rc1 (2017-11-24)

    - Update i18n, Brazilian Portuguese, German and Spanish translations.
      [hvelarde, jensens]

    - Lock-file is now container save and it's close more robust.
      [jensens]

    - Refactor logger module in order to improve testability.
      [jensens]

    - Add search on audit logs and pagination (implements `#17 <https://github.com/collective/collective.fingerpointing/issues/17>`_).
      [jensens]

- imio.schedule 2.0.1 (2023-08-01)

    - Fix order of upgrade steps [URB-2627]
      [mpeeters]

- collective.documentgenerator 3.40 (2023-08-01)

    - Add `DOCUMENTGENERATOR_LOG_PARAMETERS` environment variable that can be used to log request form parameters with
      collective.fingerpointing.
      [mpeeters]

- collective.documentgenerator 3.39 (2023-06-26)

    - Removed `utils.safe_encode`, imported it from `imio.helpers.content`.
      [gbastien]


2.6.10 (2023-07-27)
-------------------

- Products.urban 2.6.5 (2023-07-27)

    Bug fixes:

    - Avoid errors on inexpected values on licences and log them
      [mpeeters] (SUP-31554)
    - Fix translation for road adaptation vocabulary values
      [mpeeters] (URB-2575)
    - Avoid an error if a vocabulary does not exist, this can happen when multiple upgrade steps interract with vocabularies
      [mpeeters] (URB-2835)

- collective.eeafaceted.collectionwidget 1.16 (2023-07-27)

    - Use default value if available and if there is no parameter in request
      [mpeeters]
    - Fix for Python 3 compatibilty
      [mpeeters]


2.6.9 (2023-07-24)
------------------

- urban.restapi 1.0.0b2 (2023-07-24)

    - Fix multiresult in street search with exact match [URB-2696]
      [jchandelle]

- Products.urban 2.6.4 (2023-07-24)

    New features:

    - Add parameter to autocomplete to search with exact match
      [jchandelle] (URB-2696)

    Bug fixes:

    - Fix an issue with some urban instances with lists that contains empty strings or `None`
      [mpeeters] (URB-2575)
    - Fix inspection title
      [jchandelle] (URB-2830)
    - Add an external method to set profile version for Products.urban
      [mpeeters] (URB-2835)

2.6.8 (2023-07-19)
------------------

- Fix an issue with standard config [INFRA-5187]
  [mpeeters]


2.6.7 (2023-07-18)
------------------

- Products.urban 2.6.3

    - Add missing translations [URB-2823]
      [mpeeters, anagant]

    - Fix different type of vocabulary [URB-2575]
      [jchandelle]

    - Change NN field position [SUP-27165]
      [jchandelle]

    - Add Couple to Preliminary Notice [URB-2824]
      [ndemonte]

    - Fix Select2 view display [URB-2575]
      [jchandelle]

    - Provide getLastAcknowledgment method for all urbancertificates [SUP-30852]
      [fngaha]

    - Fix encoding error [URB-2805]
      [fngaha]

    - Add a explicit dependency to collective.exportimport
      [mpeeters]

    - Cadastral historic memory error [SUP-30310]
      [sdelcourt]

    - Add option to POST endpoint when creating a licence to disable check ref format [SUP-31043]
      [jchandelle]


2.6.6 (2023-07-11)
------------------

- Fix big.bang init with mountpoint [URB-2803]
  [mpeeters]


2.6.5 (2023-07-11)
------------------

- Include collective.big.bang [URB-2803]
  [mpeeters]

- Add experimental.gracefulblobmissing for development
  [mpeeters]

- Cleanup in buildout configuration files
  [mpeeters]


2.6.4 (2023-07-05)
------------------

- collective.faceted.task 1.0.0 (2023-07-05)

    - Do not escape z3c.table column title
      [sdelcourt, mpeeters]


2.6.3 (2023-07-04)
------------------

- Products.urban 2.6.2 (2023-07-04)

    - Explicitly include `urban.restapi` zcml dependency [URB-2790]
      [mpeeters]

- Pin appnope to `0.1.3`
  [mpeeters]

- Remove `plone.restapi` from buildout eggs
  [mpeeters]

- Add an explicit zcml dependency to `Products.urban` [URB-2790]
  [mpeeters]


2.6.2 (2023-07-04)
------------------

- Products.urban 2.6.1 (2023-07-04)

    - Fix zcml for migrations
      [mpeeters]


2.6.1 (2023-07-04)
------------------

- Fix pyrsistent version for collective.exportimport [URB-2627]
  [mpeeters]


2.6.0 (2023-07-03)
------------------

- Products.urban 2.6.0 (2023-07-03)

    - Fix `hidealloption` and `hide_category` parameters for dashboard collections
      [mpeeters]

    - Fix render of columns with escape parameter
      [mpeeters, sdelcourt]

    - Avoid a traceback if an UID was not found for inquiry cron [URB-2721]
      [mpeeters]

    - Migrate to the latest version of `imio.dashboard`
      [mpeeters]

- imio.schedule 2.0.0 (2023-07-03)

    - Migrate to use `collective.eeafaceted.collectionwidget` [URB-2627]
      [mpeeters]

- collective.eeafaceted.batchactions 1.11 (2022-05-06)

    - Avoided exception when referer url contains non ascii char.
      [sgeulette]

- collective.eeafaceted.batchactions 1.10 (2022-02-10)

    - Corrected UnicodeDecodeError on transition title.
      [sgeulette]

- collective.eeafaceted.batchactions 1.9 (2021-12-06)

    - Checked permission on context (in ContactBaseBatchActionForm).
      [sgeulette]

- collective.eeafaceted.batchactions 1.8 (2021-07-16)

    - Highlight message about number of elements that will be updated
      by the action on the popup.
      [gbastien]

- collective.eeafaceted.batchactions 1.7 (2021-07-16)

    - Adapted code to be able to display several tables on same page
      (and so several batchactions viewlets):
      - Added possibility to define the name of the `CheckBoxColumn`
        (still `select_item` by default);
      - Introduce idea of section for the viewlet and the batch actions so it is
        possible to display different actions on different viewlets or different
        views of same context.
      [gbastien]
    - Added method `BaseBatchActionForm._final_update` called when every other
      `update` methods have been called.
      [gbastien]
    - Added `BaseBatchActionForm.apply_button_title` attribute to formalize
      management of `apply` button title, that will be `Apply` by default but that
      may be changed to fit the current batch action.
      [gbastien]
    - Added `DeleteBatchActionForm` a delete elements batch action.
      [gbastien]
    - Require `plone.formwidget.masterselect<2.0.0` as it is only for `Plone5.2+/Py3`.
      [gbastien]

- collective.eeafaceted.batchactions 1.6 (2020-12-21)

    - After action applied, do not reload the entire page,
      just reload the current faceted results.
      [gbastien]
    - Use `CheckBoxFieldWidget` instead `SelectFieldWidget` to manage labels to
      (un)select in `LabelsBatchActionForm` to avoid manipulation with
      `CTRL+click` for selection. Adapted and rationalized translations.
      [gbastien]
    - Add a `collective.fingerpointing` entry when applying action to know
      which action was applied on how much elements.
      [gbastien]

- collective.eeafaceted.batchactions 1.5 (2020-04-23)

    - Make sure elements are treated in received `uids` order. Need to rely on
      `imio.helpers` to use `content.uuidsToCatalogBrains(ordered=True)`.
      [gbastien]

- collective.eeafaceted.batchactions 1.4 (2019-11-25)

    - Added view to change labels. (button is not added)
      [sgeulette]
    - Added base view to change a collective.contact.widget field.
      [sgeulette]

- collective.eeafaceted.batchactions 1.3 (2019-05-16)

    - Moved method `browser.views.brains_from_uids` to `utils`, added helper method
      `utils.listify_uids` that turns the data uids that is a string with each UID
      separated by a comma into a real python list.
      [gbastien]
    - Display number of elements affected by action in the batch action form description.
      [gbastien]

- collective.eeafaceted.batchactions 1.2 (2019-03-08)

    - Added weight attribute on batch action forms to order them.
      [sgeulette]
    - Improved brains_from_uids
      [sgeulette]
    - Added utils method
      [sgeulette]

- collective.eeafaceted.batchactions 1.1 (2018-08-31)

    - Don't apply changes if form errors
      [sgeulette]

- collective.eeafaceted.batchactions 1.0 (2018-06-20)

    - Moved js variables to `collective.eeafaceted.z3ctable`.
      [gbastien]

- collective.eeafaceted.z3ctable 2.19 (2023-02-27)

    - Extended JS function `toggleCheckboxes` to pass the select/unselect checkbox
      as first parameter and trigger the click event when checkboxes checked or unchecked.
      This changes nothing here but makes this function more useable in other contexts.
      [gbastien]
    - JS function `preventDefaultClickTransition` was renamed to
      `preventDefaultClick` in `imio.actionspanel>=1.62`.
      [gbastien]
    - Do not break in `I18nColumn` when translating a string with special chars.
      [gbastien]

- collective.eeafaceted.z3ctable 2.18 (2022-06-14)

    - Added `BaseColumn.escape = True` so content is escaped.
      Manage escape manually for the `TitleColumn`,  `VocabularyColumn` and the
      `AbbrColumn`, set it to `False` for `CheckBoxColumn`, `ElementNumberColumn`
      and `ActionsColumn` that are entirely generated, set it to `False` for
      `PrettyLinkColumnNothing` as `imio.prettylink` manages it itself.
      [gbastien]

- collective.eeafaceted.z3ctable 2.17 (2022-05-13)

    - Doing an unrestricted object get to increase performance.
      [sgeulette]

- collective.eeafaceted.z3ctable 2.16 (2022-01-03)

    - Added debug mode when displaying results, this will display the time to
      render each cell, each column (total of every cells) and a global table total.
      Just add `debug=true` to the URL
      [gbastien]

- collective.eeafaceted.z3ctable 2.15 (2021-11-08)

    - Renamed parameter passed to `PrettyLinkWithAdditionalInfosColumn.getPrettyLink`
      from `item` to `obj` as it is actually the `obj` that is received and not the `item`.
      [gbastien]
    - Added attribute `PrettyLinkWithAdditionalInfosColumn.ai_included_fields`,
      by default it displayed every non empty fields, with this parameter it is
      possible to select which fields to display.
      [gbastien]

- collective.eeafaceted.z3ctable 2.14 (2021-07-16)

    - Fixed the `CheckBoxColumn`, add a name to the select all/nothing checkbox so
      it is possible to have several checkbox columns (on same table or when
      displaying several tables on same page).
      [gbastien]

- collective.eeafaceted.z3ctable 2.13 (2021-01-06)

    - Added possibility to define a `header_help` message that will be displayed
      when hovering header title.
      [gbastien]
    - Added `<label>` tag around input for the `CheckBoxColumn` so it can be syled
      to ease checkbox selection on click.
      [gbastien]

- collective.eeafaceted.z3ctable 2.12 (2020-10-02)

    - In `PrettyLinkWithAdditionalInfosColumn`, use IDataManager to get widget value.
      [gbastien]

- collective.eeafaceted.z3ctable 2.11 (2020-08-18)

    - Render `DataGridField` in `PrettyLinkWithAdditionalInfosColumn` vertically.
      [gbastien]
    - Bugfix in `PrettyLinkWithAdditionalInfosColumn`, sometimes the widget's
      context was the previous row object.
      [gbastien]
    - Added parameter `PrettyLinkWithAdditionalInfosColumn.simplified_datagridfield`
      and set it to `False` by default.
      [gbastien]
    - Moved `MemberIdColumn.get_user_fullname` out of `MemberIdColumn` so it can be
      easily used from outside.
      [gbastien]
    - Added `PrettyLinkWithAdditionalInfosColumn.ai_extra_fields`, that
      let's include extra data not present in schema, by default this will include
      `id`, `UID` and `description`.
      [gbastien]

- collective.eeafaceted.z3ctable 2.10 (2020-05-08)

    - In `PrettyLinkWithAdditionalInfosColumn`, removed to setup around current URL
      that was necessary for displaying image and files correctly but instead,
      require `plone.formwidget.namedfile>=2.0.2` that solves the problem.
      [gbastien]

- collective.eeafaceted.z3ctable 2.9 (2020-02-25)

    - Ignored EMPTY_STRING in VocabularyColumn
      [sgeulette]

- collective.eeafaceted.z3ctable 2.8 (2020-02-06)

    - Managed correctly a field not yet set.
      [sgeulette]
    - In the `PrettyLinkWithAdditionalInfosColumn`, manage `description` manually
      as it is not present in the `@@view` widgets.
      Display it as any other fields if not empty.
      [gbastien]
    - Added IconsColumn
      [sgeulette]

- collective.eeafaceted.z3ctable 2.7 (2019-09-13)

    - In `columns.AbbrColumn`, make sure there is no `'` in tag title or it is not
      rendered correctly in the browser.
      [gbastien]

- collective.eeafaceted.z3ctable 2.6 (2019-09-12)

    - Fixed translation of `Please select at least one element.` msgid, it was
      still using the old domain `collective.eeafaceted.batchactions` from which
      the `select_row` column was reintegrated.
      [gbastien]
    - Optimized the `PrettyLinkWithAdditionalInfosColumn` speed :
      - the `view.update` is called one time and we store the view in the column
        so next rows may use it;
      - use `collective.excelexport` datagridfield exportable to render a
        `datagridfield` because widget rendering is way too slow...
      - added `collective.excelexport` as a dependency.
      [gbastien]

- collective.eeafaceted.z3ctable 2.5 (2019-08-02)

    - In `VocabularyColumn` and `AbbrColumn`, store the vocabularies instances
      under `_cached_vocab_instance` to avoid doing a lookup for each row.
      This does speed rendering a lot.
      [gbastien]

- collective.eeafaceted.z3ctable 2.4 (2019-03-28)

    - Fix Date column with SolR result
      [mpeeters]
    - Added `ExtendedCSSTable.table_id` and `ExtendedCSSTable.row_id_prefix` making
      it possible to have a CSS id on the table and for each rows.
      By default, we defined it for `FacetedTableView`, `table_id = 'faceted_table'`
      and `row_id_prefix = 'row_'`.
      [gbastien]
    - For `ColorColumn`, do not redefine the `renderHeadCell` method but use the
      `header` attribute as we return static content.
      [gbastien]
    - Added `BaseColumn.use_caching` attribute set to `True` by default that will
      avoid recomputing a value if it was already computed for a previous row.
      This needs to be managed by column and base `_get_cached_result` and
      `_store_cached_result` are defined on `BaseColumn`.
      Implementations are done for `DateColumn`, `VocabularyColumn` and `AbbrColumn`.
      [gbastien]

- collective.eeafaceted.z3ctable 2.3 (2018-12-18)

    - In `faceted-table-items.pt`, group `<span>` displaying number of results or
      no results under same `<div>` so it is easy to style.
      [gbastien]

- collective.eeafaceted.z3ctable 2.2 (2018-11-20)

    - Added `PrettyLinkWithAdditionalInfosColumn.ai_generate_css_class_fields`
      attribute to make it possible to specify fields we want to generate a
      CSS class for, depending on field name and value.  This is useful for
      applying custom CSS to a particular additional info field having a
      specific value.
      [gbastien]

- collective.eeafaceted.z3ctable 2.1 (2018-09-04)

    - Added `BooleanColumn` based on the `I18nColumn` that displays `Yes` or `No`
      depending on fact that value is `True` or `False`.
      [gbastien]
    - Added `PrettyLinkColumn` and `PrettyLinkWithAdditionalInfosColumn` columns
      based on soft dependency to `imio.prettylink`.
      [gbastien]
    - Added `ActionsColumn` column based on soft dependency to `imio.actionspanel`.
      [gbastien]
    - Added `RelationPrettyLinkColumn` column displaying a relation as a
      pretty link.
      [gbastien]
    - Moved overrides of `SequenceTable.renderRow` and `SequenceTable.renderCell`
      relative to being able to define CSS classes by `<td>` tag and depending on
      item value to a separated `ExtendedCSSTable class` so it can be reused by
      other packages.
      [gbastien]

- collective.eeafaceted.z3ctable 2.0 (2018-06-20)

    - Make widget compatible with `eea.facetednavigation >= 10.0`.
      This makes it no more compatible with older version.
      [gbastien]
    - Make package installable on both Plone4 and Plone5.
      [gbastien]
    - Reintegrated the `select_row` column from `collective.eeafaceted.batchactions`
      as it is useable by other Faceted packages.
      [gbastien]
    - Reintegrated js variables view that manages `no selected elements` message.
      [gbastien]

- collective.compoundcriterion 0.6 (2023-02-13)

    - Added `negative-previous-index` and `negative-personal-labels` default adapters.
      Rely on `imio.helpers`. Removed dependency on `unittest2`.
      [gbastien]

- collective.compoundcriterion 0.5 (2021-04-20)

    - Add Transifex.net service integration to manage the translation process.
      [macagua]
    - Add Spanish translation
      [macagua]

- collective.compoundcriterion 0.4 (2018-08-31)

    - When getting the adapter, if context is not the Collection, try to get real context
      following various cases.  This is the case when using Collection
      from plone.app.contenttypes.
      [gbastien]
    - Do not use a SelectionWidget to render the querystring widget as it does not
      exist anymore for plone.app.contenttypes Collection.
      Use the MultipleSelectionWidget.  This way finally we may select several
      filters to build the query.
      [gbastien]
    - When using 'not' in queries for ZCatalog 3, 'query' level must be replaced by 'not' in query dictionary.
      [sgeulette]

- collective.compoundcriterion 0.3 (2016-12-08)

    - Return clear message when a query format is not plone.app.querystring compliant.
      [gbastien]

- imio.prettylink 1.20 (2022-06-14)

    - Escape link content to avoid malicious behaviour.
      [gbastien]

- imio.prettylink 1.19 (2022-01-12)

    - Used now `imio.helpers.cache.obj_modified` in `getLink_cachekey` to include
      annotation change in modification date.
      [sgeulette]
    - Updated git fetch url
      [sgeulette]

- imio.prettylink 1.18 (2021-03-08)

    - Improve check for file when adding `@@download` in url.
      [laz, boulch]

- collective.behavior.talcondition 0.14 (2021-06-29)

    - Fix pypi broken package
      [boulch]

- collective.behavior.talcondition 0.13 (2021-06-29)

    - Add uninstall profile
      [boulch]
    - Add Plone6 compatibily
      [boulch]

- collective.behavior.talcondition 0.12 (2021-04-20)

    - Add Transifex.net service integration to manage the translation process.
      [macagua]
    - Add Spanish translation
      [macagua]
    - Do not consider the `archetypes.schemaextender` on Plone5.
      [gbastien]
    - Adapted code (except, implementer) to be Python3 compatible.
      [gbastien]
    - Added parameter `trusted=False` to `utils._evaluateExpression`, this will use
      a trusted expression handler instead the restricted python default.
      [gbastien]

- collective.behavior.talcondition 0.11 (2019-05-16)

    - Added parameter `raise_on_error` to `utils.evaluateExpressionFor` to raise an
      error when an exception occurs instead returning False.
      [gbastien]
    - Added method `TALCondition.complete_extra_expr_ctx` to the behavior to
      formalize the way to get `extra_expr_ctx` to avoid the `evaluate` method
      to be overrided.
      [gbastien]

- collective.behavior.talcondition 0.10 (2018-11-20)

    - Do not break if parameter `expression` passed to
      `utils._evaluateExpression` is None.
      [gbastien]

- collective.behavior.talcondition 0.9 (2018-10-12)

    - Added new parameter `error_pattern=WRONG_TAL_CONDITION` to
      `utils.evaluateExpressionFor` and underlying `utils._evaluateExpression` to
      be able to log a custom message in case an error occurs during
      expression evaluation.
      [gbastien]

- collective.behavior.talcondition 0.8 (2018-06-12)

    - Mark elements using behavior with `ITALConditionable` interface so it behaves
      like element using the AT extender.
      [gbastien]

- collective.behavior.talcondition 0.7 (2017-03-22)

    - Use CheckBoxWidget for `ITALCondition.roles_bypassing_talcondition` to ease
      selection when displaying several elements.
      [gbastien]

- collective.behavior.talcondition 0.6 (2016-01-12)

    - Added parameter `empty_expr_is_true` to utils._evaluateExpression than may be True
      or False depending that we want an empty expression to be considered True or False.
      Previous behavior is kept in utils.evaluateExpressionFor where an empty expression
      is considered True.  This avoid managing an empty expression in the caller method
      [gbastien]

- collective.behavior.talcondition 0.5 (2015-12-17)

    - Added method utils._evaluateExpression that receives an expression
      to evaluate, it is called by utils.evaluateExpressionFor.  This way, this
      method may evaluate a TAL expression without getting it from the `tal_condition`
      attribute on the context, in case we want to evaluate arbitrary expression
      [gbastien]

- imio.actionspanel 1.62 (2023-02-27)

    - Fixed rendering of error message when an exception occurs during a transition.
      [gbastien]
    - Added new action `renderOwnDeleteWithComments=False` when deleting an element
      a comment may be entered, the deletion including comment will appear in the
      history of the parent of the element that was deleted.
      [gbastien]
    - In JS function `deleteElement`, call event `ap_delete_givenuid` also when
      parameter `redirect=0`.
      [gbastien]

- imio.actionspanel 1.61 (2022-10-14)

    - Force by default redirect after transition just when use icons
      [fngaha]

- imio.actionspanel 1.60 (2022-02-04)

    - Added possibility to force refresh the page after a WF transition even if on a faceted.
      [gbastien]

- imio.actionspanel 1.59 (2022-01-24)

    - In `actions_panel_actions` displaying `object_buttons`, use the link_target
      defined on the action, only set it to `target="_parent"` if nothing defined
      on the action.
      [gbastien]

- imio.actionspanel 1.58 (2022-01-14)

    - Avoid init `member` in `__init__`, that can lead to member being `Anonymous`.
      [gbastien]
    - Fixed detection if transition triggered from faceted, use `has_faceted`
      from `imio.helpers`.
      [gbastien]
    - Define a with/height in CSS for icons so it can be reused by
      `collective.js.tooltipster` when it computes the size of the tooltipster.
      [gbastien]
    - Added CSS id with context `UID` to the `actions_panel` table.
      [gbastien]

- imio.actionspanel 1.57 (2021-11-08)

    - Whenever an error occurs in `ActionsPanelView.triggerTransition`, make sure
      we get the error in the returned portal message and log the full traceback
      in the Zope log.
      [gbastien]

- imio.actionspanel 1.56 (2021-09-09)

    - Fixed arrow used in message explaining when a transition is not triggerable.
      [gbastien]
    - Prevent double clicks when triggering a WF transition by disabling
      the link for 2 seconds.
      [gbastien]

- imio.actionspanel 1.55 (2021-06-04)

    - Implement method `show` when using async like it is already the case when not
      using async to know if viewlet must be shown.
      [gbastien]
    - Added `saveHasActions` call in actions_panel_add_content.pt.
      [sgeulette]
    - Fixed `actions_panel_arrows.pt` to display the arrows in a table so we avoid
      icons being one under others when there is not enough place to display it,
      actions have to be always on the same line.
      [gbastien]

- imio.actionspanel 1.54 (2021-04-26)

    - Fixed broken JS event on comment popup `Confirm` button to prevent default behavior,
      this probably leads to action not triggered from time to time on `Firefox`.
      [gbastien]

- imio.actionspanel 1.53 (2021-04-21)

    - Fixed `ActionsPanelView.getTransitions` check on transitions to confirm
      informations, do not consider that prefix of given transition to confirm is a
      `meta_type` but consider it as a `class name` as with `dexterity`, the
      `meta_type` is always the same an no more useable to discriminate content.
      [gbastien]
    - Added parameter `forceRedirectOnOwnDelete=False` to `ActionsPanelView.__call__`,
      when deleting an element, by default if current context is a faceted,
      the user is not redirected but the page is reloaded, if we are removing the
      page that holds the faceted then we need to redirect.
      [gbastien]
    - In JS function `deleteElement`, set `async:true` for the XHR request.
      [gbastien]
    - Fixed bug in Firefox not executing the JS `triggerTransition` XHR request when
      `async:true`, this was due to `preventDefaultClickTransition` not applied when
      using the `@@async_actions_panel` in the viewlet displaying actions,
      it was producing a `NS_BINDING_ERROR` because 2 click events were triggered.
      [gbastien]
    - When not using the `useIcons` mode (so when using viewlet displaying buttons),
      if no action at all, do not return an empty HTML table, just return nothing.
      This let's hide the entire viewlet when using the `@@async_actions_panel`.
      [gbastien]

- imio.actionspanel 1.52 (2021-01-26)

    - Fixed behavior of just reloading the faceted when deleting an element,
      this was broken because behavior between JS and python code changed and the
      user was redirected to the default dashboard.
      [gbastien]

- imio.actionspanel 1.51 (2020-12-07)

    - Added parameter `view_name="@@delete_givenuid"` to JS functions
      `confirmDeleteObject` and `deleteElement` so it is possible to call another
      view when deleting an element.
      It is also possible to avoid refresh and manage it manually.
      [gbastien]
    - Make sure table containing actions does not have any border especially on `<tr>`.
      [gbastien]

- imio.actionspanel 1.50 (2020-08-18)

    - Make CSS rule for `input[type="button"].notTriggerableTransitionButton` more
      specific so it is taken into account.
      [gbastien]
    - Fix message (tag title) displayed on a not triggerable WF transition when
      displayed as a button, the transition title was not included in the message.
      [gbastien]

- imio.actionspanel 1.49 (2020-06-24)

    - Fixed broken functionnality, when an action url was a `javascript` action,
      it was not always taken into account because tag <a> `href` was not disabled
      using `event.preventDefault()`.
      [gbastien]

- imio.actionspanel 1.48.1 (2020-05-26)

    - Requires `imio.helpers`.
      [gbastien]

- imio.actionspanel 1.48 (2020-05-26)

    - In `DeleteGivenUidView.__call__`, use `imio.helpers.content.uuidsToObjects`
      with parameter `check_contained_uids=True` to get the object to delete,
      so if not found querying with `UID` index, it will use the `contained_uids`
      index if it exists in the `portal_catalog`.
      [gbastien]

- imio.actionspanel 1.47 (2020-04-29)

    - Add Transifex.net service integration to manage the translation process.
      [macagua]
    - Add Spanish translation
      [macagua]
    - In `actions_panel_actions.pt`, added `<form>` around `<input>`
      to be able to use `overlays`.
      [gbastien]

- imio.actionspanel 1.46 (2020-02-18)

    - Added renderFolderContents section, rendered following flag and/or interface.
      [sgeulette]
    - In `views.AsyncActionsPanelView.__call__`, remove random value `'_' (ajax_load)`
      from `**kwargs` before calling the `@@actions_panel` or `ram_cached`
      `@@actions_panel.__call__` never work as kwargs are always different.
      [gbastien]

- imio.actionspanel 1.45 (2019-11-25)

    - Changed sections order.
      [sgeulette]

- imio.actionspanel 1.44 (2019-09-13)

    - By default, do not display the `Edit` action when calling
      `@@async_actions_panel`.
      [gbastien]

- imio.actionspanel 1.43 (2019-09-12)

    - Disabled first option of add content button list.
      [sgeulette]
    - Added apButtonSelect class on select button
      [sgeulette]
    - Do not link anymore showEdit to showIcons.
      Disabled by default showEdit in viewlet.
      Render edit as button too.
      [sgeulette]

- imio.actionspanel 1.42 (2019-06-28)

    - Store result of `ActionsPanelView.getTransitions` in `self._transitions` as
      it is called several times to make sure transitions are computed only one time.
      [gbastien]
    - In `ConfirmTransitionView`, store the actionspanel view instead instanciating
      it several times as call to `actionspanel.getTransitions` is cached on the
      actionspanel view.
      [gbastien]

- imio.actionspanel 1.41 (2019-06-07)

    - In `load_actions_panel JS function`, do not reload in case of error or the
      page is reloaded ad vitam.  Display an error message instead.
      [gbastien]
    - When using `string:` expressions, do not insert a blank space like
      `string: `` or it is kept once rendered.
      [gbastien]
    - Manage `IGNORABLE_ACTIONS` the same way `ACCEPTABLE_ACTIONS` so we filter out
      first every non relevant actions then we evaluate it.
      Removed management of `IGNORABLE_CATEGORIES` and `IGNORABLE_PROVIDERS`, we
      only keep `object_buttons` and providers `portal_actions/portal_types`.
      [gbastien]

- imio.actionspanel 1.40 (2019-05-16)

    - Fixed message `KeyError: 'confirm'` in Zope log when a transition is
      triggered on an element for which it is not available anymore
      (already triggered in another browser tab for example).  In this case,
      we just refresh the page.
      [gbastien]
    - Fix `saveHasActions` is not called when only untriggerable transitions.
      [gbastien]

- imio.actionspanel 1.39 (2019-03-27)

    - When showing actions and ACCEPTABLE_ACTIONS is defined, directly worked
      with those restricted set. Faster method.
      [sgeulette]
    - Added parameter ActionsPanelViewlet.async (set to False by default) to be
      able to render the actions panel viewlet asynchronously using a JS Ajax
      request.  Set every JS ajax request with async:false to be sure that screen
      is refreshed when state changed.
      [gbastien]
    - Disabled showOwnDelete when 'delete' is in acceptable actions
      [sgeulette]

- imio.actionspanel 1.38 (2019-01-31)

    - Install `collective.fingerpointing` as we rely on it.
      [gbastien]
    - By default, do not render the viewlet in overlays.
      [gbastien]

- imio.actionspanel 1.37 (2018-11-06)

    - Use safely unicoded transition title.
      [sgeulette]

- imio.actionspanel 1.36 (2018-08-22)

    - Moved `views._redirectToViewableUrl` logic to `utils.findViewableURL` so it
      can be used by external code.
      [gbastien]
    - Don't nullify margin of actionspanel-no-style-table.
      [sgeulette]

- imio.actionspanel 1.35 (2018-05-22)

    - In `triggerTransition`, do not only catch `WorkflowException` as raised error
      could be of another type.
      [gbastien]
    - When an error occurs during a workflow transition, make sure we
      `transaction.abort()` or `review_state` is changed nevertheless.
      [gbastien]

- imio.actionspanel 1.34 (2018-04-20)

    - Use a real arrow character `🡒` instead `->` when building the transition not
      triggerable icon help message.
      [gbastien]
    - Fixed call to unexisting method `actionspanel_view._gotoReferer()` when
      cancelling transition confirmation popup (only happens if popup is not
      correctly opened as an overlay).
      [gbastien]

- imio.actionspanel 1.33 (2018-03-19)

    - Rely on imio.history IHContentHistoryView.show_history to know if the history
      icon must be shown.  We need imio.history >= 1.17.
      [gbastien]

- imio.dashboard 2.10 (2022-10-25)

    - Adapts generationlink viewlet to last `collective.documentgenerator` last changes.
      [sdelcourt]

- imio.dashboard 2.9 (2022-01-07)

    - Fixed setup functions changing state of created elements, use
      `imio.helpers.content.get_transitions` instead `portal_workflow.getTransitionsFor`.
      [gbastien]

- imio.dashboard 2.8 (2020-08-18)

    - Enable `PloneGroupUsersGroupsColumn` in dashboards displaying organizations.
      [gbastien]

- imio.dashboard 2.7 (2020-05-08)

    - Use `OrgaPrettyLinkWithAdditionalInfosColumn` instead `PrettyLinkColumn`
      in dashboards displaying persons and held_positions.
      [gbastien]

- imio.dashboard 2.6 (2019-05-16)

    - Use `OrgaPrettyLinkWithAdditionalInfosColumn` and `SelectedInPlonegroupColumn`
      in dashboards displaying organizations.
      [gbastien]

- imio.dashboard 2.5 (2019-03-28)

    - Fix an issue with SolR and combined indexes
      [mpeeters]
    - For `imio.dashboard.ContactsReviewStatesVocabulary`, take into account
      workflow of each contact portal_types (organization, person, held_position)
      as it can be different for each.
      [gbastien]
    - Add CSS class to `ContactPrettyLinkColumn` if content is an organization,
      so we have a different class for every elements and we can style specific
      content.  This needed to add soft dependency to `collective.contact.core`.
      [gbastien]
    - Corrected typo
      [sgeulette]

- imio.dashboard 2.4 (2019-01-25)

    - Keep order of migrated portlet
      [sgeulette]
    - Added projectspace type in migration.
      [sgeulette]
    - Pinned products
      [sgeulette]
    - Fixed test for fingerpointing
      [sgeulette]

- imio.dashboard 2.3 (2018-12-04)

    - Added translations for `Add contacts` icons.
      [gbastien]

- imio.dashboard 2.2 (2018-11-29)

    - Fixed failing migration because unexisting attribute `exclude_from_nav`
      was migrated with the parent's value that is an instancemethod and it crashed
      the transaction during commit because it can not be serialized.
      [gbastien]
    - Completelly removed ActionsColumn as it was moved to
      `collective.eeafaceted.z3ctable` previously.
      [gbastien]
    - Moved CachedCollectionVocabulary to collective.eeafaceted.collectionwidget, now named
      `collective.eeafaceted.collectionwidget.cachedcollectionvocabulary`.
      Moved also dashboard collection related events.
      [sgeulette]
    - Migration: secure attribute get in DashboardPODTemplateMigrator.
      Include portal portlet migration.
      [sgeulette]
    - Added `setuphandlers.add_orgs_searches` that adds dashboards for
      `collective.contact.core` on the `/contacts directory`.
      [gbastien]

- imio.dashboard 2.1 (2018-09-04)

    - Added back imio.dashboard.js file to remove faceted spinner
      and speed up faceted fade speed.
      [gbastien]
    - Added migrator `DashboardPODTemplateMigratorWithDashboardPODTemplateMetaType`
      as due to missing migration to 0.28 where `DashboardPODTemplate meta_type`
      was changed from `DashboardPODTemplate` to `Dexterity Item`, we may have
      `DashboardPODTemplate` created with different meta_types that is still
      cataloged.  This way we manage both cases.
      [gbastien]
    - The `actions` column was moved to `collective.eeafaceted.z3ctable`.
      [gbastien]

- imio.dashboard 2.0 (2018-06-21)

    - Change JS `Faceted` options in the `ready` function so we are sure that
      Faceted exists.
      [gbastien]
    - Rely on `collective.eeafaceted.dashboard` to move to Plone5.  Dashboard
      functionnalities working on Plone5 are now moved to this package we are
      relying on.  Needs `eea.facetednavigation` >= 10.0.
      [gbastien]

- imio.dashboard 1.7 (2018-05-25)

    - Moved some methods to collective.eeafaceted.collectionwidget:
      _get_criterion, getCollectionLinkCriterion, getCurrentCollection
      [sgeulette]
    - Consider other view than "facetednavigation_view" as outside faceted.
      [sgeulette]

- imio.dashboard 1.6 (2018-05-03)

    - Do not rely on the `context.REQUEST` to get the `REQUEST` because context is a
      `ram.cached DashboardCollection` and `REQUEST` is not reliable.
      Use `getRequest` from `zope.globalrequest` to get the `REQUEST`.
      The `REQUEST` is set in `term.request` so it is directly available.
      [gbastien]

- imio.dashboard 1.5 (2018-04-23)

    - Invalidate `imio.dashboard.conditionawarecollectionvocabulary` vocabulary
      cache when a WF transition is triggered on a `DashboardCollection`.
      [gbastien]

- imio.dashboard 1.4 (2018-04-20)

    - Use `ram.cache` for the `imio.dashboard.conditionawarecollectionvocabulary`
      vocabulary.  This is user and closest faceted context relative and is
      invalidated when a `DashboardCollection` is modified.
      [gbastien]

- imio.dashboard 1.3 (2018-01-06)

    - Do not use CSS to manage contenttype icon,
      we have an icon_epxr on the portal_types.
      [gbastien]

- imio.dashboard 1.2 (2017-12-01)

    - Removed 'imiodashboard_js_variables.js' as it just translated the
      'no_selected_items' message and it is now in
      'collective.eeafaceted.batchactions' this package is relying on.
      [gbastien]

- imio.dashboard 1.1 (2017-11-24)

    - Added upgrade step that installs 'collective.eeafaceted.batchactions'.
      [gbastien]

- imio.dashboard 1.0 (2017-11-23)

    - Corrected icon path and added contenttype-dashboardpodtemplate style.
      [sgeulette]
    - Rely on 'collective.eeafaceted.batchactions', removed 'select_row' column
      that is already defined in 'collective.eeafaceted.batchactions'.
      [gbastien]

- imio.history 1.28 (2023-02-27)

    - Added possibility to display an event preview under the comment
      in the `@@contenthistory` view.
      [gbastien]
    - Make the `highlight_last_comment` functionnality generic, it was only used
      with WF history but now any history may be set `highlight_last_comment=True`.
      [gbastien]

- imio.history 1.27 (2022-06-14)

    - Added `safe_utils.py` that will only include safe utils.
      [gbastien]

- imio.history 1.26 (2022-03-08)

    - Fixed display of actor fullname in `@@historyview`.
      [gbastien]

- imio.history 1.25 (2022-03-07)

    - Optimized `@@contenthistory` view.
      [gbastien]

- collective.documentgenerator 3.38 (2022-12-12)

    - Added missing upgrade step after registry modification (`force_default_page_style_for_mailing`) in 3.36.
      [sgeulette]

- collective.faceted.datewidget 1.0.0 (2023-07-03)

    - upgrade to be compatible with eea.facetednavigation 10 and above
      [mpeeters]

- collective.eeafaceted.collectionwidget 1.15 (2023-07-03)

    - Ensure that parent can be displayed if `hide_category` is True and without category
      [mpeeters]
    - Add `hide_category` option (False by default) to add the possibility to hide category titles
      [mpeeters]

- collective.eeafaceted.collectionwidget 1.14 (2022-01-10)

    - Fixed `utils.getCurrentCollection`, when `collectionUID` retrieved from
      `facetedQuery` form value, we have a list of values.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.13 (2022-01-03)

    - Use an alias for `__call__` methods that use `ram.cache` in `vocabulary.py`
      this way, the key generated for the `ram.cache` storage is different.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.12 (2021-12-06)

    - Added `ram.cache` for `CollectionCategoryVocabulary` to avoid query at each
      request as query is using a `sort_on=getObjPositionInParent` which is very slow.
      [gbastien]
    - Override `DashboardCollection` query computation that by default in
      `plone.app.contenttypes` and `plone.app.querystring` will arbitrary add a `path`
      index in the query, and again, the `path` index is very slow and just not necessary.
      [gbastien]
    - Use unrestricted catalog query when possible.
      [gbastien]
    - Optimized the catalog query that compute the `number_of_items` counters.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.11 (2020-05-28)

    - Added `real_context` parameter to `CollectionVocabulary`.
      [sgeulette]
    - Use `ITALCondition` behavior to evaluate the `tal_condition` expression so
      `ITALCondition.complete_extra_expr_ctx` is taken into account.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.10 (2019-09-12)

    - Invalidate `collective.eeafaceted.collectionwidget.cachedcollectionvocabulary`
      if `portal_url` changed, this can be the case when application is accessed
      by same user from different URi.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.9 (2019-08-23)

    - Added parameter `raise_on_error=True` to `utils._get_criterion` so it will
      return `None` in case passed context is not a faceted context instead
      raising an error.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.8 (2019-08-13)

    - Do not store the collection object in `term.value` of vocabulary
      `CollectionVocabulary` because it can be ram cached
      (in `CachedCollectionVocabulary` for example) and ram caching methods
      returning objects is a bad idea.
      [gbastien]
    - Added `caching=True` parameter to `utils.getCurrentCollection` so it is
      computed one time by request for a given `faceted_context`.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.7 (2019-03-28)

    - Added parameter RenderTermView.compute_count_on_init, True by default that
      will do the collections count be computed when the widget is rendered. This
      makes it possible to disable it.
      [gbastien]
    - Fix an issue with the widget used in combination with collective.solr
      [mpeeters]
    - In `utils._updateDefaultCollectionFor` use `ICriteria.edit` to change value
      as it handles persistence instead doing it ourselves.
      After value is changed, trigger `FacetedGlobalSettingsChangedEvent`.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.6 (2019-01-03)

    - Avoid error when deleting site.
      [sgeulette]
    - Factorized code called in `widget.__call__` in `widget._initialize_widget`
      method so it is easy to call from outside.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.5 (2018-12-18)

    - Temporary fix to not crash in `KeptCriteria` adapter when managing daterange
      widget.  For now, if index is a `DateIndex` and values is a `list`,
      we do not keep criteria for it.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.4 (2018-11-29)

    - Migrate IFacetedNavigable criterias, replacing old vocabulary by
      `cachedcollectionvocabulary`.
      [sgeulette]
    - Added method `RenderCategoryView._get_category_template` to formalize how to
      get template used to display a term category.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.3 (2018-11-20)

    - Removed AT Collection creation from tests as it is not used and it fails
      because of a bug in plone.api==1.8.4.
      See https://github.com/plone/plone.api/pull/414
      [gbastien]
    - Define a `csscompilation` name for collection widget own CSS ressource.
      Do redefine as little as possible when including widget view/edit css/js into
      eea.facetednavigation existing bundles.
      [gbastien]
    - Moved CachedCollectionVocabulary from imio.dashboard, now named
      `collective.eeafaceted.collectionwidget.cachedcollectionvocabulary`.
      Moved dashboard collection related events.
      [sgeulette]

- collective.eeafaceted.collectionwidget 1.2 (2018-09-04)

    - Added translations for `Enabled?`.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.1 (2018-06-22)

    - Corrected bad release, include last code.
      [gbastien]

- collective.eeafaceted.collectionwidget 1.0 (2018-06-20)

    - Make widget compatible with `eea.facetednavigation >= 10.0`.
      This makes it no more compatible with older version.
      [gbastien]
    - Make package installable on both Plone4 and Plone5.
      [gbastien]
    - Rely on `plone.app.contenttypes` instead `plone.app.collection`.
      [gbastien]
    - Do not break to display the facetednavigation_view if no collection widget
      defined, it is the case when just enabling the faceted navigation on a new
      folder.
      [gbastien]
    - Added field `enabled` (default=True) on a DashboardCollection make it possible
      to disable it so it is no more displayed in the collection widget (portlet).
      We specifically do not use a workflow for DashboardCollection.
      [gbastien]

- collective.eeafaceted.collectionwidget 0.9 (2018-05-25)

    - Moved here some methods from imio.dashboard:
      _get_criterion, getCollectionLinkCriterion, getCurrentCollection
      [sgeulette]
    - facetednavigation_view override to manage default collection widget redirection
      [sgeulette]
    - Added portal attribute on category view.
      [sgeulette]

- collective.eeafaceted.collectionwidget 0.8 (2018-05-03)

    - Fix wrong release version 0.7.
      [gbastien]

- collective.eeafaceted.collectionwidget 0.7 (2018-05-03)

    - Removed useless parameter `query` from `CollectionVocabulary.__call__`.
      [gbastien]
    - Use `zope.globalrequest.getRequest` and not `context.REQUEST`
      to get the REQUEST.
      [gbastien]


2.5.5 (2023-07-03)
------------------

- Products.urban 2.5.4 (2023-07-03)

    - Change collection column name [URB-1537]
      [jchandelle]

    - Fix class name in external method fix_labruyere_envclassthrees [SUP-29587]
      [ndemonte]

- imio.schedule 1.9.0 (2023-07-03)

    - URB-1537 - Change collection column name
      [jchandelle]


2.5.4 (2023-06-29)
------------------

- urban.restapi 1.0.0b1 (2023-06-29)

    - Fix POST endpoint for event creation [URB-2730]
      [jchandelle]

    - Add utils for getting config object from a path
      [jchandelle]

    - Fix address query with parenthesis [URB-2696]
      [jchandelle]


2.5.3 (2023-06-26)
------------------

- Products.urban 2.5.3 (2023-06-23)

    - Add parcel and applicants contents to export content [URB-2733]
      [jchandelle]


2.5.2 (2023-06-22)
------------------

- Remove duplicated version for Products.urban
  [mpeeters]


2.5.1 (2023-06-15)
------------------

- Products.urban 2.5.2 (2023-06-15)

    - Fix tests and update package metadata
      [sdelcourt, mpeeters]

    - Add CSV import of recipients to an inquiry [URB-2573]
      [ndemonte]

    - Fix bound licence allowed type [SUP-27062]
      [jchandelle]

    - Add vat field to notary [SUP-29450]
      [jchandelle]

    - Change MultiSelectionWidget to MultiSelect2Widget [URB-2575]
      [jchandelle]

    - Add fields to legal aspect of generic licence [SUP-22944]
      [jchandelle]

    - Add national register number to corporation form [SUP-27165]
      [jchandelle]

    - Add an external method to update task delay [SUP-28870]
      [jchandelle]

    - Add external method to fix broken environmental declarations [SUP-29587]
      [ndemonte]

    - Fix export data with c.exportimport [URB-2733]
      [jchandelle]

- plonetheme.imioapps 2.40 (2023-06-15)

    - Add a red color to the denied status of divisions
      [fngaha]

- plonetheme.imioapps 2.39 (2023-03-29)

    - Fixed css to align multi select2 widget to the left.
      [sgeulette]

- URB-2733 add c.exportimport
  [jchandelle]
- Upgraded appy 1.0.15
  [fngaha]
- Use the Appy master while waiting for a new version to fix a mailing problem URB-2692
  [fngaha]
- Used appy 1.0.13 URB-2714
  [fngaha]
- Used collective.archetypes.select2 1.0a1 URB-2713
  [fngaha]
- Used collective.faceted.task 0.5 URB-2712
  [fngaha]
- Used collective.wfadaptations 1.1 URB-2711
  [fngaha]
- Used collective.z3cform.select2 1.4.1 URB-2710
  [fngaha]
- Used imio.dashboard 0.29 URB-2709
  [fngaha]
- Used imio.history 1.24 URB-2708
  [fngaha]
- Used imio.pm.locales 4.2b11 URB-2707
  [fngaha]
- Used imio.schedule 1.8 URB-2706
  [fngaha]
- Used imio.urban.core 0.1 URB-2705
  [fngaha]
- Used plone.app.contenttypes 1.1.9 URB-2704
  [fngaha]
- Used plonetheme.imioapps 2.38 URB-2703
  [fngaha]
- Used urban.restapi 1.0a1 URB-2702
  [fngaha]
- Used urban.vocabulary 1.0a2 URB-2700
  [fngaha]
- Updated Products.urban : Added 'retired' transition to 'deposit' and 'incomplete' states for codt_buildlicence_workflow
  [fngaha]
- Updated imio.urban.core : Improved the parcel rendering
  [fngaha]
- Updated Products.urban : Manage the display of licences linked to several applicants
  [fngaha]
- Updated Products.urban : Add an import step to activate 'announcementArticlesText' optional field
  [fngaha]
- Updated Products.urban : Allow to encode dates going back to 1930
  [fngaha]
