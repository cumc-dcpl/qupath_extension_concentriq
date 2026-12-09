<center> <h2>Initial Extension Configuration</h2> </center>

- The ability of the extension to export analysis results from Qupath 
to Concentriq LS is dependent on setting up an analysis app to serve as a single collection point 
for user-generated cell-based analyses together with a user-defined field to capture the username 
who generated the analysis. 
    - Utility scripts named [initial_extension_setup_user_defined_field.py](https://github.com/cumc-dcpl/qupath_extension_concentriq/blob/main/utils/initial_extension_setup_user_defined_field.py) and 
[initial_extension_setup_analysis_app.py](https://github.com/cumc-dcpl/qupath_extension_concentriq/blob/main/utils/initial_extension_setup_analysis_app.py) have been provided to expedite this process 
        - Python version >= 3.9 required 
        - A Concentriq-provided vendor API key is required 
            - You will need to file a support ticket with Proscia if your organization does not 
                already have a vendor API key created. 
        - Dependencies can be installed using the [pyproject.toml](https://github.com/cumc-dcpl/qupath_extension_concentriq/blob/main/utils/pyproject.toml). 
        - ```python initial_extension_setup_user_defined_field.py --vendor_api_key <vendor api key> --concentriq_url '<concentriq url>' --requester_field_key <field_key> --requester_field_name '<human_readable_field_name>'
        ```
            - Upon successful completion, the script prints the field key and field name.
        - ```python initial_extension_setup_analysis_app.py --vendor_api_key <vendor 
        api key> --concentriq_url ‘<concentriq url>' --analysis_app_key_name '<analysis 
        app key name>' --analysis_app_human_readable_name '<analysis app human 
        readable name>'
        ```
            - Upon successful completion, the script prints the analysis app ID and name.
    - Direct API requests using tools (e.g Postman) will also work for this setup 
        - Consult the proper API documentation for your environment through 
        Concentriq’s website for usage information