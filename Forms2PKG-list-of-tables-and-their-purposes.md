- m_disposable_contents:
Stores contents which should be seen as disposable by the script: Oracle Forms internal keywords which won't compile under Oracle database, and Oracle Forms internal triggers that can be set to be discarded on M_DISPOSABLE_FORM_TRG_LVL table. This list was based on a list of Oracle Forms 6i keywords.

- m_disposable_form_trg_lvl:
Custom settings for Oracle Forms PL/SQL triggers that can be discarded while reading Object List Report file(s). For example, an ON-ERROR trigger can be set to be discarded on form level but, for any reason, if the same trigger must be kept when found under data blocks or items, the same configuration applies here.

- m_form_keywords:
Stores all Oracle Forms properties in each language (see M_LANGUAGES table). Please notice some of these properties have internal names in common - for example, "Argumentos de Origem dos Dados de Consulta" (PT-BR), "Query Data Source Arguments" (US-EN) and "Argumentos de Origen de Datos de Consulta" (LA-ES) have the internal name "query_data_source_arguments" so all of them are read and processed the same way.

- m_form_keywords_values:
Contains how every property value should be translated. Every parameter has an internal value - for example, "ITEM DE EXIBIÇÃO" (PT-BR), "DISPLAY ITEM" (US-EN) and "ELEMENTO MOSTRADO" (LA-ES) have the internal name "display_item" so all of them are read and processed the same way.

- m_languages:
Currently stores three languages: american english, brazilian portuguese and latin american spanish. This can be expanded when new languages are added.

- m_load_form:
This table loads and processes your Object List Report file(s).

- m_load_form_block_relation:
Relationships between data blocks (block A has a relationship with block B).

- m_load_form_blocks_items:
For every form, all blocks and their items are here. Many, but not all, properties are retrieved and stored.

- m_load_form_custom_disposa:
Custom PL/SQL routines that can be automatically discarded while reading Object List Report file. By default, all "CHECK_PACKAGE_FAILURE", "CLEAR_ALL_MASTER_DETAILS" and "QUERY_MASTER_DETAILS" procedures are automatically discarded as they will have no purpose under generated packages.

- m_load_form_dispos_txt_typ:
A simple list of disposable content types.

- m_load_form_glob_syst_parm:
Stores all global, system and parameter variables found in Object List Report file(s).

- m_load_form_lines:
Contains loaded Object List Report file(s) in M_LOAD_FORM table separated in lines so they are read and processed.

- m_load_form_list_values:
Stores information about all LOVs.

- m_load_form_plsql_contents:
Contains every PL/SQL block inside loaded Object List Report file(s) - triggers, procedures, functions and packages.

- m_load_form_plsql_disc_rsn:
A simple list of reasons to automatically discard a PL/SQL code.

- m_load_form_plsql_params:
Parameters which are used for each PL/SQL block - especially useful to generate parameters for PL/SQL triggers which will be transformed into boolean functions during processing.

- m_load_form_record_groups:
Stores SQL queries used by LOVs.

- m_load_form_static_values:
Stores static values contained in radio groups, list items and static LOVs.

- m_load_form_trigger_types:
A simple list of trigger types.
