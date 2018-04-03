# Synopsis
The code required to synchronize a local Scarab installation will vary between SGC sites as each site has a slightly different schema design.  However the scripts that are used in SGC Oxford can be used as templates for each site with only minor changes likely for each site.

The SGC Oxford synchronization scripts are included in the main ChemiReg repository so start by checking out the repository
```
 git clone https://github.com/ddamerell53/ChemiRegV2.git
```

Next copy the template Molcart & Oracle update scripts
```
 cd ChemiRegV2.git/src/bin/hooks/
 cp molcart_insert_template.icm molcart_insert.icm
 cp sgc_template_sync.py sgc_sync.py
```

In both molcart_insert.icm and sgc_sync.py enter your database connection credentials for Oracle and MySQL along with the ChemiReg username and password you'd like to use (request from SGC Oxford if you don't already have a suitable account). 

You will need to edit sgc_audit_client.py and molcart_insert.icm to make sure all table and column names match your local schema. 

Edit: src/chemireg_oracle_transaction.sql

Once you are ready to test run "python sgc_sync.py".

# Technical description
The following describes how the synchronization scripts work in SGC Oxford and SGC Campinas.  

All modifications in ChemiReg are associated with a transaction ID.  The idea behind the synchronization process is that each site stores the transaction ID associated with the last ChemiReg transaction for which they have incorporated the changes into their local Scarab.  Periodically a script at each site communicates with the ChemiReg web-service and requests all modifications that have been made to the ChemiReg database following the last successfully processed transaction ID.

```
'_remote_provider_._data_request_objects_namedquery', {
    'queryId': 'saturn.db.provider.hooks.ExternalJsonHook:Fetch',
    'parameters': haxe.Serilializer.run([
        {
            'action':'update_instructions',
            'task':'generate_update_instruction_file'.
            '_username':<null>,
            'project':<string>,
            'since_transaction_id':<int>,
            'no_records':<int|null>
        }
     ])
}```

