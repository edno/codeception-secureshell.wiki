## Table of contents

- [\Codeception\Extension\SecureShell](#class-codeceptionextensionsecureshell)

<hr /> 
### Class: \Codeception\Extension\SecureShell

| Visibility | Function |
|:-----------|:---------|
| public | <strong>closeConnection()</strong> : <em>true</em><br /><em>Close current SSH connection</em> |
| public | <strong>dontSeeInRemoteOutput(</strong><em>string</em> <strong>$text</strong>)</strong> : <em>void</em><br /><em>Verify that the last remote command output does not contain a specific text</em> |
| public | <strong>dontSeeRemoteDir(</strong><em>string</em> <strong>$dirname</strong>)</strong> : <em>void</em><br /><em>Verify that a remote folder does not exist in the current remote path</em> |
| public | <strong>dontSeeRemoteFile(</strong><em>string</em> <strong>$filename</strong>)</strong> : <em>void</em><br /><em>Verify that a file does not exist in the current remote folder</em> |
| public | <strong>getConnection()</strong> : <em>\Codeception\Extension\resource/null Return current SSH connection</em><br /><em>Get current SSH connection</em> |
| public | <strong>grabRemoteDir(</strong><em>string</em> <strong>$dirname</strong>)</strong> : <em>string[] Array of file names and folder names</em><br /><em>Get the remode folder content</em> |
| public | <strong>grabRemoteFile(</strong><em>string</em> <strong>$filename</strong>)</strong> : <em>$string File content</em><br /><em>Get the content of a remote file over SFTP</em> |
| public | <strong>openConnection(</strong><em>string</em> <strong>$host</strong>, <em>mixed/int</em> <strong>$port=22</strong>, <em>mixed/int</em> <strong>$auth=1</strong>, <em>mixed</em> <strong>$args</strong>)</strong> : <em>\Codeception\Extension\resource/null Returns the SSH connection</em><br /><em>Open an SSH connection to the host</em> |
| public | <strong>runRemoteCommand(</strong><em>string</em> <strong>$command</strong>)</strong> : <em>string[] Return command output 'STDOUT' and 'STDERR'</em><br /><em>Run a command on the remote host and return the output</em> |
| public | <strong>seeInRemoteOutput(</strong><em>string</em> <strong>$text</strong>)</strong> : <em>void</em><br /><em>Verify that the last remote command output contains a specific text</em> |
| public | <strong>seeRemoteDir(</strong><em>string</em> <strong>$dirname</strong>)</strong> : <em>void</em><br /><em>Verify that a remote folder exists in the current remote path</em> |
| public | <strong>seeRemoteFile(</strong><em>string</em> <strong>$filename</strong>)</strong> : <em>void</em><br /><em>Verify that a file exists in the current remote folder</em> |
| protected | <strong>__authenticate(</strong><em>\Codeception\Extension\resource</em> <strong>$connection</strong>, <em>int</em> <strong>$method</strong>, <em>mixed</em> <strong>$args</strong>)</strong> : <em>void</em><br /><em>Run SSH authentication based on the selected method</em> |
| protected | <strong>__checkFingerprint(</strong><em>\Codeception\Extension\resource</em> <strong>$connection</strong>)</strong> : <em>string Server public key fingerprint</em><br /><em>Check if the SSH server public key fingerprint is valid</em> |

*This class extends \Codeception\Module*

