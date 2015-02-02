# Trac Logging
[[TracGuideToc]]

Trac supports logging of system messages using the standard [logging module](http://docs.python.org/lib/module-logging.html) that comes with Python.

Logging is configured in the `[logging]` section in [trac.ini](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracIni#).

## Supported Logging Methods

The log method is set using the `log_type` configuration option, which takes any of the following values:
 *'none*:: Suppress all log messages.
 **file**:: Log messages to a file, specified with the `log_file` option in [trac.ini](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracIni#). 
 **stderr**:: Output all log entries to console ([tracd](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracStandalone#) only).
 **syslog**:: (UNIX) Send messages to local syslogd via named pipe `/dev/log`.
 **eventlog**:: (Windows) Use the system's NT eventlog for Trac logging.

## Log Levels

The verbosity level of logged messages can be set using the *log_level* directive in [trac.ini](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracIni#). The log level defines the minimum level of urgency required for a message to be logged.

The levels are:
 **CRITICAL**:: Log only the most critical (typically fatal) errors.
 **ERROR**:: Log failures, bugs and errors. 
 **WARN**:: Log warnings, non-interrupting events.
 **INFO**:: Diagnostic information, log information about all processing.
 **DEBUG**:: Trace messages, profiling, etc.

----
See also: [TracIni](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracIni), [TracGuide](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracGuide), [TracEnvironment](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracEnvironment)
