
`<p><strong>Purpose of this document:</strong></p>
<p>This guide is a technical reference intended for application developers who need to integrate with the StayPlanet API</p>
<p><strong>API Parameters:</strong></p>
<p><strong> </strong></p>
<p><strong>1. </strong> <strong>Find Property</strong> <strong>&nbsp;</strong></p>
<p>API will display all available properties.</p>
<table id="developers" border="1" cellspacing="0" cellpadding="10" width="800">
<tbody>
<tr>
<td width="200" valign="top">
<p><strong>Method</strong></p>
</td>
<td width="600" valign="top">
<p><strong>URL </strong></p>
</td>
</tr>
<tr>
<td width="200" valign="top">
<p><strong>POST</strong></p>
</td>
<td width="600" valign="top">
<p>api/find_property/                     <br /> Example: https://www.stayplanet.com/api/find_property?email=test@stayplanet.com&amp;api_key=                     12eb9c-e3a195-c2a144-4f543e-ed0356&amp;location=Florida&amp;token_id= a15781-cb0461-d5a143-af8e94-4f557f</p>
</td>
</tr>
<tr>
<td width="200" valign="top">
<p><strong>Parameter</strong></p>
</td>
<td width="600" valign="top">
<p><strong>Description</strong></p>
</td>
</tr>
<tr>
<td width="200" valign="top">
<p>email</p>
</td>
<td width="600" valign="top">
<p>User&rsquo;s Email</p>
<p><strong>Required</strong> ? Yes</p>
<p><strong>Type</strong> : enum</p>
</td>
</tr>
<tr>
<td width="200" valign="top">
<p>Password</p>
</td>
<td width="600" valign="top">
<p>User&rsquo;s Password</p>
<p><strong>Required? </strong> Yes</p>
<p><strong> </strong></p>
</td>
</tr>
<tr>
<td width="200" valign="top">
<p>api_key</p>
</td>
<td width="600" valign="top">
<p>Users API key</p>
<p><strong>Required? </strong> yes</p>
<p><strong> </strong></p>
</td>
</tr>
<tr>
<td width="200" valign="top">
<p>token_id</p>
</td>
<td width="600" valign="top">
<p>User&rsquo;s token id</p>
<p><strong>Required? </strong> Yes</p>
</td>
</tr>
<tr>
<td width="200" valign="top">
<p>location</p>
</td>
<td width="600" valign="top">
<p>Location for search (i.e. Florida)</p>
<p><strong>Required? </strong> yes</p>
</td>
</tr>
</tbody>
</table>
<p><strong> </strong></p>
<p><strong>URL</strong> : https://www.stayplanet.com/api/find_property?email=test@stayplanet.com&amp;api_key=12eb9c-e3a195-c2a144-4f543e-ed0356&amp;location=Florida&amp;token_id=a15781-cb0461-d5a143-af8e94-4f557f</p>
<p>Response:</p>
<p><strong> </strong></p>
<table id="developers" border="1" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td width="200" valign="top">
<p><strong>Status</strong></p>
</td>
<td width="600" valign="top">
<p><strong>Response</strong></p>
</td>
</tr>
<tr>
<td width="200" valign="top">
<p>200</p>
</td>
<td width="600" valign="top">
<p><strong>Response will be an object containing the list of recipes (array)</strong></p>
<p><strong>as well as the updated recipe database. Each item in the recipe array has the following structure.</strong></p>
<p>{"response":[{"0":"Orlando","address":"Orlando","1":"Orlando","city":"Orlando","2":"Florida","state":"Florida","3":"United States of                     America","country":"United States of America","4":"Villa close to Disney!! Wonderful !","product_title":"Villa close to Disney!! Wonderful                     !","5":"159.00","price":"159.00"}]}</p>
</td>
</tr>
</tbody>
</table>
<p><strong>How to use:</strong></p>
<p>1. Create Account on stay Planet</p>
<p>2. Login to your account</p>
<p>3. Go to Account Setting</p>
<p>4. Find auto generated API key and token ID</p>
<p>5. Apply the API key and token ID in your API request</p>
<p>6. It will return the results</p>
<p>7. Developer can use this result to get the desired information</p>
<p><strong>Connecting with outside provider e.g. Channel Manager:</strong> <br /> Using this API means communicating with StayPlanet DB there&rsquo;s no way to directly communicate to other third party API using StayPlanet API to show results.     It can only be used to display the requested data from StayPlanet db. In case StayPlanet want to display the combined results from Chanel Manager API +     StayPlanet API then it is required that Stay planet is first integrated with Chanel manager API to show the combined results when requested. The request     will first store the response at StayPlanet side and then can be updated in DB and can be interacted with the result shown by StayPlanet API</p>
<p><strong>General Data flow and API working:</strong></p>
<p>1. Developer requesting info via StayPlanet API</p>
<p>2. StayPlanet authenticate the request with account authentication Key</p>
<p>3. StayPlanet validate the data input for place, date, time etc.</p>
<p>4. StayPlanet store the parameters sent via API request in our Db</p>
<p>5. StayPlanet initiate search result request based on those parameters in our DB</p>
<p>6. StayPlanet initiate request to fetch results from Chanel manager (Future upgrade)</p>
<p>7. Based on query and data available for particular request we return the value in JSON format that can be used by anyone know their websites.</p>
<p>The request will first store the response at StayPlanet side and then can be updated in DB and can be interacted with the result shown by StayPlanet API</p>
<p>Results = StayPlanet Data + Response received from Chanel manager API data (If integrated).</p>`
