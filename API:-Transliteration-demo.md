This page describes the transliteration demo API, the API used to send a request to the transliteration engine to transliterate a text that is fully contained in the body of the request. It was intended for the exclusive use of the transliteration demo. 

Note that this API is not intended to last forever, but has been stable since 2016.

To use the API, send an HTTP POST request to `/api/demo/transliteration/{$schema}` where `${schema}` represents a transliteration schema, as listed by `/api/demo/transliteration`. (The schemas can be viewed at `/api/data/transliteration`).

The request may have a header indicating Content-Type `text/plain`. The return type is then a `text/plain` representation of the transliterated text. If `text/plain` is used, the input language is assumed to be Hebrew.

The request may have a header indication Content-Type `application/xml` and be a well-formed XML document in any schema. The return type will also be XML and will have the exact form of the original document, except text that can be transliterated using the given schema will be transliterated and `xml:lang` attributes will be changed on transliterated parts.

The API supports CORS for cross-site requests.

The API returns a transliterated document and status code 200 on success. On failure, it returns 404 if the schema cannot be found and 400 with an error message on any other error.

All conditions applicable to the transliterator's deficiencies are also true when using the API.