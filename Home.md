# Application Headers example 1.0.0 documentation



A cut of the Streetlights API to test application header changes supporting

## Table of Contents



* [Servers](#servers)


* [Channels](#channels)





<a name="servers"></a>
## Servers

<table>
  <thead>
    <tr>
      <th>URL</th>
      <th>Protocol</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
  <tr>
      <td>test.mosquitto.org:{port}</td>
      <td>mqtt</td>
      <td>Test broker</td>
    </tr>
    <tr>
      <td colspan="3">
        <details>
          <summary>URL Variables</summary>
          <table>
            <thead>
              <tr>
                <th>Name</th>
                <th>Default value</th>
                <th>Possible values</th>
                <th>Description</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>port</td>
                <td>
                    1883
                  </td>
                <td>
                  <ul><li>1883</li><li>8883</li></ul>
                  </td>
                <td>Secure connection (TLS) is available through port 8883.</td>
              </tr>
              </tbody>
          </table>
        </details>
      </td>
    </tr>
    </tbody>
</table>






## Channels



<a name="channel-smartylighting/streetlights/1/0/event/{streetlightId}/lighting/measured"></a>





#### Channel Parameters



##### streetlightId


The ID of the streetlight.



<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
    
      
<tr>
  <td>streetlightId </td>
  <td>
    
    string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>






    
  </tbody>
</table>





###  `publish` smartylighting/streetlights/1/0/event/{streetlightId}/lighting/measured

#### Message



Inform about environmental lighting conditions of a particular streetlight.





##### Headers




<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
    
      
<tr>
  <td>MQMD </td>
  <td>
    
    object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>




<tr>
  <td>MQMD.CorrelId </td>
  <td>
    
    string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>










    
      
<tr>
  <td>applicationInstanceId </td>
  <td>
    
    string</td>
  <td><p>Unique identifier for a given instance of the publishing application</p>
</td>
  <td><em>Any</em></td>
</tr>






    
  </tbody>
</table>



###### Example of headers _(generated)_

```json
{
  "MQMD": {
    "CorrelId": "stringstringstringstring"
  },
  "applicationInstanceId": "string"
}
```




##### Payload




<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
    
      
<tr>
  <td>lumens </td>
  <td>
    
    integer</td>
  <td><p>Light intensity measured in lumens.</p>
</td>
  <td><em>Any</em></td>
</tr>






    
      
<tr>
  <td>sentAt </td>
  <td>
    
    string</td>
  <td><p>Date and time when the message was sent.</p>
</td>
  <td><em>Any</em></td>
</tr>






    
  </tbody>
</table>



###### Example of payload _(generated)_

```json
{
  "lumens": 0,
  "sentAt": "2019-09-17T20:41:49Z"
}
```










