A BarryBox can be accessed using webhooks. You can use the following two endpoints. 

### Authorization
Both requests need to be authorized with an API-key. In the current implementation, the only way to receive a key is to send an e-mail to the administrator of the BarryBox backend (who needs to add a key to the database manually). The field `api-key` in the headers of the request is used for authorization.

### GET: status of a certain client
This request tells you whether a client (i.e. username) is online or not. Example request:

<code> GET https://iot.joszuijderwijk.nl/barrybox?client=jos</code>

Example response (online):

<pre><code>
{
  "status": 1,
  "alias": "Berenhuis"
}
</code></pre>

### POST: play a certain sound / text / stream
This requests enables you to send messages to a BarryBox. There are three types of requests:

* **say**: A TTS request; the BarryBox will pronounce the data in the `text` field in language `language`.
* **soundboard**: A soundboard request; the BarryBox will play the MP3 file with name `text` from the builtin soundbourd.
* **stream**: A stream; the BarryBox will play the audio stream specified in `text`.

Examples:

Says "Hello world"
<pre><code>
{
  "client": "jos",
  "type": "say",
  "language": "en",
  "text": "Hello world"
}
</code></pre>

Plays "wah.mp3"
<pre><code>
{
  "client": "jos",
  "type": "soundboard",
  "text": "wah"
}
</code></pre>

Plays the stream of NPO Radio 1. Note that this function is not implemented in the frontend.

<pre><code>
{
  "client": "jos",
  "type": "stream",
  "text": "https://icecast.omroep.nl/radio1-bb-mp3"
}
</code></pre>
