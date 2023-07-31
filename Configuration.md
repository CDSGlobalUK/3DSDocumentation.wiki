## Root Level Configuration




|`payLoad`|`Stringified Json`||Empty String|
|`logLevel`|`string`||Empty String|Logging Level <br/> * Error * Warning * Information * Debug * Verbose|

<table style="width:100%">
<thead>
<tr>
<th>Field</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
   <tr>
      <td><code>publisherCode</code></td>
      <td><code>string</code></td>
      <td style="text-align:center">X</td>
      <td>Empty String</td>
      <td>The code of the publisher you are ordering from</td>
   </tr>
<tr>
      <td><code>jwtToken</code></td>
      <td><code>string</code></td>
      <td style="text-align:center">X</td>
      <td>Empty String</td>
      <td>The JWT Token you receive from the Authentication API</td>
   </tr>
<tr>
      <td><code>argStyleSheet</code></td>
      <td><code>string or style sheet object</code></td>
      <td style="text-align:center">X</td>
      <td>CDS stylesheet</td>
      <td>This takes either a styesheet object or a string with all the styles in, this can be used to customise the look and feel of the widget, by default it will use the CDS stylesheet</td>
   </tr>
<tr>
      <td><code>pushDirectToAdvantage</code></td>
      <td><code>bool</code></td>
      <td style="text-align:center">X</td>
      <td>false</td>
      <td>Defaults to false, setting this as true will attempt to push the order you supplied to advantage, any errors will be return to you to deal with, Card errors will be dealt with by the widget</td>
   </tr>
<tr>
      <td><code>payLoad</code></td>
      <td><code>Stringified Json</code></td>
      <td style="text-align:center"></td>
      <td>Empty String</td>
      <td>This allows you to load the payload on configure, this is useful if you want to dynamically load a payload instead of waiting for the events to fire and injecting a global variable into the event</td>
   </tr>
<tr>
      <td><code>logLevel</code></td>
      <td><code>string</code></td>
      <td style="text-align:center"></td>
      <td>Information</td>
      <td>Logging Level <ul><li> Error</li> <li> Warning</li> <li> Information</li><li> Debug</li> <li> Verbose</li><ul></td>
   </tr>
</tbody>
</table>


