Softinline jCrud package

With Softinline Jcrud, you can create easy datatables (using yajra/datatables) and forms from json files!! enjoy

- Use our 2 basic components (jform and jtable) (jsonForm and jsonTable)
- All definition is in json files like sample below.
- Create diferent input fields like text, field, email, password, number, textarea, checkbox, editor, date, datetime, etc...
- Define required or disabled attributes.
- Show some fields depends on parent field value (show / hide divs with more fields).
- Generate select elements from methods in parent controller automatically.
- Envolve each Database action in a transaction by default.
- Override default layout for display jform and jtable using wrapper attribute.
- Much more 

```json
{
    "admin-users":{
        "model":"User",            
        "title":"users",
        "title_custom":false,
        "entity":"admin/users",
        "url":"admin/users",
        "layout":"layouts.default",
        "lists":{
            "index":{
                "wrapper":false,
                "datatable":true,
                "class":false,
                "name":"admin-users",
                "cols":[
                    {
                        "name":"id",
                        "field":"id",
                        "orderable":true,
                        "searchable":true
                    },
                    {
                        "name":"created_at",
                        "field":"created_at",
                        "orderable":true,
                        "searchable":true
                    },
                    {
                        "name":"email",
                        "field":"email",
                        "orderable":true,
                        "searchable":true
                    },    
                    {
                        "name":"user",
                        "field":"name",
                        "orderable":true,
                        "searchable":true
                    },                                                            
                    {
                        "name":"suscription",
                        "field":"suscription",
                        "orderable":true,
                        "searchable":true
                    },
                    {
                        "name":"newsletter",
                        "field":"newsletter",
                        "orderable":true,
                        "searchable":true
                    },
                    {
                        "name":"last_access_at",
                        "field":"last_access_at",
                        "orderable":true,
                        "searchable":true
                    },
                    {                        
                        "name":"actions",
                        "field":"actions",
                        "orderable":false,
                        "searchable":false
                    }
                ],                
                "actions":{
                    "add":false,
                    "export":false,
                    "selector":false
                },
                "options":[],
                "rowCallBack":false,
                "drawCallBack":false
            }
        },
        "forms":{
            "add":{},
            "edit":{
                "wrapper":false,
                "tabs":{
                    "general": {                    
                        "key":"general",
                        "title":"general",
                        "type": "form",
                            "fields": [                            
                            {
                                "type":"email",
                                "required":true,
                                "title":"email",
                                "field":"email"
                            },
                            {
                                "type":"password",
                                "required":false,
                                "title":"password",
                                "field":"password"
                            },
                            {
                                "type":"text",
                                "required":false,
                                "title":"name",
                                "field":"name"
                            },
                            {
                                "type":"text",
                                "required":false,
                                "title":"nickname",
                                "field":"nickname"
                            }
                        ],
                        "extraButtons": []
                    }
                }
            }
        }
    }
}`
