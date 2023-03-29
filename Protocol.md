# ICMP Protocol

ICMP is typically used to send mesasges about the state of the network.

### ICMP datagram:
<table>
<tbody>
  <tr>
    <td>Octet</td>
    <td>0</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
  </tr>
  <tr>
    <td>0</td>
    <td>Type</td>
    <td>Code</td>
    <td>Checksum</td>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td colspan="2">Identifier</td>
    <td colspan="2">Sequence</td>
  </tr>
</tbody>
</table>

# SecretProto protocol

SecretProto is proprietary to the needs of this project. It utilizes 2 types of headers, spliced after the ICMP header. All SecretProto communication is AES-128 secured.

## Datagram structure
### SecretProto Establish header
<table>
<tbody>
  <tr>
    <td>Octet</td>
    <td>0</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
    <td>6</td>
    <td>7</td>
  </tr>
  <tr>
    <td>0</td>
    <td colspan="2">Magic</td>
    <td colspan="6">Name length</td>
  </tr>
  <tr>
    <td>8</td>
    <td colspan="2"></td>
    <td colspan="6">File size</td>
  </tr>
  <tr>
    <td>16</td>
    <td colspan="2"></td>
    <td colspan="6">Name (variable length 8b minimum)</td>
  </tr>
</tbody>
</table>

### SecretProto Transfer header

<table>
<tbody>
  <tr>
    <td>Octet</td>
    <td>0</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
  </tr>
  <tr>
    <td>0</td>
    <td colspan="2">Magic</td>
    <td colspan="2">Data length</td>
  </tr>
  <tr>
    <td>4</td>
    <td colspan="4">Data (variable length)</td>
  </tr>
</tbody>
</table>

The type of header used is determined by the _Sequence_ field of the ICMP header, where _Sequence = 1_ indicates a _SecretProto Establish_ header and _Sequence > 1_ a _Transfer_ header. _Magic_ is a random 16bit number equal with the _Identifier_ field of the ICMP header. The server uses the _Magic_ value to filter SecretProto communication from normal traffic.