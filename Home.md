# Welcome to the insights wiki!

This is where we will document the new platform.

This is some code:

`input {`
    `jdbc {`
    `type => "pages"`
    `jdbc_connection_string => "jdbc:postgresql://client-analytics.c4h3rlv5wmyi.us-west-1.rds.amazonaws.com/web_data"`
        `jdbc_user => "concilio"`
        `jdbc_password => "CL!!adm66"`
        `jdbc_validate_connection => true`
        `jdbc_driver_library => "/opt/logstash/postgresql-9.4.1208.jre6.jar"`
        `jdbc_driver_class => "org.postgresql.Driver"`
        `statement => "SELECT * from doyle_web.pages"`
    `}`

