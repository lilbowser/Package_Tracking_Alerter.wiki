Traceback (most recent call last):
  File "C:\Program Files (x86)\JetBrains\PyCharm 2016.1.2\helpers\pydev\pydevd.py", line 1531, in <module>
    globals = debugger.run(setup['file'], None, None, is_module)
  File "C:\Program Files (x86)\JetBrains\PyCharm 2016.1.2\helpers\pydev\pydevd.py", line 938, in run
    pydev_imports.execfile(file, globals, locals)  # execute the script
  File "C:\Program Files (x86)\JetBrains\PyCharm 2016.1.2\helpers\pydev\_pydev_imps\_pydev_execfile.py", line 18, in execfile
    exec(compile(contents+"\n", file, 'exec'), glob, loc)
  File "C:/Users/jgoldfarb/Documents/PyCharmProjects/Package_Tracking_Alerter/main.py", line 98, in <module>
    while True:
  File "C:/Users/jgoldfarb/Documents/PyCharmProjects/Package_Tracking_Alerter\GmailScanner.py", line 86, in get_recent_messages
    message_ids, new_history_id = self.incremental_email_sync()
  File "C:/Users/jgoldfarb/Documents/PyCharmProjects/Package_Tracking_Alerter\GmailScanner.py", line 154, in incremental_email_sync
    startHistoryId=self.newest_history_id_retrieved).execute()
  File "C:\Python34\lib\site-packages\oauth2client\util.py", line 135, in positional_wrapper
    return wrapped(*args, **kwargs)
  File "C:\Python34\lib\site-packages\googleapiclient\http.py", line 827, in execute
    method=str(self.method), body=self.body, headers=self.headers)
  File "C:\Python34\lib\site-packages\googleapiclient\http.py", line 154, in _retry_request
    resp, content = http.request(uri, method, *args, **kwargs)
  File "C:\Python34\lib\site-packages\oauth2client\client.py", line 642, in new_request
    self._refresh(request_orig)
  File "C:\Python34\lib\site-packages\oauth2client\client.py", line 885, in _refresh
    self._do_refresh_request(http_request)
  File "C:\Python34\lib\site-packages\oauth2client\client.py", line 905, in _do_refresh_request
    self.token_uri, method='POST', body=body, headers=headers)
  File "C:\Python34\lib\site-packages\httplib2\__init__.py", line 1314, in request
    (response, content) = self._request(conn, authority, uri, request_uri, method, body, headers, redirections, cachekey)
  File "C:\Python34\lib\site-packages\httplib2\__init__.py", line 1064, in _request
    (response, content) = self._conn_request(conn, request_uri, method, body, headers)
  File "C:\Python34\lib\site-packages\httplib2\__init__.py", line 1017, in _conn_request
    response = conn.getresponse()
  File "C:\Python34\lib\http\client.py", line 1172, in getresponse
    response.begin()
  File "C:\Python34\lib\http\client.py", line 351, in begin
    version, status, reason = self._read_status()
  File "C:\Python34\lib\http\client.py", line 313, in _read_status
    line = str(self.fp.readline(_MAXLINE + 1), "iso-8859-1")
  File "C:\Python34\lib\socket.py", line 371, in readinto
    return self._sock.recv_into(b)
  File "C:\Python34\lib\ssl.py", line 746, in recv_into
    return self.read(nbytes, buffer)
  File "C:\Python34\lib\ssl.py", line 618, in read
    v = self._sslobj.read(len, buffer)
ConnectionAbortedError: [WinError 10053] An established connection was aborted by the software in your host machine