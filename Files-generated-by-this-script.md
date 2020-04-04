- (form).disposed_content.sql: lists all contents that were automatically disposed by the script for the reasons below.

1. all lines disposable: all lines read were considered disposable (because all lines are either oracle forms pl/sql routines or custom routines), so the routine was discarded.
2. all lines detected as disposable: all lines read were considered disposable because they called program unit(s) detected as disposable, so the routine was discarded.
3. custom oracle forms data block: this block was marked as disposable under custom configurations.
4. custom block trigger: this block trigger was marked as disposable under custom configurations.
5. custom block.item trigger: this item trigger was marked as disposable under custom configurations.
6. custom form trigger: this form trigger was marked as disposable under custom configurations.
7. custom program unit: this program unit was marked as disposable under custom configurations.
8. invalid trigger name: this trigger has an unrecognized name which does not run under oracle forms.

Example of "all lines disposable":

`BEGIN`
   `set_window_property ('W_SCHOOLS', window_state, maximize);`
   `go_block ('T_SCHOOL');`
   `execute_query;`
`END;`

This PL/SQL block of code has no way be transformed into an Oracle database package function, and this is why it is automatically discarded.

- (form).domain_table_values.sql: in case you have a domain table where you want to insert values being extracted from your form, you can perform your own changes and insert values extracted and listed here into your domain table.

- (form).oracle_apex_plsql_calls.sql: if you want to call your database package functions from Oracle APEX, this file makes it easier for you to call them as these calls are generated and saved here. Example:

`-- CALL: PKG_SCH0001.FN_PRE_INSERT_0001_B`
`DECLARE`
   `p_return boolean := NULL;`
   `p_prc_name varchar2(100) := 'fn_pre_insert_0001_b: ';`
   `p_msg_return varchar2(4000) := NULL;`

`BEGIN`
   `p_return := PKG_SCH0001.fn_pre_insert_0001_b (p_sch_id_0000342 => :P0000_ORACLE_APEX_PAGE_FIELD -- :T_SCHOOL.SCH_ID`
                                               `, p_msg_return =>     p_msg_return);`

   `if p_return != TRUE then`
      `APEX_ERROR.add_error (p_message => p_msg_return, p_display_location => 'INLINE_IN_NOTIFICATION');`
   `end if;`

`EXCEPTION`
   `when others then`
      `APEX_ERROR.add_error (p_message => 'Error ' || p_prc_name || to_char (sqlcode) || ' - ' || sqlerrm, p_display_location => 'INLINE_IN_NOTIFICATION');`
`END;`

Above PL/SQL block of code can be inserted anywhere in your Oracle APEX page and it will call PKG_SCH0001.fn_pre_insert_0001_b boolean function as it was exported and processed.

- (form).proposed_plsql.sql: all exported contents that will either compile or need further evaluation are saved here.

- (form).script_on_form.sql: this file exports all database data blocks and their relationships from your form, transforming them into a script so you can recreate them in your database if needed.

- (form).static_values_from_list_items.csv: all values inside form list items are listed here.

- (form).static_values_from_radio_groups.csv: all values inside form radio groups are listed here.
