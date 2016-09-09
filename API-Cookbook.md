List all measured environmental variables:

    GET http://<IP_ADDRESS>:5984/environmental_data_point/_design/openag/_list/csv/by_variable?group_level=4&startkey=["environment_1", "measured"]&endkey=["environment_1", "measured", {}]