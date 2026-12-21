<!-- tr><td></td><td colspan="2"><b>Either ``id`` or (``path`` and ``objectType``) are required! ``id`` beats a specified ``path``/``objectType`` tuple</b></td><td></td><td></td></tr>
<tr><td>``id``</td><td>integer</td><td>ID of the configuration item</td><td></td><td></td></tr>
<tr><td>``path``</td><td>string<td>Path of the configuration item</td><td></td><td></td></tr>
<tr><td>``objectType``</td><td>string</td><td>Object type of the configuration item. Possible value are -->
<tr><td>``path``</td><td>required, string<td>Path of the configuration item</td><td></td><td></td></tr>
<tr><td>``objectType``</td><td>required, string</td><td>Object type of the configuration item. Possible value are 
<ul><li>"FOLDER"</li>
    <li>"WORKFLOW"</li>
    <li>"JOBRESOURCE"</li>
    <li>"LOCK"</li>
    <li>"NOTICEBOARD"</li>
    <li>"FILEORDERSOURCE"</li>
    <li>"WORKINGDAYSCALENDAR"</li>
    <li>"NONWORKINGDAYSCALENDAR"</li>
    <li>"SCHEDULE"</li>
    <li>"JOBTEMPLATE"</li>
    <li>"INCLUDESCRIPT"</li>
    <li>"REPORT"</li>
    <li>"FT_FRAGMENT_CREDENTIAL_STORE"</li>
    <li>"FT_FRAGMENT_DECRYPTION"</li>
    <li>"FT_FRAGMENT_MAIL"</li>
    <li>"FT_FRAGMENT_HTTP_PROXY"</li>
    <li>"FT_FRAGMENT_SOCKS_PROXY"</li>
    <li>"FT_FRAGMENT_AZURE_BLOB_STORAGE"</li>
    <li>"FT_FRAGMENT_FTP"</li>
    <li>"FT_FRAGMENT_HTTP"</li>
    <li>"FT_FRAGMENT_JUMP"</li>
    <li>"FT_FRAGMENT_SFTP"</li>
    <li>"FT_FRAGMENT_SMB"</li>
    <li>"FT_FRAGMENT_WEBDAV"</li>
    <li>"FT_PROFILE"</li>
    </ul>
</td><td></td><td></td></tr>