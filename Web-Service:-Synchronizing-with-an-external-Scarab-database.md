# Synopsis
Start by checking out the ChemiReg source code so you have a copy of the Scarab synchronization code

```
 git pull https://github.com/ddamerell53/ChemiRegV2.git
```

Next copy the template Molcart & Oracle update scripts
```
 cd ChemiRegV2.git/src/bin/hooks/
 cp molcart_insert_template.icm molcart_insert.icm
 cp sgc_template_sync.py sgc_sync.py
```

In both molcart_insert.icm and sgc_sync.py enter your database connection credentials for Oracle and MySQL along with the ChemiReg username and password you'd like to use.

You will need to edit sgc_audit_client to make sure all table and column names match your local schema.  In addition you will need to do the same in molcart_insert.icm.

Once you are ready to test run "python sgc_sync.py".

# Technical description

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

