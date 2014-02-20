Reference: http://dev.mysql.com/doc/connector-j/en/connector-j-reference-configuration-properties.html

When using JPA, use `?useJDBCCompliantTimezoneShift=true&useSSPSCompatibleTimezoneShift=true` to store in `GMT` on database.

Property Name | Description | Default Value
--- | --- | ---
`noTimezoneConversionForTimeType` | Don't convert TIME values using the server timezone if `"useTimezone=true"` | `false`
`serverTimezone` | Override detection/mapping of timezone. Used when timezone from server doesn't map to Java timezone | 
`useGmtMillisForDatetimes` | Convert between session timezone and GMT before creating Date and Timestamp instances (value of `false` is legacy behavior, `true` leads to more JDBC-compliant behavior. | `false`
`useJDBCCompliantTimezoneShift` | Should the driver use JDBC-compliant rules when converting TIME/TIMESTAMP/DATETIME values' timezone information for those JDBC arguments which take a java.util.Calendar argument? (Notice that this option is exclusive of the `"useTimezone=true"` configuration option.) | `false`
`useLegacyDatetimeCode` | Use code for DATE/TIME/DATETIME/TIMESTAMP handling in result sets and statements that consistently handles timezone conversions from client to server and back again, or use the legacy code for these datatypes that has been in the driver for backwards-compatibility? | `true`
`useSSPSCompatibleTimezoneShift` | If migrating from an environment that was using server-side prepared statements, and the configuration property `useJDBCCompliantTimeZoneShift` set to `true`, use compatible behavior when not using server-side prepared statements when sending TIMESTAMP values to the MySQL server. | `false`
`useTimezone` | Convert time/date types between client and server timezones (`true/false`, defaults to `false`)? | `false`