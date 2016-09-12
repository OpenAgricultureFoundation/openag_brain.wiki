Get all measured environmental variables for `environment_1` as a CSV file:

    GET http://<IP_ADDRESS>:5984/environmental_data_point/_design/openag/_list/csv/by_variable?group_level=4&startkey=["environment_1", "measured"]&endkey=["environment_1", "measured", {}]

Get all measured `air_carbon_dioxide` for `environment_1` as a CSV file:

    GET http://<IP_ADDRESS>:5984/environmental_data_point/_design/openag/_list/csv/by_variable?group_level=4&startkey=["environment_1", "measured", "air_carbon_dioxide"]&endkey=["environment_1", "measured", "air_carbon_dioxide", {}]