
[Stream ciphers] provide only confidentiality. Data integrity and authenticity is not guaranteed. Users should use [AEAD ciphers](AEAD-Ciphers) whenever possible.

The following stream ciphers provide reasonable confidentiality.

<table>
  <tr><th>Name</th><th>Key Size</th><th>IV Length</th></tr>
  <tr><td>aes-128-ctr</td><td>16</td><td>16</td></tr>
  <tr><td>aes-192-ctr</td><td>24</td><td>16</td></tr>
  <tr><td>aes-256-ctr</td><td>32</td><td>16</td></tr>
  <tr><td>aes-128-cfb</td><td>16</td><td>16</td></tr>
  <tr><td>aes-192-cfb</td><td>24</td><td>16</td></tr>
  <tr><td>aes-256-cfb</td><td>32</td><td>16</td></tr>
  <tr><td>camellia-128-cfb</td><td>16</td><td>16</td></tr>
  <tr><td>camellia-192-cfb</td><td>24</td><td>16</td></tr>
  <tr><td>camellia-256-cfb</td><td>32</td><td>16</td></tr>
  <tr><td>chacha20-ietf</td><td>32</td><td>12</td></tr>
</table>




The following stream ciphers have inherent weaknesses. **DO NOT USE**. Implementors are advised to remove them as soon as possible.

<table>
  <tr><th>Name</th><th>Key Size</th><th>IV Length</th></tr>
  <tr><td>bf-cfb</td><td>16</td><td>8</td></tr>
  <tr><td>chacha20</td><td>32</td><td>8</td></tr>
  <tr><td>salsa20</td><td>32</td><td>8</td></tr>
  <tr><td>rc4-md5</td><td>16</td><td>16</td></tr>
</table>




[Stream ciphers]: https://en.wikipedia.org/wiki/Stream_cipher
