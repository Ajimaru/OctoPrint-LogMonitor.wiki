# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`6bfda97`](https://github.com/Ajimaru/OctoPrint-LogMonitor/commit/6bfda97cbdcc0705f196fa7a17c9d7a603544736)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_logmonitor`](#octoprint_logmonitor) · [`octoprint_logmonitor.log_parser`](#octoprint_logmonitorlog_parser) · [`octoprint_logmonitor.log_searcher`](#octoprint_logmonitorlog_searcher) · [`octoprint_logmonitor.log_tailer`](#octoprint_logmonitorlog_tailer) · [`octoprint_logmonitor.security`](#octoprint_logmonitorsecurity)

**JavaScript:** [`octoprint_logmonitor/static/js/logmonitor.js`](#octoprint_logmonitorstaticjslogmonitorjs)

## Python

### `octoprint_logmonitor`

OctoPrint Log Monitor Plugin.

Provides live log streaming and searching capabilities
with severity-based alerting.

#### class `LogmonitorPlugin`

Bases: `octoprint.plugin.StartupPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.BlueprintPlugin`

Main plugin class implementing OctoPrint Log Monitor functionality.

Features:

- Live log streaming via WebSocket
- Full-text log search with severity filtering
- Navbar and Sidebar indicators for severity alerts
- Configurable severity triggers

<details>
<summary>Methods (26)</summary>

**`__init__()`**

Initialize plugin state.

**`on_after_startup()`**

Initialize plugin after OctoPrint startup.

**`on_shutdown()`**

Clean shutdown of background threads.

**`on_settings_save(data)`**

Persist settings and refresh background alert monitoring.

**`get_settings_defaults()`**

Define default plugin settings.

**`get_assets()`**

Define asset files to include in the UI.

**`get_template_configs()`**

Define template configurations for tab, navbar, and sidebar.

**`get_template_vars()`**

Provide additional template variables for rendering settings UI.

**`is_template_autoescaped()`**

Enable Jinja autoescaping for all plugin templates.

**`get_log_files()`**

Route: `GET /files`

Get list of available log files.

**`search_logs()`**

Route: `GET /search`

Search logs with pagination and severity filtering.

**`start_stream()`**

Route: `POST /stream/start`

Start or switch log streaming.

**`stop_stream()`**

Route: `POST /stream/stop`

Stop log streaming.

**`start_multi_stream()`**

Route: `POST /stream/multi/start`

Start streaming multiple log files simultaneously.

**`stop_multi_stream()`**

Route: `POST /stream/multi/stop`

Stop streaming specific log files.

**`reset_alerts()`**

Route: `POST /alerts/reset`

Reset severity alert counters.

**`frontend_debug_log()`**

Route: `POST /debug/frontend`

Write frontend debug events into OctoPrint server logs.

**`write_debug_test_entries()`**

Route: `POST /debug/test-entries`

Write one test entry per severity category into OctoPrint logs.

**`export_results()`**

Route: `POST /export`

Export search results to CSV or TXT format.

**`download_log_file(filename)`**

Route: `GET /download/<path:filename>`

Download a log file directly.

**`get_alert_history()`**

Route: `GET /alert-history`

Get alert history.

**`clear_alert_history()`**

Route: `POST /alert-history/clear`

Clear alert history.

**`get_alert_monitor_status()`**

Route: `GET /alerts/monitor/status`

Return current alert-monitor configuration and active files.

**`get_active_streams()`**

Route: `GET /multi-stream`

Get list of active streaming files (multi-file support).

**`is_blueprint_csrf_protected()`**

Explicitly require CSRF protection for blueprint routes.

**`get_update_information()`**

Configure Software Update Plugin integration.

</details>

### `octoprint_logmonitor.log_parser`

Shared log-line parsing for the Log Monitor plugin.

Single source of truth for the log formats understood by both the live
tailer (:mod:`.log_tailer`) and the search backend (:mod:`.log_searcher`),
so that streaming and searching always classify lines identically.

Supported formats (tried in order):

1. Standard OctoPrint format::

       YYYY-MM-DD HH:MM:SS[,ms] - LOGGER - LEVEL - MESSAGE

2. Simple serial-log format (level inferred from message keywords)::

       YYYY-MM-DD HH:MM:SS[,ms] - MESSAGE

3. Compact format without ``" - "`` separators::

       YYYY-MM-DD HH:MM:SS[,ms]LEVEL LOGGER MESSAGE

4. Serial I/O format from the virtual printer::

       YYYY-MM-DD HH:MM:SS[,ms] &gt;&gt;&gt; MESSAGE

Anything else is returned with level ``UNKNOWN`` and the raw line as the
message.

#### Functions

<details>
<summary>Functions (1)</summary>

**`parse_line(line: str) -> dict[str, Any]`**

Parse a raw log line into a structured dictionary.

**Parameters**

- `line`: Raw log line (trailing newline is stripped, tabs are normalised to four spaces).

**Returns:** Dictionary with the keys ``timestamp``, ``logger``, ``level``, ``message`` and ``raw``.  Lines that match no known format get level ``UNKNOWN`` with empty timestamp/logger fields.

</details>

### `octoprint_logmonitor.log_searcher`

Log Searcher Module.

Provides efficient log file searching with pagination and severity filtering.
Memory-efficient implementation that streams through large log files
line by line instead of loading them into memory.

#### class `LogSearcher`

Efficient log file searcher with pagination support.

Features:
- Memory-efficient line-by-line streaming (never loads the whole file)
- Free-text search (case-insensitive)
- Severity level filtering
- Pagination support
- Context lines (lines before/after match)
- Regex search mode (optional)

<details>
<summary>Methods (5)</summary>

**`__init__(logger: Optional[Any]=None)`**

Initialize the log searcher.

**Parameters**

- `logger`: Optional logger instance for debugging

**`search(filepath: str, query: str='', levels: Optional[list[str]]=None, offset: int=0, limit: int=50, case_sensitive: bool=False, use_regex: bool=False, context_lines: int=0) -> dict[str, Any]`**

Search log file for matching entries.

The file is streamed line by line; memory usage is bounded by
``limit`` and ``context_lines``, not by file size.  Scanning stops
early once the requested page (plus one look-ahead match) is
complete, so ``total`` is exact only up to that point and should be
read as "at least this many matches".

**Parameters**

- `filepath`: Path to the log file
- `query`: Search query (free text or regex)
- `levels`: List of severity levels to filter by (None = all levels)
- `offset`: Number of matches to skip (for pagination)
- `limit`: Maximum number of results to return
- `case_sensitive`: Whether search should be case-sensitive
- `use_regex`: Whether to treat query as regex pattern
- `context_lines`: Number of lines to include before/after each match

**Returns:** Dictionary with:

- results: List of matching log entries
- total: Number of matches found before scanning stopped
- offset: Current offset
- limit: Current limit

**`get_file_stats(filepath: str) -> dict[str, Any]`**

Get statistics about a log file.

**Parameters**

- `filepath`: Path to the log file

**Returns:** Dictionary with file statistics

**`export_to_csv(results: list[dict[str, Any]]) -> str`**

Export search results to CSV format.

**Parameters**

- `results`: List of search result dictionaries

**Returns:** CSV string

**`export_to_txt(results: list[dict[str, Any]]) -> str`**

Export search results to plain text format.

**Parameters**

- `results`: List of search result dictionaries

**Returns:** Plain text string

</details>

### `octoprint_logmonitor.log_tailer`

Log Tailer Module.

Provides background thread-based log file tailing functionality.
Similar to 'tail -f' behavior for live log streaming.

#### class `LogTailer`

Background thread that continuously monitors a log file for new lines.

Features:
- Thread-safe start/stop
- Handles file rotation (rename/recreate and copy-truncate)
- Parses OctoPrint log format
- Calls callback for each new line

<details>
<summary>Methods (5)</summary>

**`__init__(filepath: str, callback: Callable[[dict[str, Any]], None], poll_interval: float=0.5, logger: Optional[Any]=None)`**

Initialize the log tailer.

**Parameters**

- `filepath`: Path to the log file to tail
- `callback`: Function to call for each new log line (receives parsed dict)
- `poll_interval`: Polling interval in seconds (default: 0.5)
- `logger`: Optional logger instance for debugging

**`start() -> bool`**

Start the log tailer in a background thread.

**Returns:** True if started successfully, False otherwise

**`stop(timeout: float=5.0) -> bool`**

Stop the log tailer gracefully.

**Parameters**

- `timeout`: Maximum time to wait for thread to stop

**Returns:** True if stopped successfully, False if timeout

**`is_running() -> bool`**

Check if the tailer is currently running.

**`get_last_n_lines(n: int=100) -> list`**

Read the last N lines from the log file.

Reads the file backwards in blocks, so only roughly the requested
amount of data is loaded regardless of total file size.

**Parameters**

- `n`: Number of lines to read

**Returns:** List of parsed log line dictionaries

</details>

### `octoprint_logmonitor.security`

Security Utilities Module.

Centralized security helpers for the OctoPrint Log Monitor plugin.
Provides path validation, input sanitization, rate limiting, and sensitive
data masking to protect against common web security threats.

#### class `RateLimiter`

Simple thread-safe sliding-window rate limiter.

Tracks call timestamps per *client key* string (e.g. an IP address or
user identifier).  Calls that exceed the configured quota within the
sliding time window are rejected.

Example::

    limiter = RateLimiter(max_calls=10, period=60.0)  # 10 req / min

    if not limiter.is_allowed(client_ip):
        return flask.jsonify({"error": "Rate limit exceeded"}), 429

<details>
<summary>Methods (3)</summary>

**`__init__(max_calls: int, period: float) -> None`**

Initialise the rate limiter.

**Parameters**

- `max_calls`: Maximum number of calls allowed within *period*.
- `period`: Sliding window duration in seconds.

**`is_allowed(client_key: str) -> bool`**

Check whether *client_key* is within the rate limit.

Calling this method counts as one request attempt regardless of the
return value.  Fully-expired client entries are pruned automatically
once per sliding-window period, so the tracking dict cannot grow
without bound.

**Parameters**

- `client_key`: An opaque string identifying the caller (e.g. IP).

**Returns:** ``True`` if the request is within quota, ``False`` if it should be rejected.

**`cleanup() -> None`**

Remove all fully-expired client entries to free memory.

</details>

#### class `UnsafePatternError`

Bases: `ValueError`

Raised when a user-supplied regex is rejected as unsafe to execute.

#### class `PatternTimeoutError`

Bases: `Exception`

Raised when a regex match exceeds :data:`REGEX_TIMEOUT_SECONDS`.

#### Functions

<details>
<summary>Functions (8)</summary>

**`is_safe_path(base_dir: str, filename: str) -> bool`**

Determine whether *filename* resolves to a path inside *base_dir*.

This prevents path-traversal attacks (``../``, absolute paths, symlink
escapes, etc.).  Both *base_dir* and the resolved candidate path are
canonicalised with :func:`os.path.realpath` before comparison so that
symbolic links cannot be used to escape the allowed directory.

**Parameters**

- `base_dir`: The directory that all file access must be confined to.
- `filename`: A bare filename (no directory components expected) provided by the user / API caller.

**Returns:** ``True`` if and only if the resolved path is strictly inside (or equal to) *base_dir*.

**`validate_filename(filename: str) -> bool`**

Check that *filename* is a plain filename with no path components.

Rejects:
* Empty strings
* Names containing path separators (``/`` or backslash)
* Names starting with ``.`` (hidden / relative traversal start)
* Names that differ from ``os.path.basename(filename)``

**Parameters**

- `filename`: The filename string to validate.

**Returns:** ``True`` if the filename is considered safe.

**`check_file_size(filepath: str, max_bytes: int=MAX_FILE_SIZE_BYTES) -> bool`**

Return ``True`` if *filepath* exists and is within *max_bytes*.

Files that cannot be stat-ed (missing, permissions, etc.) return
``False`` so the caller can handle the error appropriately.

**Parameters**

- `filepath`: Absolute path to the file.
- `max_bytes`: Size limit in bytes.  Defaults to :data:`MAX_FILE_SIZE_BYTES`.

**Returns:** ``True`` if the file is within the size limit.

**`validate_pagination(offset: int, limit: int, max_limit: int=MAX_SEARCH_LIMIT) -> tuple[bool, str]`**

Validate ``offset`` and ``limit`` pagination parameters.

**Parameters**

- `offset`: The requested result offset.
- `limit`: The requested result count.
- `max_limit`: Maximum permitted *limit* value.

**Returns:** A ``(valid, error_message)`` tuple.  *error_message* is empty when *valid* is ``True``.

**`validate_severity_levels(levels: Optional[list[str]]) -> tuple[list[str], list[str]]`**

Partition *levels* into valid and invalid severity level strings.

**Parameters**

- `levels`: User-supplied list of level strings (may be ``None``).

**Returns:** ``(valid_levels, invalid_levels)`` where each is a list of strings.

**`mask_sensitive_data(text: str) -> str`**

Apply all sensitive-data masking patterns to *text*.

Returns the sanitised result. This can be used for optional log-output
sanitisation where administrators
want to prevent passwords, API keys, or e-mail addresses from appearing in
streamed log content sent to the browser.

**Parameters**

- `text`: The raw log text to sanitise.

**Returns:** The text with sensitive values replaced.

**`compile_search_pattern(query: str, *, use_regex: bool, case_sensitive: bool) -> Any`**

Compile a user-supplied search query into a safe pattern object.

Literal searches are escaped, so they are always safe. Regex searches
are compiled with the ``regex`` module when available, which allows a
per-call execution timeout; otherwise they are screened with
:func:`_looks_catastrophic` and refused if they look dangerous.

**Parameters**

- `query`: Raw search text or regular expression from the client.
- `use_regex`: True to treat ``query`` as a regular expression.
- `case_sensitive`: True for a case-sensitive match.

**Returns:** A compiled pattern object (``regex.Pattern`` or ``re.Pattern``).

**Raises**

- `UnsafePatternError`: The pattern is refused as likely-catastrophic.
- `re.error`: The pattern is not valid regular expression syntax.

**`search_with_timeout(pattern: Any, text: str) -> bool`**

Run ``pattern`` against ``text`` under a wall-clock budget.

**Parameters**

- `pattern`: A compiled pattern from :func:`compile_search_pattern`.
- `text`: The subject string (a single log line or message).

**Returns:** True if the pattern matches.

**Raises**

- `PatternTimeoutError`: Matching exceeded :data:`REGEX_TIMEOUT_SECONDS`. Only possible when the ``regex`` module is installed; the stdlib fallback cannot interrupt a running match.

</details>

## JavaScript

### `octoprint_logmonitor/static/js/logmonitor.js`

Log Monitor view model: live log stream, log search, alert history,
navbar badge and sidebar widget.

#### `LogmonitorViewModel(parameters)`

View model behind the Log Monitor tab, navbar badge and sidebar widget.

**Parameters**

- `parameters` (Array): Injected settingsViewModel and loginStateViewModel.

<details>
<summary>Members (43)</summary>

**`pluginAjax(opts)`**

Send a request to the plugin API; thin wrapper around `$.ajax`.

**`switchSubtab(tabName)`**

Switch between the live, search and history sub-tabs.

**Parameters**

- `tabName` (string): `live`, `search` or `history`; history reloads on open.

**Returns (boolean):** Always false, so the link does not navigate.

**`getPluginSettings()`**

Return the plugin's settings observables, or null before settings load.

**`getPluginSetting(settingName, fallbackValue)`**

Read one plugin setting and unwrap its observable.

**Parameters**

- `settingName` (string): Key below `plugins.logmonitor`.
- `fallbackValue` (any): Returned when the setting is missing.

**Returns (any):** The setting value.

**`debugLog(message, payload)`**

Forward a frontend event to the server log; only active in debug mode.

**Parameters**

- `message` (string): Log message.
- `[payload]` (Object): Extra data logged with the message.

**`writeDebugTestEntries()`**

Ask the backend to write one test entry per severity (debug mode only).

**`flushLineBuffer()`**

Move buffered stream lines into the view, keeping at most `max_stream_lines`.

**`setSelectedLogFile(value)`**

Select a log file without switching the running stream.

**Parameters**

- `value` (string): Log file name.

**`totalAlerts()`**

Sum of all alert counters.

**Returns (number):** Number of alerts.

**`highestAlertLevel()`**

Most severe level with a non-zero counter.

**Returns (string):** Level name, or an empty string without alerts.

**`bindVisibilityToSetting(settingKey, target)`**

Keep an observable in sync with a boolean plugin setting.

**Parameters**

- `settingKey` (string): Plugin setting to follow.
- `target` (Function): Observable that receives the value.

**`updateSettingsDefaultLogFileDropdown(fileNames)`**

Fill the default log file select in the settings dialog.

**Parameters**

- `fileNames` (string[]): Available log files.

**`updateSettingsAlertMonitoredLogsDropdown(fileNames)`**

Fill the monitored logs select in the settings dialog, keeping the saved choice.

**Parameters**

- `fileNames` (string[]): Available log files.

**`renderAlertMonitorStatus(data, errorText)`**

Render the alert monitor status block in the settings dialog.

**Parameters**

- `data` (Object): Response of `GET /alerts/monitor/status`.
- `[errorText]` (string): Shown instead of the status when loading failed.

**`renderLogList(logs)`**

Build an escaped HTML list of log file names.

**Parameters**

- `logs` (string[]): Log file names.

**Returns (string):** HTML markup.

**`loadAlertMonitorStatus()`**

Fetch the background alert monitor status and render it.

**`selectPreferredLogFile(fileNames)`**

Select the default log file, else keep the current choice, else the first file.

**Parameters**

- `fileNames` (string[]): Available log files.

**`onBeforeBinding()`**

OctoPrint callback: apply saved settings and load the log file list.

**`loadAvailableFiles()`**

Fetch the log file list and update the tab and settings selects.

**`onSettingsShown()`**

OctoPrint callback: refresh the settings selects, wire the buttons and load
the alert monitor status.

**`onEventSettingsUpdated()`**

OctoPrint event: reload the alert monitor status after settings were saved.

**`toggleStream()`**

Start or stop the live stream.

**`startStream(targetFile, options)`**

Start streaming a log file; the backend sends its last lines first.

**Parameters**

- `[targetFile]` (string): Log file; defaults to the selected file.
- `[options]` (Object): Stream options.
- `[options.isAutoSwitch]` (boolean): Clear the view first; set when the selection changes while streaming.

**`stopStream()`**

Stop the live stream and show the remaining buffered lines.

**`clearDisplay()`**

Remove all lines from the live view.

**`escapeHtml(value)`**

Escape a value for use in HTML.

**Parameters**

- `value` (any): Value to escape; null and undefined become empty.

**Returns (string):** Escaped text.

**`highlightSearchText(text)`**

Return text as HTML with the search matches wrapped in `mark` elements.

**Parameters**

- `text` (string): Log message.

**Returns (string):** Escaped HTML.

**`performSearch(options)`**

Search the selected log file with the current query, levels and page.

**Parameters**

- `[options]` (Object): Search options.
- `[options.keepPage]` (boolean): Stay on the current page instead of page 1.

**`previousPage()`**

Show the previous page of search results.

**`nextPage()`**

Show the next page of search results.

**`resetAlerts()`**

Reset the alert counters on the server and in the badge.

**`exportResults(format)`**

Download the current search results as a file.

**Parameters**

- `format` (string): `csv` or `txt`.

**`downloadLogFile(filename)`**

Download a log file; shows the server's error message on failure.

**Parameters**

- `filename` (string): Log file name.

**`notify(detail)`**

Show a sticky error notification for a failed log download.

**Parameters**

- `[detail]` (string): Error detail reported by the server, if any.

**Returns (void):**

**`loadAlertHistory()`**

Load the alert history, newest first.

**`clearAlertHistory()`**

Clear the alert history after confirmation.

**`onStartup()`**

OctoPrint callback: load the alert history.

**`onAfterBinding()`**

OctoPrint callback: bind navbar and sidebar visibility, follow selection
changes and start the stream when auto-start is enabled.

**`openTab()`**

Open the tab on the live stream and reset the alerts.

**Returns (boolean):** Always false, so the link does not navigate.

**`openHistoryTab()`**

Open the tab on the alert history and reset the alerts.

**Returns (boolean):** Always false, so the link does not navigate.

**`onDataUpdaterPluginMessage(plugin, data)`**

OctoPrint callback: buffer pushed log lines and handle severity alerts.

**Parameters**

- `plugin` (string): Sending plugin's identifier.
- `data` (Object): Push message `log_line`, `log_lines` or `severity_alert`.

**`handleAlert(alert)`**

Update the counter of one severity and show a toast when enabled.

**Parameters**

- `alert` (Object): `severity_alert` push message.

**`scrollToBottom()`**

Scroll the live view to the newest line.

</details>
