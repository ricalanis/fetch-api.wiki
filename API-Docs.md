### /api/v1/files

Lists all available files

returns a response of the form

`
[
{
    "status": "OK",
    "content": {
        "location": long,lat,
        "distance": distance
        "files": [
            {
                "id": id,
                "name": "filename.zip",
                "location": long-lat,
                "has_password": 0,
                "share_date":date,
`